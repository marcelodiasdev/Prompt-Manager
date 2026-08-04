# Prompt Manager

A web app to create and manage AI prompts, built with the Next.js App Router and a strong testing and architecture foundation. Prompts are created with validation, persisted through a repository layer decoupled from the database, and mutated with Server Actions.

The project is built following **Clean Architecture** and **TDD**: business logic lives in use cases and repositories, isolated from Prisma and from the UI, and every layer is covered by tests.

## Tech Stack

- **Next.js 16** (App Router) + **React 19** + **TypeScript**
- **Server Actions** for mutations
- **Prisma** + **PostgreSQL** (via Docker Compose)
- **Tailwind CSS** + **shadcn/ui** for the UI
- **Zod** + **React Hook Form** for validation (added as the app grows)

## Testing

Following the testing pyramid:

- **Unit** — use cases and repositories with fakes and mocks
- **Integration** — Server Actions, forms and components
- **E2E** — Playwright, with parallel execution

Tooling: **Jest** + **React Testing Library** + **Playwright**.

## Getting started

    # install dependencies
    pnpm install

    # start the database (PostgreSQL) via Docker
    docker compose up -d

    # apply Prisma migrations and generate the client
    pnpm prisma migrate dev

    # run the dev server
    pnpm dev

Create a `.env` file from `.env.example` and set your `DATABASE_URL`.

## Scripts

| Script          | What it does                     |
| --------------- | -------------------------------- |
| `dev`           | Start the dev server             |
| `build`         | Production build                 |
| `start`         | Start the production server      |
| `lint`          | Run ESLint                       |
| `format`        | Format the code with Prettier    |
| `typecheck`     | Type-check with `tsc` (no emit)  |
| `test`          | Run the test suite               |
| `test:watch`    | Run tests in watch mode          |
| `test:coverage` | Run tests with a coverage report |

## Quality & DX

- **ESLint** + **Prettier** for consistent code
- **Lefthook** for Git hooks (lint/format/type-check on commit)
- **Clean Architecture** + **SOLID** to keep the domain decoupled from frameworks

## Architecture
