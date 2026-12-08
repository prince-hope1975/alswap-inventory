# Alswap Inventory & POS

Multi-tenant inventory management and point-of-sale (POS) platform built with Next.js App Router, TypeScript, tRPC, Drizzle ORM, and PostgreSQL.

## Security and multi-tenant architecture

- **Tenant isolation.** Single PostgreSQL database with `tenantId` scoping across tables (`tenants`, `users`, `categories`, `products`, `customers`, `shifts`, `orders`, `orderItems`), enforced at the API layer through tRPC `tenantProcedure` middleware.
- **Role-based access control.** Four-tier RBAC (`SUPER_ADMIN`, `ADMIN`, `MANAGER`, `CASHIER`) attached to session state.
- **Authentication.** NextAuth Credentials provider with JWT session strategy, `bcryptjs` password hashing, and Zod input validation on API boundaries.

## Core modules

- **Inventory management.** SKU and barcode tracking, category management, stock deduction, and low-stock thresholds.
- **Point of sale.** Shift open/close reconciliation, order processing, receipt workflows, and barcode scanner input.
- **CRM and analytics.** Customer profiles, loyalty point tracking, and reporting views.

## Tech stack

- **Frontend:** Next.js (App Router), React, TypeScript, Tailwind CSS
- **API and data:** tRPC, Drizzle ORM, PostgreSQL, Zod
- **Auth and testing:** NextAuth.js, bcryptjs, Vitest

## Local setup

```bash
pnpm install
cp .env.example .env
./start-database.sh
pnpm db:push
pnpm dev
```

Run tests and typechecking:

```bash
pnpm test
pnpm typecheck
```
