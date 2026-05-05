# WorkOS Local Development & Testing Guide

This document explains how to develop and test the Altizam Dashboard locally without requiring a live WorkOS account.

## Overview

The Altizam Dashboard uses WorkOS for partner user management (SSO, Invitations, and Password Resets). To ensure the project remains usable for all developers and frontend testers, we have implemented a **Mock WorkOS Service**.

## Local Configuration

To run the dashboard locally with mock authentication, ensure your `.env` file contains the following:

```env
# AUTH_MODE: "workos" for live integration, "mock" for local dev
AUTH_MODE=mock

# Better Auth Base URL (defaults to your local Vite port)
BETTER_AUTH_URL=http://localhost:5173
```

### Mock Mode Behavior

When `AUTH_MODE=mock` is enabled:

1.  **Login:** Any email address will be accepted as long as it exists in the local seeded SQLite database (`alice@acme.com`, `bob@acme.com`, etc.).
2.  **Invitations:** No actual emails are sent via WorkOS. Instead, the console will log the "Invitation Link" that would have been sent.
3.  **Organizations:** WorkOS Organizations are simulated in-memory.

## Testing the User Journey

1.  **Start the project:**
    ```bash
    bun run dev
    ```
2.  **Seeding Data:** If you are running for the first time, seed the local auth database:
    ```bash
    bun run seed-test-auth
    ```
3.  **Login:** Use the test credentials:
    - **Email:** `alice@acme.com`
    - **Password:** `password123`

## Moving to Live WorkOS

When you are ready to test the live WorkOS flow:

1.  Change `AUTH_MODE=workos` in `.env`.
2.  Add your `WORKOS_API_KEY` and `WORKOS_CLIENT_ID`.
3.  Restart the dev server.
