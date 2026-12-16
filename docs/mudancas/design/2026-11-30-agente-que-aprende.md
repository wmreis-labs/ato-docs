# Design: agente que pergunta até entender e aprende com a equipe

**Status:** aceita em 2026-11-30; fase D aberta em 2026-12-16
**Decisão:** [ADR do agente que aprende](https://wmreis-labs.github.io/wmreis-docs/mudancas/adr/2026-11-30-agente-que-aprende/)
**Tela:** [Conhecimento e aprendizados](2026-11-30-conhecimento-e-aprendizados.md)
**Código:** `airtestto` (`packages/ato-console-api`, `packages/ato-agent`) e `ato-console`

## Visão

```mermaid
flowchart LR
  WA[Mensagem do cliente] --> T[Turno do agente]
  K[(Conhecimento ativo)] --> T
  P[(Pedido da conversa)] <--> T
  C[Recursos do conector] --> T
  T --> S[Sugestão / resposta]
  S --> O[Equipe envia, edita ou responde no celular]
  O --> E[Encerrar conversa]
  E --> X[Extração de aprendizados]
  X --> R{Aprovação}
  R -->|aprovado ou tipo automático| K
  R -->|descartado| D[(Descartado)]
```

## Fase A: conversa com estado

### Contexto do turno

O prompt do turno ganha, nesta ordem:

1. `Hoje é <AAAA-MM-DD>, <dia da semana>, fuso America/Sao_Paulo.`
2. Formato de cada ferramenta permitida. `agenda.consultar`: `{"recurso": "<um nome da lista de recursos>", "de": "AAAA-MM-DD" | "AAAA-MM"}`.
3. `Recursos do conector:` lista de nomes. Para o conector do Hostto, os imóveis da empresa (`GET /properties`), lidos uma vez por turno, até 50 nomes. Sem conector ou com falha, a linha some.
4. `Pedido até agora:` os campos já preenchidos e quantas vezes cada um foi perguntado.
5. `Conhecimento da empresa:` (fase B) e `Exemplos de como a equipe responde:` (fase C).

### Pedido da conversa

Fica no registro da conversa (`TENANT#<empresa>` / `CONV#<id>`), campo `pedido`:

```json
{ "campos": { "espaco": "Miralis Eventos", "data": "2026-12-05", "tipoEvento": "aniversário", "convidados": "39", "horario": "" },
  "perguntas": { "data": 1 },
  "ultimaResposta": "texto da última sugestão" }
```

O modelo devolve, além de `reply` e `tools`, `"pedido": { "<campo>": "<valor>" }` com o que entendeu nesta mensagem e `"pergunta": "<campo>"` quando a resposta pede um campo. O ATO junta os valores, soma a pergunta e grava. Campos aceitos: `espaco`, `data`, `tipoEvento`, `convidados`, `horario`, `observacao`. Valor vazio não apaga um campo preenchido.

### Trava de loop

Antes de gravar a sugestão, o ATO compara a resposta com `ultimaResposta` (palavras normalizadas, semelhança ≥ 0,85) e confere `perguntas[campo] ≥ 2`. Se repetir, chama o modelo de novo com: "Não repita a pergunta. Ofereça opções a partir do que a consulta devolveu ou passe para uma pessoa." Se ainda repetir, a sugestão sai com `handoff`.

### Resultado da consulta de agenda

`agenda.consultar` devolve uma linha que o agente usa para perguntar com opções:

| Situação | Texto devolvido |
| --- | --- |
| Encontrado, um dia | `Miralis Eventos em 2026-12-05: ocupado.` / `...: livre.` |
| Encontrado, um mês | `Miralis Eventos em 2026-12: dias livres 2026-12-01, ...` |
| Ambíguo | `Mais de um recurso combina com "apto": Apto Serra Dourada, Apto Torres do Lago. Pergunte qual.` |
| Não encontrado | `Nenhum recurso combina com "salão". Recursos: Miralis Eventos, Galeria Reis, ...` |
| Faltou campo | `Faltou a data (AAAA-MM-DD ou AAAA-MM).` / `Faltou o recurso.` |
| Integração | `a integração não respondeu` |

A busca do recurso compara sem acento e sem caixa: nome exato, depois apelido aprovado (fase B, tipo `apelido`), depois todas as palavras contidas no nome.

## Fase B: conhecimento e aprendizados

### Registro

`ato-conversation`, `pk=TENANT#<empresa>`, `sk=KNOW#<id>`:

| Campo | Valor |
| --- | --- |
| `id` | uuid |
| `kind` | `fato`, `apelido` ou `estilo` |
| `title` | até 120 caracteres. No apelido, o termo do cliente (`salão`) |
| `body` | até 2000 caracteres. No apelido, o nome do recurso (`Miralis Eventos`) |
| `status` | `proposto`, `ativo` ou `descartado` |
| `source` | `manual` ou `conversa` |
| `conversationId`, `evidence` | origem e trecho curto da conversa (sem telefone, e-mail ou documento) |
| `validUntil` | data opcional; vencido não entra no turno |
| `createdAt`, `updatedAt`, `approvedBy`, `approvedAt` | auditoria |

### Contrato (`/ato-console`)

| Método | Rota | Corpo | Resposta |
| --- | --- | --- | --- |
| `GET` | `/knowledge?status=ativo\|proposto\|descartado` | — | `{ items: KnowledgeItem[] }` |
| `POST` | `/knowledge` | `{ title, body, kind? }` | `201 { item }`, `source=manual`, `status=ativo` |
| `PATCH` | `/knowledge/{id}` | `{ title?, body?, kind?, validUntil? }` | `{ item }` |
| `POST` | `/knowledge/{id}/approve` | — | `{ item }`, `status=ativo` |
| `POST` | `/knowledge/{id}/deactivate` | — | `{ item }`, `status=descartado` |
| `GET` | `/knowledge/settings` | — | `{ autoApprove: ("fato"\|"apelido"\|"estilo")[] }` |
| `PUT` | `/knowledge/settings` | `{ autoApprove }` | `{ autoApprove }` (fase C) |

`KnowledgeItem` mantém `active` (`status === 'ativo'`) para o front atual. Lê: AdminPlataforma, GestorCliente, Operador, Auditoria. Grava e aprova: AdminPlataforma, GestorCliente, Operador. `settings` grava só AdminPlataforma e GestorCliente. Empresa sempre da sessão (ou empresa ativa do admin).

### Extração ao encerrar

`POST /conversations/{id}/close` chama, sem esperar, a função `AtoConsole-ExtractLearnings` com `{ tenantId, conversationId }`. Ela:

1. Lê as mensagens da conversa e monta os pares: sugestão do agente × mensagem que a equipe enviou depois; pergunta do cliente × resposta da equipe ou do celular.
2. Pede ao modelo até 5 aprendizados em JSON `{ kind, title, body, evidence }`, com a regra de não incluir nome, telefone, e-mail, documento ou valor combinado com aquele cliente.
3. Descarta repetidos (mesmo `kind` e `title` normalizado de um item ativo ou proposto).
4. Grava como `proposto`, ou `ativo` se o `kind` está em `autoApprove`.

### Uso no turno

Entram os itens `ativo` não vencidos: todos os `apelido` e até 8 `fato` com mais palavras em comum com as últimas mensagens do cliente, até 2000 caracteres no total.

## Fase C: o jeito da equipe

- **Exemplos de estilo:** a extração também propõe `estilo` com uma resposta curta da equipe que mostra tom, saudação ou como pede um dado. Até 3 exemplos ativos entram no turno.
- **Medida:** quando a equipe envia uma mensagem depois de uma sugestão na mesma conversa, o ATO soma em `USAGE#summary`: `sugestoes`, `enviadasSemEdicao` (semelhança ≥ 0,9), `enviadasComEdicao`. `GET /usage` devolve os três.
- **Aprovação automática:** `KNOWSETTINGS` (`pk=TENANT#<empresa>`, `sk=KNOWSETTINGS`) com `autoApprove`. Padrão vazio.

## Fase D: aprender com a edição (airtestto #516)

A edição do operador é o sinal mais direto do que a sugestão errou. A fase D usa esse sinal na hora, sem esperar o encerramento, e traz para o turno exemplos reais da própria empresa.

### Sugestão editada vira proposta

Quando a equipe envia depois de uma sugestão e a medida da fase C classifica o envio como **com edição**, o ATO chama `AtoConsole-ExtractLearnings` sem esperar, com `{ tenantId, conversationId, par: { antes, depois } }`. A extração usa só esse par (sugerido × enviado), com as mesmas regras de dado pessoal e disponibilidade. A proposta guarda em `evidence` a diferença: `Sugerido: "…" / Enviado: "…"` (até 300 caracteres). O encerramento continua extraindo da conversa inteira; título repetido não grava de novo.

### Aprovação automática com trava

`autoApprove` continua sendo a escolha da empresa por tipo. Por cima dele, o código aplica a trava:

| Tipo | Entra ativo sozinho quando |
| --- | --- |
| `apelido`, `estilo` | o tipo está em `autoApprove` |
| `fato` | o tipo está em `autoApprove` **e** um fato parecido já foi proposto em outra conversa (2 ou mais conversas). O item antigo é aprovado e o novo não é gravado |
| qualquer tipo que fale de preço, valor, desconto, sinal, multa, cancelamento, contrato, pagamento ou orçamento, ou que traga data marcada (`12/12`, `2026-12-12`); fato e apelido também quando falam de data ou prazo | nunca: fica `proposto` para uma pessoa aprovar. Estilo pode pedir a data ao cliente |

Item aprovado assim tem `approvedBy = "automatico"` e pode ser editado ou descartado na tela Conhecimento.

### Exemplos reais no turno

Registro `ato-conversation`, `pk=TENANT#<empresa>`, `sk=EXAMPLE#<id>`:

| Campo | Valor |
| --- | --- |
| `pergunta` | mensagens do cliente desde a última resposta, até 500 caracteres |
| `resposta` | o texto enviado sem edição, até 500 caracteres |
| `embedding` | vetor do Cohere Embed v4 (`cohere.embed-v4:0`, 512 dimensões, `search_document`), em binário float32 |
| `conversationId`, `createdAt` | origem |

- **Quando grava:** a medida classifica o envio como **sem edição**. Não grava se a pergunta ou a resposta tem data, valor, telefone, e-mail ou documento, nem se fala de disponibilidade (livre, ocupado, disponível, reservado, vaga), que vem da agenda. Exemplo quase igual a um já guardado não repete.
- **No turno:** o texto do cliente vira embedding (`search_query`); entre os 200 exemplos mais recentes da empresa, até 3 com cosseno ≥ 0,45 entram no prompt como "Respostas que a equipe já enviou em casos parecidos", depois do estilo. Falha do embedding não atrapalha o turno: segue sem exemplos. O limiar vem de medida no Cohere Embed v4 em português: paráfrases entre 0,48 e 0,71, perguntas sem relação abaixo de 0,37.
- **Não é fonte:** o texto dos exemplos fica fora da conferência de fontes da fase A (#587). Exemplo mostra o jeito de responder; fato só vale do conhecimento, das instruções, da conversa ou de uma consulta.

### Uso por semana

Além de `USAGE#summary`, a medida soma os mesmos contadores em `sk=USAGE#WEEK#AAAA-Www` (semana ISO no fuso de Brasília). `GET /usage` passa a devolver também:

```json
{ "semanas": [ { "semana": "2026-W51", "sugestoes": 12, "enviadasSemEdicao": 7, "enviadasComEdicao": 5 } ] }
```

com as últimas 8 semanas, da mais antiga para a mais recente.

## Fora

Ajuste fino de modelo. Aprender com conversa de outra empresa. Agente enviando sozinho em modo `ON` sem a política da empresa.
