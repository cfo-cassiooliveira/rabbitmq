# Resumo — Spec 002 Importação em lote 1x1 de usuários

**Status:** Aceita (2026-11-25) e entregue; fechamento em 2026-11-27. Envolve `rabbitmq`, `cadastro`, `legado-cadastro-usuarios` e `Keycloak`.

## Objetivo
Um administrador envia um CSV no Cadastro e cada pessoa vira uma mensagem no RabbitMQ. Um consumidor idempotente cria o
usuário já migrado no Keycloak, sem senha e sem consultar o Legado. Uma linha ruim não afeta as demais.

## Decisões-chave
- Publicação 1x1 com Transactional Outbox e relay com publisher confirms (ADR-0005).
- Usuário nasce migrado, com `UPDATE_PASSWORD` e e-mail de ativação de 72 h (ADR-0006).
- Esquema `import` no banco do Legado (ADR-0007 do `cadastro`); consumidor no processo da API (ADR-0009 do `cadastro`).

## Contratos no broker
- Exchanges `cadastro.events`, `cadastro.retry` e `cadastro.dlx`; filas quorum `cadastro.user-import-lines`, `.retry` e `.dlq`.
- Routing key `cadastro.user-import-line.accepted.v1`; a mensagem leva só `batchId` e `lineId`, nunca dado pessoal.
- Retry por TTL de 30 s, até 5 ciclos; depois, DLQ. O usuário `cadastro-app` não declara topologia.

## Estado
- Concluída: broker (R1-R3), Legado, Keycloak, Cadastro, telas, retenção e E2E real com 5.000 linhas (4.950 criadas, 0 erro).
- Adiados: **P4** importação por XLSX e PDF (arquivos hostis derrubavam o processo) e **P6** evento `identity.user.migrated.v1`.

## Links
Guia de uso: `docs/user-imports.md` do `cadastro` · spec, plano, tarefas e relatório de E2E na
[revisão 12fb262](https://github.com/cfo-cassiooliveira/rabbitmq/tree/12fb262/docs/specs/002-uso-pelos-projetos)
