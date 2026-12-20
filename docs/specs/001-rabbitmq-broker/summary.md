# Resumo — Spec 001 Broker RabbitMQ

**Status:** Aceita (2026-11-19) e entregue. ADRs 0001 a 0004 aceitos.

## Objetivo
RabbitMQ 4.x local, em um único nó Docker, com segurança, métricas no Grafana e logs no Graylog com fallback verificável.
O uso pelas aplicações começa na [spec 002](../002-uso-pelos-projetos/summary.md).

## Decisões-chave
- Imagem oficial `rabbitmq:4.3-management` por tag e digest, volumes nomeados e `mem_limit` de 1g (ADR-0001).
- Topologia em `definitions.template.json`, versionada e sem segredos; vhost `dev`, filas quorum, DLX e DLQ (ADR-0002).
- `guest` removido, um usuário por aplicação com permissão mínima, segredos só no `.env` e TLS opcional (ADR-0003).
- Métricas em formato Prometheus; logs em arquivo JSON enviados por Fluent Bit ao Graylog, com buffer em disco e retry. O
  arquivo local permite conferir se algo se perdeu (ADR-0004).

## Interfaces
- Rede `workspace-messaging`, host `rabbitmq`. Portas só em `127.0.0.1`: 5672 (AMQP), 15672 (painel), 15692 (métricas) e 5671
  (AMQPS, no complemento `docker-compose.tls.yml`).
- Rede `rabbitmq-metrics` para o Prometheus e rede `observability` só para o coletor de logs.

## Limites conhecidos
- Um nó só: não há alta disponibilidade.
- O GELF não tem autenticação; o tráfego fica na rede interna do Docker.
- A retenção local de logs é limitada pela rotação (5 arquivos de 10 MiB).

## Estado
- Concluídas: T01 a T12. O CI roda o smoke do broker, o do fallback de logs e o de TLS.
- Integrações entregues nos outros repositórios: painéis e alertas no `workspace-grafana`; stream e retenção no `graylog`.

## Links
Spec, plano e tarefas na [revisão 12fb262](https://github.com/cfo-cassiooliveira/rabbitmq/tree/12fb262/docs/specs/001-rabbitmq-broker)
