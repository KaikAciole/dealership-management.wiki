# 🏗️ Arquitetura do Projeto (Backend)

A estrutura de pacotes deste microserviço segue uma abordagem pragmática baseada em **Domain-Driven Design (DDD)** e princípios de **Arquitetura Hexagonal (Ports and Adapters)**. O objetivo principal é isolar completamente a regra de negócio das tecnologias de infraestrutura (como banco de dados PostgreSQL, Spring Web e integrações externas como MinIO e ViaCEP).

## 📁 Árvore de Diretórios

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
└── domain                 # O Coração do Negócio (Totalmente Isolado, sem dependências de framework)
    ├── model              # Entidades de negócio (ex: Vehicle, Dealership, Address)
    ├── enums              # Enumeradores (ex: FuelType)
    └── exception          # Exceções globais de domínio (ex: DomainBusinessException)
```

## Tecnologias Utilizadas
* Java 21
* Spring Boot
* Hibernate / JPA
* OpenFeign (Integrações ViaCEP e OpenCNPJ)
* AWS SDK (MinIO)

## Endpoints: Concessionárias
Responsável pela gestão das parceiras comerciais.

| Método | Endpoint | Funcionalidade |
|---|---|---|
| GET | `/api/v1/dealerships` | Retorna lista paginada de concessionárias |
| GET | `/api/v1/dealerships/{id}` | Retorna detalhes de uma concessionária específica |
| POST | `/api/v1/dealerships` | Cria uma nova concessionária |
| PUT | `/api/v1/dealerships/{id}` | Atualiza uma concessionária existente |
| PATCH | `/api/v1/dealerships/{id}/status` | Altera o status de atividade (isActive) |
| GET | `/api/v1/dealerships/{id}/vehicles`| Lista os veículos associados à unidade |

## Endpoints: Veículos
Responsável pela manutenção do inventário.

| Método | Endpoint | Funcionalidade |
|---|---|---|
| GET | `/api/v1/vehicles` | Retorna lista paginada de veículos |
| POST | `/api/v1/vehicles` | Cria um novo veículo |
| PUT | `/api/v1/vehicles/{id}` | Atualiza dados de um veículo |
| PATCH | `/api/v1/vehicles/{id}/image` | Upload multipart/form-data da imagem |
| GET | `/api/v1/vehicles/search` | Busca paginada por marca, cor ou ano |