# noctum-spec

  OpenAPI specification and generated TypeScript clients for Noctum Protocol.

  Single source of truth for all 19 API endpoints. Codegen produces:
  - **Zod validators** — used by the API server for input/output validation
  - **React Query hooks** — used by the frontend for data fetching

  ## Structure

  ```
  openapi.yaml              — OpenAPI 3.0 spec (19 endpoints)
  orval.config.ts           — Orval codegen config
  generated/
    zod/src/                — Generated Zod schemas and validators
    react-query/src/        — Generated React Query hooks
  ```

  ## Regenerate Clients

  ```bash
  pnpm install
  pnpm run codegen
  ```

  ## API Base URL

  ```
  https://noctum.io/api
  ```

  ## Part of Noctum Protocol

  - [noctum](https://github.com/noctum-privacy/noctum) — React frontend
  - [noctum-api](https://github.com/noctum-privacy/noctum-api) — Express REST API
  - [noctum-contracts](https://github.com/noctum-privacy/noctum-contracts) — Solidity privacy pools
  - [noctum-db](https://github.com/noctum-privacy/noctum-db) — PostgreSQL schema

  ## License

  MIT
  