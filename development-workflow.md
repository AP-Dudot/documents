# Dev Workflow: Quick Start

This repo is set up for "local-first" development. You don't need AWS or WorkOS keys to build features.

### 1. Bootstrap the DBs
Run this to set up your local `auth.db` and `app.db`:
```bash
bun run seed-all
```
*Note: This creates Alice, Bob, and some sample counterparties.*

### 2. Environment Setup
Keep your `.env` simple for local work:
```bash
DATA_SOURCE=sqlite
AUTH_MODE=mock
ONBOARDING_STORAGE=memory
```

### 3. Troubleshooting
- **Locked DB:** Close any other SQL editors or processes hitting the `.data/` folder.
- **Login Issues:** Make sure you've run the seed script. `alice@acme.com` is the go-to test user.
- **Clean Slate:** If things get weird, just `rm -rf .data/` and re-seed.

### 4. Running Tests
We use `vitest` with Bun. Keep it green:
```bash
bun run app test:run
```
