# Arquitetura do sistema

## 1. Visão geral

O sistema usa comunicação assíncrona. O Django atende o cliente e faz apenas o que precisa ser imediato:
reservar os ingressos e registrar a compra. As etapas lentas (pagamento, emissão dos ingressos e notificação)
são mensagens no RabbitMQ, processadas por workers Celery independentes.
Por isso a resposta HTTP não espera o processamento terminar.

## 2. Desenho

```
                   (1) POST compra
  Navegador  ---------------------------->  Django (web)
      ^                                       |         |
      |                                       |         | (3) publica tarefa
      |  (9) consulta status a cada 2 s       |         v
      +---------------------------------------+     +----------------------------------------+
                                              |     |               RabbitMQ                 |
                        (2) reserva e         |     |  [pagamentos]  [ingressos] [notificacoes]
                        registra compra       |     +-------|-------------|-------------|----+
                                              v             | (4)         | (6)         | (8)
                                         PostgreSQL         v             v             v
                                              ^        Worker       Worker        Worker
                                              |        pagamentos   ingressos     notificacoes
                                              |            |  (5)       |  (7)         |
                                              |            +--> fila    +--> fila     |
                                              |                ingressos    notificacoes
                                              |                                        |
                                              +----------------------------------------+
                                       todos os workers gravam status e resultados no banco
```

Legenda das etapas:

1. O cliente envia a compra.
2. O Django reserva os ingressos e registra a compra no PostgreSQL.
3. O Django publica a tarefa de pagamento na fila `pagamentos` e responde ao cliente na hora.
4. O worker de pagamentos processa o pagamento (5 a 10 s). Se aprovado, segue para a etapa 5. Se recusado, devolve a reserva e o fluxo termina.
5. O worker de pagamentos publica a tarefa na fila `ingressos`.
6. O worker de ingressos emite os ingressos (3 a 5 s).
7. O worker de ingressos publica a tarefa na fila `notificacoes`.
8. O worker de notificações registra a confirmação e a compra fica `CONCLUIDO`.
9. Enquanto isso, o navegador consulta o status da compra a cada 2 segundos.

## 3. Ferramentas

- **Django:** páginas, APIs JSON, reserva dos ingressos e publicação da primeira tarefa.
- **PostgreSQL:** guarda eventos, compras, pagamentos, ingressos e notificações. Garante os locks e as constraints.
- **RabbitMQ:** broker de mensagens. Mantém as mensagens nas filas até o worker confirmar (ACK).
- **Celery:** define as tarefas, envia cada uma para sua fila e controla as novas tentativas.
- **Workers:** um processo Celery por fila, cada um em seu container.
- **HTML e JavaScript:** páginas simples. O JavaScript atualiza a compra e o dashboard sem recarregar.
- **Docker Compose:** cada componente é um serviço independente e os workers podem ser replicados.

## 4. Etapas e ferramentas

| Etapa | Quem executa | Ferramentas | Status da compra |
|---|---|---|---|
| Reserva e registro da compra | Django | PostgreSQL | AGUARDANDO_PAGAMENTO |
| Publicação da tarefa de pagamento | Django | Celery, RabbitMQ | AGUARDANDO_PAGAMENTO |
| Pagamento | Worker de pagamentos | Celery, PostgreSQL | PROCESSANDO_PAGAMENTO, depois PAGAMENTO_APROVADO ou PAGAMENTO_RECUSADO |
| Emissão dos ingressos | Worker de ingressos | Celery, PostgreSQL | EMITINDO_INGRESSOS, depois AGUARDANDO_NOTIFICACAO |
| Notificação | Worker de notificações | Celery, PostgreSQL | CONCLUIDO |
| Acompanhamento | Navegador e Django | JavaScript, API JSON | (apenas leitura) |

Se uma tarefa falhar de forma definitiva, a compra vai para `ERRO`.

## 5. Filas

| Fila | Tarefa | Quem publica | Quem consome |
|---|---|---|---|
| pagamentos | processar_pagamento | Django | worker_pagamentos |
| ingressos | emitir_ingressos | worker_pagamentos | worker_ingressos |
| notificacoes | enviar_notificacao | worker_ingressos | worker_notificacoes |

Cada etapa só é publicada depois que a anterior terminou com sucesso. Cada fila pode ter mais de um worker:
`docker compose up -d --scale worker_pagamentos=3`.

## 6. Containers (Docker Compose)

- `db`: PostgreSQL
- `rabbitmq`: broker (porta 5672 e interface de administração na 15672)
- `migrate`: roda as migrations e cria um evento de exemplo, uma única vez
- `web`: Django na porta 8000
- `worker_pagamentos`, `worker_ingressos`, `worker_notificacoes`: um serviço para cada fila

Todos os serviços Python usam a mesma imagem. Só muda o comando de início.

## 7. Como os requisitos são atendidos

- **Resposta rápida:** o Django só reserva e publica. O pagamento e o resto acontecem nos workers.
- **Ordem das etapas:** cada tarefa publica a próxima somente depois de gravar seu resultado no banco.
- **Estoque:** a reserva é um UPDATE condicional (`disponivel >= quantidade`), então não vende a mais nem fica negativo.
- **Sem duplicidade:** cada tarefa confere o status da compra com a linha travada (`select_for_update`). O banco ainda impede pagamento, ingresso e notificação repetidos com constraints únicas.
- **Reserva devolvida uma só vez:** a compra guarda uma marca indicando que a devolução já foi feita.
- **Worker que cai:** o ACK só é enviado ao final da tarefa (`acks_late`), então uma mensagem não confirmada volta para a fila.
- **Falhas temporárias:** até 3 novas tentativas, com intervalos de 2, 4 e 8 segundos. Depois disso a compra vai para `ERRO`.
- **Distribuição entre workers:** cada worker pega uma mensagem por vez (`prefetch_multiplier=1`).
