# TCR — Access Review Log

Quarterly review of everyone with access to systems that store or process Tri-Cities' financial data
(policy: tcr-plaid-policies, §1 "Access reviews"). Reviewer: Joseph Goff, security contact.
Next review due: **2027-03-15**.

---

## Review 1 — 2026-12-15

### 1. Business application (CMS), Tri-Cities project — 40 member rows
- **Financial data (Business / Finances, Plaid)** is limited to level 8+ (Tri-Cities override: Business view ≥ 8, edit ≥ 8).
  Who that is:
  - opendreamstudios@gmail.com — 9, platform developer account
  - Will Fallon (william.fallon@tcrandc.com) — 8, owner
  - Patrick Fallon (patrick.fallon@tcrandc.com) — 8
  - Justin Blair (justin.blair@tcrandc.com) — 8
- **Everyone else is level 4** (employee access, no financial data): 32 employee rows, all marked current, none terminated.
  10 of them have registered an account; 22 are invited but have never signed in.
- **Non-employee rows at level 4**, to confirm:
  - joeygoff13@gmail.com (Joey Goff) — keep
  - joeygoff9@gmail.com — test login
  - tricitiesremodelingdev@gmail.com — automation account
  - william.robert.fallon@gmail.com — Will's personal account
- **Two-step sign-in:** required at sign-in for every email-and-password account (live 2026-12-15).
  Google / Apple sign-ins use the provider's own two-step.

### 2. Cloud infrastructure (AWS, account 190094833043)
- Root account: MFA on.
- No person has a console login. There are 5 programmatic users, each with 1 active key and used recently:
  dev-cms-user, devcms-kms-a1, devcms-kms-mac, devcms-media-signer, friday.
- The production server uses an instance role, with no stored keys.

### 3. Servers
- server_a1 (Hetzner): SSH by key only (password login off; root key-only).
  6 keys on the service account and 1 root key.
- Production database: private (no public address). Per-client database users, encryption required.

### 4. Source code (GitHub, open-dream-studios/dev-cms)
- Owner: open-dream-studios (admin, two-step on as of 2026-12-15).
- Collaborators with write access: opendreamstudiosa1 (Open Dream's second account), gwynngm, xkabot (Andrew Isaacson).
- Deploy keys: friday-a1-readonly (read only).

### 5. Plaid dashboard (Tri-Cities team)
- 1 active member: Joseph Goff (joeygoff13@gmail.com), Admin. No pending invites.
- Plaid's team page shows **2FA: Off** for this member — see Findings.

### 6. Software end-of-life check (added 2026-12-16)
| Software | Version | End of support | Status |
|---|---|---|---|
| Node.js (production server) | 20 → 22 | 20: 2026-04-30 · 22: 2027-04-30 | Upgraded to 22 on 2026-12-16; plan the move to 24 before 2027-04 |
| Node.js (server_a1, check server) | 22 | 2027-04-30 | Same plan |
| Debian (base image) | 12 bookworm | 2028-06 | OK |
| MySQL (AWS RDS) | 8.4 LTS | 2032-04 | OK |
| Next.js / React Native (Expo) | current releases | rolling | Kept current |

### Findings and actions
| # | Finding | Action | Status |
|---|---|---|---|
| 1 | GitHub collaborators gwynngm and xkabot have write access to the code | Removed both; only opendreamstudiosa1 remains | Closed 2026-12-16 |
| 2 | Plaid team page shows 2FA Off for the only member | Plaid shows no 2FA option for Google sign-in; covered by Google two-step on the account | Closed 2026-12-16 |
| 3 | 22 employee invites never used | Keep: employees, at level 4 with no financial access | Reviewed, no change |
| 4 | Non-employee level-4 rows (test, automation, personal) | Keep: none has financial access | Reviewed, no change |

Reviewed by: ______________________  Date: 2026-12-15
