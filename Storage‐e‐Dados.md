# Modelagem de Dados e Armazenamento

## 1. Banco de Dados Relacional (PostgreSQL)

O sistema utiliza o **PostgreSQL** (executado via Docker) para garantir consistência transacional forte (ACID) e integridade referencial estrita entre as entidades de negócio.

### 1.1. Diagrama Entidade-Relacionamento (Conceitual)

* **`dealerships` (Concessionárias)** 1 ──< **`vehicles` (Veículos)**: Uma concessionária pode possuir zero ou muitos veículos vinculados em seu estoque, mas um veículo pertence obrigatoriamente a uma única concessionária (relação de 1-para-N). Regras de negócio impedem a exclusão de uma concessionária que possua registros ativos associados na tabela filha.

---

### 1.2. DDL e Estrutura das Tabelas

Abaixo encontra-se a modelagem física utilizada pelo Spring Data JPA / Hibernate para a criação e gerenciamento das tabelas:

```sql
-- Tabela de Concessionárias
CREATE TABLE dealerships (
    id UUID PRIMARY KEY,
    corporate_name VARCHAR(255) NOT NULL,
    cnpj VARCHAR(14) NOT NULL UNIQUE,
    cep VARCHAR(8) NOT NULL,
    street VARCHAR(255) NOT NULL,
    number VARCHAR(50) NOT NULL,
    neighborhood VARCHAR(100) NOT NULL,
    city VARCHAR(100) NOT NULL,
    state VARCHAR(2) NOT NULL,
    foundation_date DATE NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP WITHOUT TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITHOUT TIME ZONE
);

-- Tabela de Veículos
CREATE TABLE vehicles (
    id UUID PRIMARY KEY,
    brand VARCHAR(100) NOT NULL,
    model VARCHAR(100) NOT NULL,
    fuel_type VARCHAR(50) NOT NULL,
    color VARCHAR(50) NOT NULL,
    manufacture_year INT NOT NULL,
    chassis VARCHAR(17) NOT NULL UNIQUE,
    price NUMERIC(15, 2) NOT NULL,
    external_color VARCHAR(50),
    image_url TEXT,
    dealership_id UUID NOT NULL,
    CONSTRAINT fk_vehicle_dealership 
        FOREIGN KEY (dealership_id) 
        REFERENCES dealerships(id) 
        ON DELETE RESTRICT,
    created_at TIMESTAMP WITHOUT TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITHOUT TIME ZONE
);

-- Índices para otimização de buscas frequentes
CREATE INDEX idx_vehicles_dealership ON vehicles(dealership_id);
CREATE INDEX idx_dealerships_cnpj ON dealerships(cnpj);

```

---

### 1.3. Decisões de Modelagem e Boas Práticas

* **Identificadores Universais (UUIDs):** Utilização de `UUID` gerados na camada de aplicação para chaves primárias, evitando exposições de IDs sequenciais (prevenindo enumeração de registros) e facilitando arquiteturas distribuídas.
* **Integridade Referencial (`ON DELETE RESTRICT`):** A foreign key entre `vehicles` e `dealerships` possui restrição de exclusão. Caso uma tentativa de remoção de concessionária com vínculos ocorra, a restrição do banco atua em conjunto com a regra de negócio do Java para bloquear a transação.
* **Tipos Monetários e Precificação:** O campo `price` da entidade de veículos utiliza `NUMERIC(15,2)` para prevenir erros de arredondamento inerentes a tipos de ponto flutuante (`float`/`double`).
* **Profile de Testes com H2:** Embora o PostgreSQL seja utilizado em produção e via Docker Compose, o ambiente de testes automatizados (`E2EApiTest`) sobe de forma isolada com o banco em memória **H2**, garantindo alta velocidade de execução sem dependências externas.

---

## 2. Object Storage (MinIO / S3)

Para gerenciar o ciclo de vida de arquivos binários (como fotos e mídias de catálogo dos veículos) sem sobrecarregar o banco de dados relacional, implementamos um serviço de armazenamento de objetos compatível com a API do **Amazon S3** (utilizando o **MinIO** em ambiente local/desenvolvimento).

### 2.1. Arquitetura de Resiliência e Tolerância a Falhas

O fluxo de upload de imagens foi desenhado sob uma premissa de **arquitetura não bloqueante e resiliente**:

* **Operação Desacoplada:** O processo de envio do arquivo para o bucket do MinIO ocorre após a validação inicial do payload.
* **Isolamento de Falhas:** Caso o container do MinIO caia ou apresente instabilidade de rede durante uma requisição de cadastro ou atualização de veículo, **a operação principal não é abortada**. O registro do veículo é persistido com sucesso no PostgreSQL e a API retorna um feedback descritivo informando que os dados textuais foram salvos, mas o upload da imagem falhou temporariamente.
* **SDK Nativo:** A comunicação é intermediada pelo `AWS SDK v2` para Java, garantindo assinaturas de requisição seguras e compatibilidade nativa com storages em nuvem (como AWS S3 na transição para ambientes produtivos).