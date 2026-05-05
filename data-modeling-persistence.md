# Data Model & Persistence

We use SQLite for local persistence and a "Provider" pattern to switch between mock and real data.

### Core Schema
We track three main entities:
- **Counterparties:** The companies (Partners) using Altizam.
- **Members:** The users belonging to those companies.
- **Requests:** Mint and Redeem transactions.

```mermaid
erDiagram
    COUNTERPARTIES ||--o{ MEMBERS : has
    COUNTERPARTIES ||--o{ REQUESTS : initiates
    MEMBERS ||--o{ REQUESTS : creates
```

### The JSON Pattern
Instead of complex relational mapping for banks and wallets, we store them as JSON blobs in `data_json` columns. 
- **Pros:** We can change the onboarding fields without breaking migrations.
- **Pros:** When a Request is created, we "snapshot" the current bank/wallet info into the request itself, so history is never lost even if the user changes their bank later.

### Audit Triggers
Triggers are defined in `schema.ts`. They watch the tables and automatically push deltas to `audit_log`. 
- **No App Logic needed:** The database handles the logging itself.
