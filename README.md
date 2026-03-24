# Tech Challenge Fase 3 - FCG

## Visão geral
Esta entrega implementa a Fase 3 do projeto FCG com arquitetura baseada em microsserviços, API Gateway, comunicação assíncrona orientada a eventos, Azure Functions para processamento serverless e execução em cloud.

## Arquitetura
A solução é composta por:
- API Gateway
- Catalog API
- Payments API
- Notifications API
- Users API
- Azure Functions
- Azure Service Bus
- Audit Log como trilha de eventos

## Fluxo validado na cloud
1. O cliente envia requisições pelo API Gateway.
2. A Catalog API cria jogos e inicia compras.
3. A compra publica evento no Azure Service Bus.
4. A Azure Function `PaymentProcessor` processa o pagamento.
5. As Azure Functions `CatalogWorker` e `NotificationWorker` consomem o evento de pagamento.
6. A Catalog API atualiza a biblioteca do usuário.
7. A Catalog API registra o evento `payment.processed` no audit log.

## Evidência do fluxo
Fluxo validado com sucesso:
- Health check do Gateway: OK
- Health check do Catalog via Gateway: OK
- Criação de jogo: OK
- Compra com retorno HTTP 202: OK
- Item adicionado à biblioteca do usuário: OK
- Evento `payment.processed` registrado no audit log: OK

## Repositórios
- API Gateway: `https://github.com/devuni/fcg-api-gateway`
- Catalog API: `https://github.com/devuni/fcg-catalog-api`
- Functions: `https://github.com/devuni/fcg-functions`
- Notifications API: `https://github.com/devuni/fcg-notifications-api`
- Orchestration: `https://github.com/devuni/fcg-orchestration`
- Payments API: `https://github.com/devuni/fcg-payments-api`
- Users API: `https://github.com/devuni/fcg-users-api`
- Contracts: `https://github.com/devuni/fiap-cloud-games-contracts`

## Requisitos atendidos
- API Gateway
- Processamento assíncrono com gatilhos por evento
- Azure Functions para pagamentos e notificações
- Microsserviços rodando na cloud
- Event sourcing equivalente por meio de audit log
- Observabilidade por logs e execução em ambiente cloud

## Vídeo
- [COLE_AQUI_O_LINK_DO_VIDEO]
