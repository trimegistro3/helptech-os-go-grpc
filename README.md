# helptech-os-go-grpc

Projeto didatico para ensinar Go, Docker, gRPC, JWT e PostgreSQL usando uma aplicacao de ordem de servico para suporte tecnico.

## Objetivo

Este projeto sera construido em etapas durante as aulas. A ideia e simular um pequeno sistema de ordem de servico composto por servicos independentes, comunicando-se via gRPC e expostos por um API Gateway.

## Mapa do curso

- Aula 01 - Go basico
- Aula 02 - Structs, funcoes e erros
- Aula 03 - Docker e PostgreSQL
- Aula 04 - Primeiro servico Go
- Aula 05 - Auth Service
- Aula 06 - JWT
- Aula 07 - API Gateway
- Aula 08 - gRPC basico
- Aula 09 - Cliente Service
- Aula 10 - Ordem Service
- Aula 11 - Integracao com Postman
- Aula 12 - Docker Compose completo

## Estrutura inicial

- `aulas/`: materiais, roteiros e anotacoes das aulas.
- `api-gateway/`: ponto de entrada HTTP da aplicacao.
- `auth-service/`: servico responsavel por autenticacao e JWT.
- `cliente-service/`: servico responsavel pelo cadastro e consulta de clientes.
- `ordem-service/`: servico responsavel pelas ordens de servico.
- `proto/`: contratos gRPC compartilhados entre os servicos.
- `docker-compose.yml`: orquestracao local dos servicos e bancos de dados.

## Tecnologias planejadas

- Go
- Docker e Docker Compose
- gRPC
- JWT
- PostgreSQL

## Status

Estrutura inicial criada. Nenhum codigo de aplicacao foi implementado ainda.
