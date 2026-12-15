# Contributing to Autonomous AI Code Reviewer

Thank you for your interest in contributing! This project welcomes bug reports, documentation improvements, test additions, and new features.

## Project Components

- `client/` — Next.js 14 + Tailwind CSS dashboard (`npm run dev`, `npm run lint`, `npm run build`)
- `server/` — Express API, GitHub OAuth, webhook handler, and BullMQ worker (`npm test`)
- `agent-service/` — FastAPI + LangGraph multi-agent reviewer (`pytest -m "not integration"`)

## Development Workflow

1. Fork the repository and create a branch from `main`:
   ```bash
   git checkout -b feature/your-change
   ```
2. Make focused, well-tested changes and keep documentation in sync.
3. Run the relevant test suites before opening a Pull Request:
   ```bash
   # Server unit tests
   cd server && npm install && npm test

   # Agent service unit tests (non-integration)
   cd agent-service && pytest -m "not integration"

   # Client lint
   cd client && npm install && npm run lint
   ```
4. Commit your changes with a clear, descriptive message and open a Pull Request against `main`.

## Pull Request Guidelines

- Keep PRs scoped to a single concern where possible.
- Do not commit `.env` files, API keys, or secrets.
- Add or update unit tests when changing behavior in `server/` or `agent-service/`.
