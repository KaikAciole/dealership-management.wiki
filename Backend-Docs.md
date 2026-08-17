# Documentação Técnica do Backend - Dealership Management

Esta documentação detalha a arquitetura, as escolhas tecnológicas, os fluxos de dados, os contratos de API e a suíte de testes desenvolvidos para o backend do sistema Dealership Management (DM).

## 1. Visão Geral da Arquitetura e Estrutura de Pastas

O backend foi construído sob uma abordagem pragmática baseada em **Domain-Driven Design (DDD)** e princípios de **Arquitetura Hexagonal (Ports and Adapters)**. O objetivo principal é isolar completamente a regra de negócio das tecnologias de infraestrutura (como banco de dados PostgreSQL, frameworks web e integrações externas) para garantir alta manutenibilidade e testabilidade.

### Árvore de Diretórios

```text
br.com.accenture.dealership_management
├── infrastructure         # O Mundo Externo (Adapters de Entrada e Saída)
│   ├── adapter
│   │   ├── in.web         # Recebe as requisições HTTP (Controllers REST, Mappers e DTOs)
│   │   └── out            # Comunicação externa (Persistence JPA, Storage MinIO, ViaCEP, OpenCNPJ)
│   └── config             # Configurações gerais (Beans, Cors, Swagger, S3 Config, etc.)
├── application            # Orquestração (Use Cases e Ports)
│   ├── service            # Contém a lógica de orquestração principal. Implementa as portas de entrada.
│   └── port               # Interfaces de Entrada (in) e Saída (out) que ditam os contratos
└── domain                 # O Coração do Negócio (Totalmente Isolado, sem dependência de framework)
    ├── model              # Entidades de negócio (ex: Vehicle, Dealership, Address)
    ├── enums              # Enumeradores (ex: FuelType)
    └── exception          # Exceções globais de domínio (ex: DomainBusinessException)


```

## 2. Stack Tecnológica

| Camada | Tecnologia | Propósito |
| --- | --- | --- |
| **Linguagem / Runtime** | Java 21 | Plataforma de desenvolvimento moderna, segura e com suporte a recursos avançados de linguagem. |
| **Framework Principal** | Spring Boot | Facilita a inicialização, configuração e injeção de dependências do ecossistema Spring. |
| **Persistência** | Spring Data JPA / Hibernate | Mapeamento objeto-relacional e gerenciamento de transações com o banco de dados. |
| **Comunicação Externa** | Spring Cloud OpenFeign | Consumo declarativo de APIs REST externas (ViaCEP e OpenCNPJ). |
| **Object Storage** | AWS SDK v2 (para MinIO) | Armazenamento de arquivos de mídia (imagens de veículos) em nuvem de forma compatível com a API S3. |
| **Containerização / Orquestração** | Docker & Docker Compose | Empacotamento de serviços em containers isolados e orquestração de infraestrutura (banco de dados e storage). |
| **Validação** | Spring Boot Starter Validation | Validação de restrições em DTOs baseada em anotações (JSR-380). |
| **Documentação** | SpringDoc OpenAPI (Swagger UI) | Geração automática da especificação interativa dos endpoints da API. |
| **Banco de Dados Relacional** | PostgreSQL (Produção) / H2 (Testes) | Persistência transacional e integridade referencial relacional. |
| **Testes** | JUnit 5, Mockito & Spring MockMvc | Suíte robusta de testes unitários, de integração e comportamentais de ponta a ponta na API. |

## 3. Decisões Técnicas e Resiliência

* **Isolamento de Domínio:** O pacote `domain` não possui nenhuma dependência do Spring Framework ou de bibliotecas de infraestrutura, garantindo que as regras de negócio puras possam ser testadas de forma isolada.
* **Resiliência no Armazenamento de Imagens:** O fluxo de upload de imagens via MinIO foi desenhado como uma etapa não bloqueante. Caso o storage apresente instabilidade, o cadastro ou edição do veículo é concluído com sucesso e a interface informa que apenas a imagem falhou, preservando a operação principal.
* **Enriquecimento Automático de Dados:** Utilização de clientes OpenFeign para buscar dados automaticamente em bases externas no momento do cadastro (como o preenchimento de endereços via CEP e validação/metadados de empresas via CNPJ).
* **Tratamento Global de Erros:** Um `GlobalExceptionHandler` centraliza a interceptação de exceções, convertendo erros de domínio e validações em respostas HTTP padronizadas com mensagens claras e rastreabilidade via logs.

## 4. Domínios de Negócio e Funcionalidades

### 4.1. Concessionárias (Dealerships)

Gerenciamento completo das unidades parceiras comerciais:

* **Validação de CNPJ e Duplicidade:** O sistema impede o cadastro de concessionárias com CNPJs duplicados.
* **Consulta Automática ViaCEP:** Integração para autocompletar endereços logísticos.
* **Controle de Atividade (isActive):** Capacidade de ativar ou desativar o status operacional da concessionária.
* **Proteção de Exclusão:** Regra de negócio que impede a exclusão de concessionárias que possuam veículos vinculados em seu estoque.

### 4.2. Veículos (Vehicles)

Gerenciamento do inventário automotivo:

* **Vinculação Obrigatória:** Todo veículo deve estar associado a uma concessionária válida e existente.
* **Tipos de Combustível e Atributos:** Suporte a diferentes especificações técnicas (marca, modelo, ano de fabricação, cor externa, chassi validado, preço e tipo de combustível).
* **Upload de Imagens:** Suporte a requisições `multipart/form-data` para associação de fotos ao registro do veículo.

## 5. Contratos de API (Endpoints)

### Concessionárias (`/api/v1/dealerships`)

* `GET /api/v1/dealerships`: Retorna uma lista paginada de concessionárias.
* `GET /api/v1/dealerships/{id}`: Retorna os detalhes de uma concessionária específica.
* `POST /api/v1/dealerships`: Cria uma nova concessionária (com validação de CEP/CNPJ).
* `PUT /api/v1/dealerships/{id}`: Atualiza os dados de uma concessionária existente.
* `PATCH /api/v1/dealerships/{id}/status`: Altera o status de atividade (`isActive`).
* `DELETE /api/v1/dealerships/{id}`: Exclui uma concessionária (validando se há veículos vinculados).
* `GET /api/v1/dealerships/{id}/vehicles`: Lista os veículos associados a uma concessionária específica.

### Veículos (`/api/v1/vehicles`)

* `GET /api/v1/vehicles`: Retorna uma lista paginada de todos os veículos.
* `GET /api/v1/vehicles/{id}`: Retorna os detalhes de um veículo específico.
* `POST /api/v1/vehicles`: Cria um novo veículo vinculado a uma concessionária.
* `PUT /api/v1/vehicles/{id}`: Atualiza os dados de um veículo existente.
* `PATCH /api/v1/vehicles/{id}/image`: Realiza o upload de uma imagem do veículo (`multipart/form-data`).
* `DELETE /api/v1/vehicles/{id}`: Exclui um registro de veículo.
* `GET /api/v1/vehicles/search`: Realiza busca filtrada e paginada por marca, cor ou ano de fabricação.

## 6. Suíte de Testes e Cobertura

O projeto conta com uma suíte de testes robusta e abrangente, cobrindo as diversas camadas da aplicação, com a métrica de cobertura analisada pelo plugin JaCoCo:

<img width="1680" height="1050" alt="Captura de tela de 2026-08-17 15-51-17" src="https://github.com/user-attachments/assets/faf12971-8b82-48ce-af97-4ec5d7df555a" />


No geral, o projeto atingiu 100% de cobertura de instruções (0 of 2.070 missed), 100% das linhas testadas (0 of 481 missed) e 100% das classes e métodos testados através de testes focados e isolados.

* **Testes Unitários de Domínio e Serviços:** Mockam portas de saída, garantindo que a lógica de negócio (`DealershipServiceTest`, `VehicleServiceTest`, etc.) seja testada exaustivamente em todos os seus cenários (happy e unhappy paths).
* **Testes de Integração e E2E de API (`E2EApiTest`):** Utilizam `@SpringBootTest` e `MockMvc` com banco H2 em memória para simular fluxos reais de requisições HTTP — validando controllers, persistência JPA no banco de dados e a integração global da arquitetura.
* **Testes de Adapters e Configurações:** Verificam rigorosamente o comportamento de mappers, adaptadores de persistência, `GlobalExceptionHandler`, configurações (S3, CORS, etc.) e simulações do cliente MinIO e clients Feign.

## 7. Guia de Instalação e Execução (Runbook com Docker Compose)

Para rodar o ambiente completo utilizando containers isolados, utilize o Docker Compose integrado com o gerenciamento de variáveis de ambiente (`.env`).

1. **Configurar as variáveis de ambiente:**
Na raiz do repositório, utilize o arquivo `.env.example` como base para criar o seu arquivo `.env` local preenchendo as credenciais desejadas:

```bash
cp .env.example .env

```

2. **Subir a infraestrutura e o ambiente via Docker Compose:**
Com o arquivo `.env` configurado, suba os serviços utilizando o profile completo:

```bash
docker compose --profile full up -d

```

3. **Executar a suíte de testes do Backend:**

```bash
cd backend/dealership-management
./mvnw clean test

```

4. **Rodar a aplicação Backend localmente (caso queira rodar fora do container):**

```bash
./mvnw spring-boot:run

```