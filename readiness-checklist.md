# Integration Checklist

We need the following keys and configs from the admins to go live.

### 1. Internal SSO (JumpCloud)
- [ ] **Client ID & Secret:** From the Altizam OIDC app in JumpCloud.
- [ ] **Issuer URL:** The discovery endpoint.
- [ ] **Whitelist:** Ensure `https://dashboard.altizam.io/api/auth/callback/jumpcloud` is a valid redirect.

### 2. Partner Auth (WorkOS)
- [ ] **Production API Key:** From the WorkOS dashboard.
- [ ] **Client ID:** For the OIDC flow.
- [ ] **Webhook Secret:** For real-time user updates.

### 3. Custody (Fireblocks)
- [ ] **API User & Key:** For the Treasury POC view.
- [ ] **Vault ID:** The specific vault we're monitoring.
- [ ] **Asset ID:** (e.g., `USD`, `USDC`).

### 4. Storage (AWS)
- [ ] **S3 Bucket:** For onboarding evidence.
- [ ] **IAM Credentials:** With Read/Write access to that bucket.

### 5. GitHub Actions (Automation)
For the **Automatic Google Drive Sync**:
- [ ] **Google Service Account JSON:** A service account with "Editor" access to your target Drive folder.
- [ ] **GDRIVE_FOLDER_ID:** The unique ID of your personal Google Drive folder.
- [ ] **GitHub Secrets:** Add these keys to the repo settings under `Actions` secrets.
