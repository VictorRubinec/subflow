# SubFlow

**Plataforma vertical de gestão de clubes de assinatura** — comércio por assinatura e fulfillment em uma única interface: planos, assinantes, estoque, entregas, financeiro e integrações, com cobrança recorrente, logística e conformidade LGPD.

> **EN:** Vertical SaaS platform for subscription-club operations — subscription commerce and fulfillment in a single interface: plans, subscribers, inventory, deliveries, finance and integrations, with recurring billing, logistics and LGPD (Brazilian data-protection) compliance.

## O que ele é — e o que não é

O SubFlow **não é um CRM**: não há funil de vendas, pipeline de leads ou campanhas de marketing. Ele é o **sistema operacional do clube de assinatura** — a camada que liga a venda recorrente à operação física e ao dinheiro: plano e composição de insumos → estoque → separação, etiqueta e entrega → avaliação e reclamação → saldo e saque. Em categorias de mercado: *subscription commerce & fulfillment platform*, com elementos de OMS (gestão de pedidos) e backoffice financeiro, em modelo B2B2C — a plataforma serve o clube, que serve o assinante, inclusive via integração headless com o site do clube.

## O problema

Clubes de assinatura operam com planilhas e ferramentas desconectadas: cadastro de assinantes em um lugar, fila de entregas em outro, financeiro em um terceiro. O SubFlow centraliza a operação diária — do assinante ao Pix de saque — com dados pessoais protegidos por padrão.

## O que tem dentro

| Módulo | O que faz |
|---|---|
| Dashboard | KPIs com sparklines, evolução de assinaturas, funil de entregas e widgets configuráveis |
| Assinantes | Gestão com filtros combináveis, PII mascarado (LGPD) e exportação CSV protegida |
| Entregas | Pipeline logístico por estágio, etiquetas individuais ou em lote (10×15) e rastreamento |
| Estoque | Insumos, categorias, fornecedores e desbloqueio automático de pedidos |
| Avaliações e reclamações | Filtros, fotos, resposta do clube e fluxo de tratativa com reposição ou estorno |
| Planos | Catálogo com repartição financeira e composição de insumos, com prévia ao vivo |
| Financeiro | Saldos, receita por período e meio de pagamento, extrato filtrável e saque via Pix |
| Integrações | Sites conectados, chaves de API, domínios autorizados (CORS), segredo HMAC-SHA256, contratos REST/Webhooks e monitor de logs com reenvio |
| Configurações | Blocos de geral, clube, aplicação e perfil, com navegação responsiva |

## Arquitetura

```mermaid
flowchart LR
    UI[React 19 + TypeScript] --> Router[TanStack Router]
    UI --> Query[TanStack Query]
    UI --> Store[Zustand]
    UI --> Forms[React Hook Form + Zod]
    Router --> Features[Módulos: dashboard, assinantes,<br/>entregas, estoque, financeiro...]
```

- **Design system próprio:** Tailwind CSS v4 + Radix UI, tokens light/dark, contraste WCAG 2.2 AA e modo de densidade compacta.
- **Estado:** servidor com TanStack Query; cliente com Zustand; formulários validados com Zod.
- **Qualidade:** Vitest em Browser Mode (Playwright Chromium), ESLint, Prettier e Knip para código morto.

Detalhes de telas e pastas em [`frontend/README.md`](frontend/README.md).

## Stack

React 19 · TypeScript · Vite 8 · Tailwind CSS v4 · Radix UI · TanStack Router/Query · Zustand · React Hook Form · Zod · Recharts · Vitest · Playwright · pnpm

## Como rodar

Pré-requisito: Node.js com pnpm (o projeto fixa `pnpm@12.23.0` via `packageManager`).

```bash
cd frontend
pnpm install
pnpm dev
```

Testes e qualidade:

```bash
pnpm test          # Vitest em Browser Mode (Chromium headless)
pnpm lint          # ESLint
pnpm build         # type-check + build de produção
```

## Estrutura do repositório

```text
frontend/     # Aplicação React (código-fonte)
prototypes/   # Protótipos de interface
reviews/      # Materiais de avaliação
brand/        # Identidade visual
index.html    # Build publicado na raiz
```

## Status

Front-end em evolução ativa (versão 2.2.1 no `package.json`). Este repositório contém a camada web do produto; contratos de integração (REST v1 e webhooks) estão documentados na própria interface, no módulo de Integrações.
