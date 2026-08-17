# Documentação Técnica do Frontend - Dealership Management

Esta documentação detalha a arquitetura, as escolhas tecnológicas, os fluxos de dados, os componentes e a suíte de testes E2E desenvolvidos para o frontend do sistema Dealership Management (DM).

## 1. Visão Geral da Arquitetura e Estrutura de Pastas

O projeto foi construído utilizando Next.js 15 (App Router) sob uma abordagem modular baseada em features (Feature-Driven Development / Feature-Sliced Design). A divisão de pastas isola responsabilidades de forma estrita para reduzir o acoplamento, facilitar o ownership e escalar sem criar um monólito de componentes genéricos:

* `app/`: Contém as páginas base do Next.js (rotas para listagens, telas de criação e edição de concessionárias e veículos).


* `src/features/dealerships`: Módulo isolado de concessionárias, contendo subpastas para APIs, Hooks do TanStack Query, Modelos/Schemas Zod e Componentes de UI específicos.


* `src/features/vehicles`: Módulo isolado de veículos.


* `src/shared/`: Elementos transversais da aplicação, incluindo componentes genéricos, provedores, cliente Axios configurado, utilitários de formatação e esquemas globais.



## 2. Stack Tecnológica
```
| Camada | Tecnologia | Propósito |
| --- | --- | --- |
| **Framework** | Next.js 15 / React 19 | Renderização no lado do cliente/servidor e roteamento baseado em arquivos.
|
| **Estilização** | Tailwind CSS / Shadcn/UI | Design system moderno, responsivo e baseado em componentes acessíveis.
|
| **Gerenciamento de Estado** | TanStack Query (React Query) | Cache, paginação, sincronização, invalidação seletiva e mutações assíncronas de dados do servidor.
|
| **Validação** | Zod & React Hook Form | Validação rigorosa de esquemas no cliente, higienização de payloads e controle de performance em formulários.
|
| **Requisições HTTP** | Axios | Cliente HTTP com suporte a interceptors.
|
| **Testes E2E** | Playwright | Validação automatizada de fluxos críticos de ponta a ponta (Criação, ViaCEP e Exclusão).
|
```

## 3. Decisões Técnicas e UX

* **Confiabilidade:** Utilização do Zod para validar e higienizar payloads no client-side.


* **Resiliência a Mudanças:** Centralização do parse de respostas nos schemas. Se o backend alterar o contrato, o erro é contido em um ponto previsível.


* **Performance:** O React Query gerencia cache e invalidação seletiva, atualizando as listagens sem recarregar a página inteira.


* **Feedback Visual:** Implementação de skeletons para estados de loading, empty states e tratamento global de erros.



## 4. Domínios de Negócio e Funcionalidades

### 4.1. Concessionárias (Dealerships)

O módulo de concessionárias permite o gerenciamento completo do backoffice de unidades:

* **Autocomplete via ViaCEP:** Ao preencher e disparar o evento de `blur` no campo CEP, o sistema consulta a API do ViaCEP e preenche automaticamente os campos de logradouro, bairro, cidade e estado.


* **Validação de CNPJ:** Integração com validação estrutural no Zod e checagem ativa com o backend integrado ao OpenCNPJ.


* **Gestão de Status:** Capacidade de ativar ou desativar concessionárias diretamente pela listagem ou pela tela de edição.



### 4.2. Veículos (Vehicles)

Gerenciamento de estoque de veículos atrelados às concessionárias:

* **Múltiplos Combustíveis:** Suporte a Gasolina, Etanol, Flex, Diesel, Elétrico e Híbrido.


* **Formatação Monetária:** Valores exibidos e convertidos dinamicamente em Reais (BRL).


* **Upload de Imagens:** Envio de mídias via `multipart/form-data` com armazenamento integrado ao MinIO.



## 5. Paginação Integrada

As listagens de concessionárias e veículos estão sincronizadas com o backend através de paginação baseada em parâmetros de query string (`?page=0&size=10`). Os hooks do React Query utilizam `keepPreviousData` para garantir transições suaves entre páginas sem saltos visuais na tabela.

## 6. Suíte de Testes E2E com Playwright

Os testes automatizados cobrem cenários críticos de uso:

* **`dealership.spec.ts`:** Mocka a rota do ViaCEP e intercepta a requisição POST de criação para assegurar independência de APIs externas de terceiros durante os testes.


* **`vehicle.spec.ts`:** Valida mensagens de erro do Zod com submissão vazia, preenche o cadastro com chassi gerado dinamicamente via timestamp para evitar conflitos de Unique Constraint, realiza o upload simulado em memória e valida a exclusão segura com confirmação via modal do Shadcn.



## 7. Guia de Comunicação entre Camadas e Estrutura de Pastas

### Como cada camada se comunica?

O fluxo de dados segue uma arquitetura unidirecional e em camadas bem definidas:

* **Páginas (`app/` ou `features/*/ui/`)**: O usuário interage com a interface (React Components). Ao realizar ações (como submeter um formulário ou carregar uma tela), elas invocam os Hooks customizados.


* **Hooks (`features/*/hooks/`)**: Utilizam o TanStack Query para gerenciar o estado assíncrono. Eles acionam as funções de Serviço de API.


* **Serviços de API (`features/*/api/` e `shared/api/`)**: Utilizam o cliente HTTP (Axios) para disparar requisições REST para o backend Spring Boot. Os dados retornados são validados em tempo de execução utilizando os Schemas do Zod.


* **Retorno de Estado**: O resultado validado flui de volta para o Hook, atualizando o cache do React Query e re-renderizando a UI de forma reativa.



### Para que serve cada pasta e tipos de arquivos guardados

* **`app/`**: Rotas da aplicação baseadas no Next.js App Router. Contém arquivos `page.tsx` (pontos de entrada de rotas) e `layout.tsx` (estruturas compartilhadas).


* **`src/features/`**: Módulos de domínio isolados (ex: `dealerships`, `vehicles`).


* `api/`: Funções assíncronas de requisição HTTP (Axios) e chaves de cache (`query-keys`).


* `hooks/`: Custom hooks do React Query para consultas (`useQuery`) e mutações (`useMutation`).


* `model/schemas/`: Definições de contratos e validações estruturais utilizando Zod.


* `ui/`: Componentes visuais específicos da feature (formulários, tabelas, skeletons de carregamento).




* **`src/shared/`**: Recursos globais reutilizáveis em toda a aplicação.


* `api/`: Configuração global do cliente Axios e instâncias de query client.


* `lib/`: Funções utilitárias puras (formatadores de CNPJ, CEP, moeda, datas e validadores).


* `model/`: Schemas genéricos (como esquemas de paginação).


* `ui/`: Componentes visuais globais (barras de navegação, estados vazios).




* **`components/ui/`**: Componentes primitivos de interface do design system (Shadcn/UI: botões, inputs, modais, etc.).



## 8. Conceitos Fundamentais

* **React**: Biblioteca baseada em componentes para construção de interfaces reativas utilizando o conceito de Virtual DOM e estado reativo (`useState`, `useEffect`).


* **TypeScript**: Superset do JavaScript que adiciona tipagem estática opcional, garantindo segurança em tempo de desenvolvimento e melhor autocompletação.


* **NextJS (vs Vite)**: Framework full-stack baseado em React utilizado neste projeto, focado em Server-Side Rendering (SSR), App Router e otimizações nativas de performance.



## 9. Tecnologias Utilizadas no Projeto (Checklist)

Da lista de tecnologias sugeridas, o projeto utiliza ativamente:

* **TanStack Query [React Query]**: Utilizado extensivamente em todos os hooks para cache, paginação e sincronização de dados do servidor.


* **React Hook Form**: Gerencia a performance e o estado dos formulários de Concessionárias e Veículos sem re-renderizações desnecessárias.


* **Zod**: Utilizado em conjunto com o React Hook Form (via `@hookform/resolvers`) para validação estrita de DTOs e inferência de tipos.


* **shadcn/ui**: Base do Design System do projeto, fornecendo componentes acessíveis e customizáveis com Tailwind CSS (como botões, inputs e diálogos de confirmação).

## 10. Guia de Instalação e Execução (Runbook)

```bash
# Clonar o repositório e navegar para a pasta do frontend
cd frontend/dealership-ui

# Instalar as dependências
npm install

# Iniciar o servidor de desenvolvimento
npm run dev

# Executar a interface gráfica de testes do Playwright
npx playwright test --ui

```