# Arquitetura Frontend

Nosso frontend foi desenhado com foco em resiliência e experiência do usuário (UX). 

## Tecnologias Utilizadas
* Next.js App Router
* React + TypeScript Strict Mode
* React Query (Gerenciamento de cache e estado do servidor)
* React Hook Form + Zod (Validação de formulários)
* Tailwind CSS + Componentes UI
* Axios (Requisições HTTP com interceptors)

## Estrutura de Pastas (Feature-Sliced Design)
Separamos a arquitetura por domínio para reduzir o acoplamento, facilitar o ownership e escalar sem criar um monólito de componentes genéricos.
* `/app`: Rotas da aplicação (App Router)
* `/src/features/dealerships`: Módulo isolado de concessionárias
* `/src/features/vehicles`: Módulo isolado de veículos
* `/src/shared`: Componentes genéricos, provedores e utilitários (API, lib, ui)

## Decisões Técnicas e UX
* **Confiabilidade:** Utilizamos o Zod para validar e higienizar payloads no client-side.
* **Resiliência a Mudanças:** Centralizamos o parse de respostas nos schemas. Se o backend alterar o contrato, o erro é contido em um ponto previsível.
* **Performance:** O React Query gerencia cache e invalidação seletiva, atualizando as listagens sem recarregar a página inteira.
* **Feedback Visual:** Implementação de skeletons para estados de loading, empty states e tratamento global de erros.