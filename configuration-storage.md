# High-Level Chunk: Configuration & Storage

## Description
This workstream focuses on the "Plug-and-Play" architecture of the dashboard. It ensures the application can seamlessly switch between local mock modes and live cloud environments through configuration.

## Rationale
*   **Provider Factory Pattern:** We use a factory to resolve clients (Mock vs SQLite vs Live). This allows frontend and backend developers to work offline without external dependencies while ensuring the code is "Production-Ready" by simply changing an environment variable.
*   **Object Storage Abstraction (`ObjectStore`):** We abstract S3/Memory storage to handle the complexity of file uploads. This ensures that onboarding evidence (PDFs, Images) can be stored locally during development and scaled to AWS S3 in production with zero changes to the business logic.
*   **Deterministic Environments:** By standardizing on `.env.example`, we ensure that new team members can get a fully functional "Altizam Environment" running in minutes.

## 1. Provider Factory Pattern
- **Mechanism:** A centralized factory (`factory.ts`) that resolves clients based on environment variables.
- **Key Variable:** `DATA_SOURCE` (values: `dummy`, `live`, `sqlite`).
- **Benefit:** Allows switching from mock data to persistent local data without code changes.

## 2. Object Storage (Blobs)
- **Abstraction:** `ObjectStore` interface for handling file uploads (onboarding documents, evidence).
- **Backends:**
    - `memory`: For fast local testing and CI.
    - `s3`: For production and persistent staging environments.
- **Switch:** Controlled via `ONBOARDING_STORAGE` environment variable.

## 3. Environment Strategy
- **.env.example:** Provides a baseline for all developers.
- **Local SQLite:** Defaults to `.data/app.db` but can be set to `:memory:` for ephemeral runs.
