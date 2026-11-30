# Design de tela: Conhecimento e aprendizados

**Status:** aceita em 2026-11-30
**Decisão:** [ADR do agente que aprende](https://wmreis-labs.github.io/wmreis-docs/mudancas/adr/2026-11-30-agente-que-aprende/)
**Serviço:** [Agente que aprende](2026-11-30-agente-que-aprende.md)

## Rota

`/operador/conhecimento`, no shell do Operador. A tela mostra o que a API devolve; a regra de quem aprova é da API.

## O que a tela mostra

- Três abas: **Ativos**, **Propostos** (com o número de pendentes no rótulo) e **Descartados**.
- Cada item: tipo (Fato, Apelido, Estilo), título, texto, origem (Manual ou "Da conversa com <contato>" com link para o atendimento) e validade, se houver.
- Em **Propostos**: Aprovar, Editar e Descartar. Editar abre o mesmo formulário do item manual e salva antes de aprovar.
- Em **Ativos**: Editar e Descartar.
- **Novo trecho** continua criando item manual, já ativo.
- Topo, para AdminPlataforma e GestorCliente: **Aprovar automaticamente** com uma caixa por tipo (Fato, Apelido, Estilo). Padrão desmarcado.
- Sem API (desenvolvimento local), usa o mock em memória de hoje.

## Uso e auditoria

A tela `/admin/uso` ganha um quadro **Sugestões do agente** com o total, enviadas sem edição, enviadas com edição e a porcentagem sem edição.
