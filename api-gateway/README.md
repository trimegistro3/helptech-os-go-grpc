# API Gateway

Esta pasta representara o ponto de entrada da aplicacao.

O API Gateway recebera requisicoes HTTP dos clientes externos e encaminhara as chamadas para os servicos internos usando gRPC.

## Responsabilidades previstas

- Expor endpoints HTTP.
- Validar requisicoes recebidas.
- Encaminhar chamadas para `auth-service`, `cliente-service` e `ordem-service`.
- Tratar respostas e erros dos servicos internos.
- Aplicar autenticacao com JWT em rotas protegidas.

Nenhum codigo foi implementado ainda.
