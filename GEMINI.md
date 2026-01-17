# Open-Agent Project Context

## Project Overview

**Open-Agent** is an open-source agentic AI system designed to perform real-world tasks by operating computers, browsers, and phones. It is a multi-agent system that allows collaboration between different AI models (OpenAI, Claude, Gemini, etc.).

**Architecture:** Monorepo managed by Yarn (Node.js) and Cargo (Rust).

- **Frontend:** React 19, Rspack, TailwindCSS, React Router, Zustand.
- **Backend (Server):** NestJS, Prisma (PostgreSQL), GraphQL, BullMQ, Rspack.
- **Backend (Native):** Rust, exposed to Node.js via N-API (`napi-rs`). Handles performance-critical tasks (tokenization, doc loading).
- **Tooling:** Custom CLI (`@afk-tools/cli`) for build and dev orchestration.

## Environment & Setup

- **Node.js:** `< 23.0.0` (Recommended: LTS).
- **Package Manager:** Yarn Berry (`v4.9.1`).
- **Rust:** Standard stable toolchain.
- **Database:** PostgreSQL (via Docker or local).
- **Cache:** Redis (via Docker or local).

### Initial Setup

1.  **Install Dependencies:**

    ```bash
    yarn install
    ```

    _Post-install scripts will run `yarn oa init` and setup Husky hooks._

2.  **Database Setup:**
    Ensure Docker is running, then start the infrastructure:

    ```bash
    cd .docker
    docker compose up -d
    ```

    _Create a `config.json` in `.docker/` based on `config.example.json` if deploying, or follow local dev setup._

3.  **Environment Variables:**
    Check `packages/backend/server/.env.example` (or similar) and configure `.env` if necessary.

## Key Commands

### Development

- **Start All (Web + Server):**
  ```bash
  yarn dev
  ```
- **Start Frontend Only:**
  ```bash
  yarn dev:web
  ```
- **Start Server Only:**
  ```bash
  yarn dev:server
  ```
  _Note: Server runs with `nodemon` and Rspack._

### Building

- **Build Project:**
  ```bash
  yarn build
  ```
  _Uses `yarn oa build` internally._

### Testing

- **Unit Tests (Global - Vitest):**
  ```bash
  yarn test
  ```
- **Server Tests (AVA):**
  ```bash
  yarn workspace @afk/server test
  ```
- **UI Tests:**
  ```bash
  yarn test:ui
  ```
- **Type Check:**
  ```bash
  yarn typecheck
  ```

### Quality & Maintenance

- **Lint & Format:**
  ```bash
  yarn lint
  ```
- **Fix Lint/Format Issues:**
  ```bash
  yarn lint:fix
  ```
  _Includes ESLint, Prettier, and OXLint._

## Directory Structure

- `packages/`
  - `backend/server`: Main Node.js/NestJS server application.
  - `backend/native`: Rust backend logic (N-API bindings).
  - `frontend/app`: Main React application.
  - `common/`: Shared libraries (error handling, env, graphql, etc.).
- `tools/`: Build tools and CLI.
  - `cli`: Source for the `afk` and `r` (runner) commands.
- `.docker/`: Docker Compose configurations for local dev and deployment.
- `blocksuite/`: Sub-project/dependency (likely editor related).

## Development Conventions

- **Language:** TypeScript (Node.js/Frontend) and Rust (Native).
- **Styling:** TailwindCSS and Vanilla Extract.
- **State Management:** Zustand (Frontend).
- **Bundling:** Rspack is used extensively for fast builds.
- **Git Hooks:** Husky is configured for pre-commit checks (linting, formatting).
- **Workspaces:** Use `yarn workspace <package-name> <command>` to run commands in specific packages.

## Notes for AI Agent

- When modifying the **backend**, check if the logic belongs in the NestJS server (`packages/backend/server`) or requires native performance (`packages/backend/native`).
- **Database Schema:** Managed by Prisma in `packages/backend/server`. Run `yarn prisma migrate dev` within that workspace to apply schema changes.
- **Custom Scripts:** The project uses a custom runner `r` (defined in `tools/cli`). Be aware of `yarn oa` commands which map to these scripts.
