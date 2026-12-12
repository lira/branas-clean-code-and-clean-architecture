# Clean Code e Clean Architecture (Branas.io) — Turma 13

Este repositório reúne os exercícios e implementações desenvolvidos ao longo do curso **Clean Code e Clean Architecture** (Branas.io), Turma 13.

O foco do curso é a evolução incremental de um sistema de corridas (ride hailing), partindo de código com problemas de design até uma arquitetura mais modular, testável e preparada para crescimento. Ao longo das etapas são trabalhados temas como:

- Clean Code e refatoração
- Code smells e melhoria de legibilidade
- Testes (unitários e de integração)
- TDD
- Orientação a objetos
- Ports and Adapters / Hexagonal Architecture
- Clean Architecture
- DDD (entidades, casos de uso, repositórios, gateways)
- SOLID e Design Patterns
- Separação em camadas e boundaries entre frontend/backend

## Estrutura do repositório

Cada pasta `cccat13_N` representa um estágio do curso, com o código evoluindo a cada aula/projeto.

```text
.
├── README.md
├── cccat13_1/   # etapa 1
├── cccat13_2/   # etapa 2
├── cccat13_3/   # etapa 3
├── cccat13_4/   # etapa 4
├── cccat13_5/   # etapa 5
├── cccat13_6/   # etapa 6
├── cccat13_7/   # etapa 7
└── cccat13_8/   # etapa 8
```

## O que existe em cada diretório

### `cccat13_1/` — Fundamentos de Clean Code e refatoração inicial
Primeira etapa do projeto, com foco em identificação de problemas de código e primeiros refactors.

- `backend/ride/`: backend em TypeScript/Node.js (projeto com `package.json`, `tsconfig.json`, `jest.config.js`).
  - `src/`: implementação inicial (ex.: `AccountService.ts`, `CpfValidator.ts`).
  - `test/`: testes unitários iniciais (`AccountService.test.ts`, `CpfValidator.test.ts`).
- `create.sql`: script SQL de criação das tabelas usadas na aplicação.
- `code_smells.txt`: lista de code smells discutidos na etapa (nomes ruins, código duplicado, métodos grandes, condicionais complexas etc.).
- `resources/`: imagens de apoio do curso (Clean Architecture, Ports and Adapters, DIP, pirâmide de testes, algoritmo de CPF etc.).

### `cccat13_2/` — Separação de responsabilidades e acesso a dados
Evolução do backend com extração de responsabilidades e introdução de abstrações para persistência/serviços externos.

- `backend/ride/src/`: código separado em componentes como `AccountService`, `RideService`, DAOs (`AccountDAO`, `RideDAO`) e implementações (`*Database`, `*Memory`), além de `api.ts` e `MailerGateway.ts`.
- `backend/ride/test/`: testes de serviços/DAOs/API (ex.: `AccountService.test.ts`, `RideService.test.ts`, `api.test.ts`).
- `create.sql`: schema do banco para a etapa.
- `code_smells.txt`: referência dos smells trabalhados.
- `resources/`: materiais visuais de apoio.

### `cccat13_3/` — Introdução à Clean Architecture (camadas)
Refatoração para uma organização mais próxima de Clean Architecture.

- `backend/ride/src/`
  - `application/`: casos de uso (orquestração da aplicação).
  - `domain/`: regras e modelos de domínio.
  - `infra/`: detalhes de infraestrutura (banco, HTTP, repositórios etc.).
  - `main.ts`: composição da aplicação (wiring de dependências).
- `backend/ride/test/`
  - `unit/`: testes de unidade.
  - `integration/`: testes de integração.
- `create.sql`: script de banco.
- `code_smells.txt`: lista de code smells.
- `resources/`: diagramas e materiais de apoio.

### `cccat13_4/` — Backend + Frontend (primeira interface)
A aplicação passa a incluir frontend, mantendo o backend em camadas.

- `backend/ride/`: backend em Clean Architecture.
  - `src/application/usecase/`: casos de uso como `Signup`, `GetAccount`, `RequestRide`, `GetRide`, `AcceptRide`, `StartRide`.
  - `src/domain/`, `src/infra/`: domínio e infraestrutura.
  - `test/unit/` e `test/integration/`: testes automatizados.
- `frontend/`: aplicação Vue 3 + Vite + TypeScript.
  - `src/view/`: telas (`SignupView.vue`, `RequestRideView.vue`, `GetRideView.vue`).
  - `src/entity/`: entidades/validações no frontend (ex.: CPF).
  - `src/infra/`: adapters de infraestrutura (HTTP/gateway).
  - `test/unit/` e `test/integration/`: testes com Vitest/Vue Test Utils.
- `create.sql`: schema do banco.
- `setup.txt`: instruções de setup do frontend (Vue/Vitest).
- `resources/`: materiais de apoio.

### `cccat13_5/` — Evolução do fluxo da corrida
Continuação da aplicação com mais casos de uso e regras de negócio no domínio da corrida.

- `backend/ride/src/application/usecase/`: adiciona casos como `FinishRide` e `UpdatePosition` (além dos anteriores).
- `backend/ride/src/domain/` e `src/infra/`: evolução das regras e adaptações de infraestrutura.
- `frontend/`: frontend Vue mantendo a estrutura de views/entities/infra e testes.
- `create.sql`, `setup.txt`, `resources/`: suporte de banco, setup e materiais do curso.

### `cccat13_6/` — Autenticação e organização de dependências
Etapa com evolução arquitetural e novos casos de uso.

- `backend/ride/src/application/usecase/`: inclui `Login` (além de signup/ride/use cases anteriores).
- `backend/ride/src/infra/`: organização mais explícita de composição (ex.: factory de repositórios, registry/DI) e adapters.
- `backend/ride/src/domain/`: regras de domínio da conta/corrida.
- `frontend/`: frontend Vue 3 com views, entidades e gateways.
- `create.sql`, `setup.txt`, `resources/`: banco, setup e diagramas.

### `cccat13_7/` — Separação em serviços (backend modularizado)
O backend é dividido em múltiplos serviços, aproximando a arquitetura de um cenário distribuído.

- `backend/account/`: serviço de conta/autenticação (camadas `application`, `domain`, `infra`).
- `backend/ride/`: serviço de corrida (casos de uso como solicitar/aceitar/iniciar/atualizar posição/finalizar/consultar corrida).
  - Usa comunicação com outros serviços por gateway/HTTP (ex.: integração com account).
- `backend/payment/`: serviço de pagamento (estrutura inicial da aplicação/infra).
- `frontend/`: frontend Vue 3.
- `queue/`: material/código relacionado a mensageria/filas (apoio para integração assíncrona).
- `create.sql`: schema consolidado (account, ride, position etc.).
- `setup.txt`, `resources/`: instruções e materiais de apoio.

### `cccat13_8/` — Mensageria, projeções e consolidação
Etapa mais avançada, consolidando a separação de serviços e comunicação assíncrona.

- `backend/account/`: serviço de conta (camadas `application/domain/infra` + testes).
- `backend/ride/`: serviço de corrida com casos de uso e handlers.
  - `src/application/usecase/`: inclui `GetRides` e `Usecase.ts` (padronização de contratos de caso de uso).
  - `src/application/handler/`: `UpdateRideProjection.ts` (atualização/projeção baseada em eventos/mensagens).
  - `src/infra/`: adapters de HTTP, banco, fila (ex.: RabbitMQ), gateways e controllers (HTTP/queue).
- `backend/payment/`: serviço de pagamento.
- `frontend/`: frontend Vue 3 (views, entidades, gateways HTTP, testes).
- `queue/`: artefatos relacionados à fila/mensageria.
- `create.sql`: schema do banco.
- `setup.txt`: guia de setup do frontend.
- `resources/`: diagramas/imagens de referência (arquitetura, DIP, testes, etc.).
- `test.html`: arquivo HTML avulso para testes/manuais rápidos.

## Tecnologias e padrões observados

- **Backend:** Node.js + TypeScript
- **Testes:** Jest (backend), Vitest (frontend, nas etapas com UI)
- **Banco de dados:** PostgreSQL (scripts `create.sql` e conexão via adaptadores no código)
- **Frontend:** Vue 3 + Vite + TypeScript (a partir do `cccat13_4`)
- **Arquitetura:** evolução de código procedural/monolítico para camadas com `application`, `domain`, `infra`, uso de repositórios, gateways, factories, DI/registry e mensageria

## Como navegar neste repositório

- Para entender a **evolução do design**, compare as pastas em ordem (`cccat13_1` -> `cccat13_8`).
- Para ver os **code smells** trabalhados no início, consulte `cccat13_1/code_smells.txt` (também presente nas etapas iniciais).
- Para ver a **modelagem de dados**, consulte o `create.sql` de cada etapa.
- Para ver os **diagramas de apoio** (Clean Architecture, Ports and Adapters, DIP, testes), consulte a pasta `resources/` de cada etapa.

## Execução (geral)

Cada etapa possui seu próprio projeto (e, nas etapas finais, múltiplos projetos). Em geral:

1. Entre na pasta do projeto desejado (ex.: `cccat13_8/backend/ride` ou `cccat13_8/frontend`).
2. Instale dependências (`yarn install` ou `npm install`, conforme o ambiente).
3. Verifique scripts no `package.json` para rodar testes/servidor.
4. Use o `create.sql` da etapa para preparar o banco PostgreSQL quando necessário.

> Observação: os READMEs internos das etapas são minimalistas (apontam para o site da Branas.io). Este README raiz foi criado para servir como mapa do conteúdo do repositório.
