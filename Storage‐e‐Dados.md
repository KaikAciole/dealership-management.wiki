# Banco de Dados e Armazenamento de Arquivos

## Banco de Dados Relacional (PostgreSQL)
Utilizamos o PostgreSQL em um container Docker para persistência de dados transacionais, garantindo integridade referencial entre Concessionárias e Veículos.

## Object Storage (MinIO / S3)
Para garantir alta disponibilidade no carregamento de imagens de veículos, implementamos um serviço de Storage compatível com a API do Amazon S3.
* **Resiliência:** O fluxo de upload de imagens foi desenhado como uma etapa não bloqueante. 
* **Tolerância a Falhas:** Caso o MinIO apresente instabilidade, o cadastro ou edição do veículo é concluído com sucesso e a interface informa que apenas a imagem falhou, preservando a operação principal.