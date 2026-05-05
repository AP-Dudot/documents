# Sprint Summary: Building the Altizam Baseline

We've moved the dashboard from a static mock to a fully persistent, auditable baseline. Everything is wired for local development but ready to plug into WorkOS and JumpCloud as soon as we have the keys.

### What's Done

#### Persistence & Auditing
- **Local DB:** We're now using SQLite (`app.db`) for counterparties, members, and requests. No more losing data on refresh.
- **Auto-Auditing:** Every change to a request or counterparty is logged automatically via SQLite triggers. It's bulletproof because it happens at the database level, not the app level.
- **Seeding:** Run `bun run seed-all` to get a fresh dev environment with Alice, Bob, and some test requests.

#### Identity & Auth
- **WorkOS:** Scaffolded the `WorkOSService`. It defaults to a mock locally but switches to the live SDK when you provide an API key.
- **JumpCloud SSO:** Wired `better-auth` with OIDC support for JumpCloud. It's ready for internal team logins once the client IDs are added.

#### Architecture
```mermaid
graph TD
    User -->|Auth| BetterAuth[Better Auth / WorkOS]
    BetterAuth -->|Session| AuthDB[(auth.db)]
    User -->|Data| Services[Request/User Services]
    Services -->|SQL| SQLite[(app.db)]
    SQLite -->|Trigger| Audit[Audit Log]
```

### Next Steps
- [ ] Connect JumpCloud OIDC.
- [ ] Plug in WorkOS Production keys.
- [ ] Connect Fireblocks Sandbox for the POC view.
