# Technical Note: How we handle Auditing

To stay compliant, we need a high-fidelity log of everything that happens to requests and counterparties. We've implemented this at the database level using SQLite triggers.

### Why Triggers?
We went with triggers because they're "always on." Whether you update a record through the UI, a script, or a manual SQL command, the change gets logged to the `audit_log` table automatically.

### The Mechanism
1.  **On Insert:** We grab the full `data_json` blob and save it as the initial state.
2.  **On Update:** We capture the `OLD` and `NEW` snapshots. This lets us reconstruct exactly what changed and when.

### Audit Log Schema
- `table_name`: Which table was hit (`requests`, `members`, etc.)
- `record_id`: The PK of the modified record.
- `action`: `INSERT` or `UPDATE`.
- `old_data` / `new_data`: JSON snapshots.
- `changed_by`: The ID of the person making the change.
- `timestamp`: UTC time of the event.

### Checking the logs
You can check the logs directly via CLI:
```bash
sqlite3 .data/app.db "SELECT * FROM audit_log;"
```
