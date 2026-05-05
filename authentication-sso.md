# Auth & SSO Strategy

We use two different auth paths depending on who is logging in.

### 1. Internal Team (JumpCloud)
For our ops team, we use JumpCloud OIDC. It federates with Google so we have one single entry point.
- **Tool:** `better-auth` with the `genericOAuth` plugin.
- **Setup:** Ready for production keys; currently defaults to mock.

### 2. Partners (WorkOS)
For external companies, we use WorkOS. It handles the headache of onboarding different partners who might use SAML, Magic Links, or OIDC.
- **Abstraction:** We use a `WorkOSService` that toggles between a local mock and the live API.
- **Status:** Scaffolded and tested locally.

### Session Engine
All sessions are stored in the local `auth.db` (SQLite). We enforce an 8-hour max session life to keep things secure.
