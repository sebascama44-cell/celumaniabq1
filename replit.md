# Workspace

## Overview

pnpm workspace monorepo using TypeScript. This project is **Celumaniabq** — a full business management system for a technology/mobile accessories store.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **Frontend**: React + Vite + Tailwind CSS + Wouter routing

## Artifacts

- **celumaniabq** (`/`): Main web application — inventory, point of sale, cash register, service orders, dashboard
- **api-server** (`/api`): Express backend API

## Features

1. **Dashboard**: Today/month/year sales totals, low stock alerts, pending service orders, top products chart
2. **Inventario**: Full product CRUD — cost price, sale price, stock, units sold. Categories: Celular, Forro, Vidrio Templado, Cargador, Audifono, Accesorio, Otro
3. **Ventas (POS)**: Fast point-of-sale interface — search products, add to cart, adjust price/qty, select payment method (Efectivo/Transferencia)
4. **Historial**: Sales history with date filtering and expandable sale details
5. **Caja**: Cash register — daily efectivo vs transferencia totals, manual income/expense entries
6. **Servicio Técnico**: Technical service orders — device brand/model, customer info, issue, status (sin_revisar/pendiente/entregado), repair cost

## Database Schema

- `products` — inventory with cost/sale prices, stock, sold count
- `sales` — sales transactions with payment method
- `sale_items` — line items per sale
- `cash_transactions` — cash/transfer register entries (auto-created on each sale)
- `service_orders` — tech service management

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

## Color Palette

- Primary: vivid orange (#FF6B00 range)
- Background accent: pastel orange (#FFCBA4 range)
- Logo: placeholder with dashed border (user will insert their own logo)

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
