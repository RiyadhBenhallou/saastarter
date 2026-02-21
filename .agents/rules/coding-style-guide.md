---
trigger: always_on
---

# AI Coding Instructions & Architecture Guide

Welcome! As an AI agent working on this Next.js 14+ SaaS project, you must strictly follow the architectural patterns and coding style guidelines defined in this document. This project uses a Domain-Driven Design (DDD) layered architecture adapted for Next.js App Router.

## Project Architecture Overview

The codebase is organized to separate concerns, improve maintainability, and ensure scalability. Do not mix database queries, business logic, and UI code.

### 1. `app/` (Next.js App Router)

- **Role**: Routing and entry points to the application.
- **Rules**:
  - Keep directories structured by route (e.g., `(auth)`, `(dashboard)`, `api`).
  - Route components should be thin. They handle extracting params/searchParams and passing them to Server Actions or Use Cases.
  - Colocate _feature-specific_ Server Actions here (near the route that uses them) for smaller, localized features. Promote them to `lib/actions/` only when shared across multiple features.

### 2. `components/` (UI & Presentation)

- **`components/ui/`**: Generic, dumb UI primitives (mostly shadcn components). Do not modify these unless globally required.
- **`components/features/`**: Domain-specific composed components (e.g., `features/billing/pricing-cards.tsx`). Group components by the domain or feature they support.

### 3. `lib/db/` (Database Layer)

- **Role**: Drizzle ORM client initialization and database schemas.
- **Rules**:
  - Place schemas in `lib/db/schema.ts` (or `lib/db/schema/` grouped by domain if the file gets too large).
  - Do not place data-fetching queries here. Only define schemas and relationships.

### 4. `lib/data-access/` (Data Access Layer)

- **Role**: Directly interacts with the database (Drizzle queries and mutations).
- **Rules**:
  - **Group by domain** (e.g., `users.ts`, `billing.ts`).
  - No business logic or authorization checks belong here. This layer only performs raw database operations (CRUD).
  - Return typed data from the database.

### 5. `lib/use-cases/` (Business Logic / Services)

- **Role**: Core business logic.
- **Rules**:
  - **Group by domain** (e.g., `users.ts`, `billing.ts`).
  - This is where you perform authorization checks, complex validations, process payments, send emails, or orchestrate multiple data-access calls.
  - Server actions, API routes, or React Server Components should call _Use Cases_, **not** `data-access` directly when business rules apply.

### 6. `lib/actions/` (Shared Server Actions)

- **Role**: Next.js Server Actions (`"use server"`).
- **Rules**:
  - Keep these as **thin controllers**. They should only:
    1. Receive input from the client.
    2. Validate input using Zod schemas (`lib/validations/`).
    3. Delegate the actual work to a Use Case (`lib/use-cases/`).
    4. Return standardized responses (e.g., success/error states) to the client.
  - Group by domain (e.g., `users.ts`).

### 7. `lib/validations/`

- **Role**: Zod schemas for input validation.
- **Rules**:
  - Define all Zod schemas here, grouped by domain.
  - Types are inferred from these schemas (`export type UserDto = z.infer<typeof userSchema>`). _Do not_ define Typescript interfaces alongside them.

### 8. `lib/types/`

- **Role**: Shared TypeScript interfaces and types.
- **Rules**:
  - Only for types that are _not_ inferred from Zod schemas (e.g., third-party API types, strictly frontend prop shapes that are highly reused).

### 9. `lib/utils/`

- **Role**: Pure helper functions (`cn`, date formatting, string manipulation).
- **Rules**:
  - Functions here must have absolutely no side effects and no external dependencies like database access.

### 10. `config/`

- **Role**: Application configuration and environment variable validation.
- **Rules**:
  - Use `t3-env` or similar Zod-based validation to ensure environment errors throw at build time, not runtime.

### 11. `hooks/`

- **Role**: Custom React hooks.
- **Rules**:
  - Hooks should be pure and reusable. Feature-specific hooks can remain in `components/features/` if they aren't used elsewhere.

---

## AI Implementation Rules

When generating code, always adhere strictly to this layered approach:

1. **Never skip layers**: A Server Action must not execute raw Drizzle queries. It must call a Use Case, which calls Data Access.
2. **Fail Fast**: Validate early in server actions using schemas from `lib/validations/`.
3. **No `any`**: Strictly type all parameters and return types. Rely heavily on Zod inference.
4. **Group by Domain**: As the application grows, group logic by domain entities (e.g., `users`, `billing`, `workspaces`) inside `data-access`, `use-cases`, and `actions`, rather than creating massive file dumps.
5. **Always read this guide** (or remember it) before proposing significant architectural additions.
