# Day 3 · Lab 3 — Service Principals and Microsoft Graph (Delegated Access)

> Hands-on lab from the CyberAndChill SC-300 bootcamp (independent practice, not official Microsoft training).
> SC-300 domain: **Plan and implement workload identities**

## Objective
Use my own app registration (`SC300-Lab-Graph`, from Lab 2) to get a **delegated** access token through the
**device-code flow**, then prove the permission boundary:
- `GET /me` (read my own profile) → **200 OK**
- `GET /users` (list the directory) → **403 Forbidden** (intended negative control)

## Environment
| Item | Value |
|---|---|
| Tenant | Nonproduction Entra test tenant (Security Defaults ON) |
| Client app | `SC300-Lab-Graph`: single tenant, public client, delegated Microsoft Graph `User.Read` only |
| Signed-in user | `<account used, e.g. SC300-Lab-Admin>` |
| Client | Small read-only Python 3 script provided by the course (not included in this repo). Standard library only. |
| Credentials | No client secret, no certificate, no token written to disk |
| Cost | No Azure resources; no extra licenses |

## Key concepts
- **Microsoft Graph:** Microsoft's API for Entra ID and Microsoft 365 data.
- **Device-code flow:** the client shows a short code; the user signs in on Microsoft's own page; the client
  receives a token. The app never sees the user's password.
- **Delegated token:** the app acts *on behalf of the signed-in user*, limited to the scopes the app was granted.
- **Consent:** the user approves `User.Read` for *themselves only*. Admin (tenant-wide) consent is not used.
- An admin role held by the **person** does not add scopes to the **app's** token. That's why `/users` is denied.

## Steps and evidence

### 1. Verify the app and permission (from Lab 2)
SC300-Lab-Graph: public client flows enabled, only Microsoft Graph `User.Read` (Delegated), no admin consent.
(See Lab 2, Figures 2.4 and 2.5.)

### 2. Run the client
`python3 graph-profile.py --tenant <TENANT_ID> --client <CLIENT_ID> --username <LAB_USERNAME>`

<img width="856" height="97" alt="image" src="https://github.com/user-attachments/assets/48f36e5f-a2d6-4742-8311-1423f087e65d" />

*Figure 3.1 – Client requests a device authorization and displays Microsoft's verification address.*

### 3. Sign in and consent (user only)
<img width="221" height="292" alt="image" src="https://github.com/user-attachments/assets/327f4c74-e674-4ae8-ae57-ea04a581c9ba" />

*Figure 3.2 – Consent prompt for SC300-Lab-Graph requesting only "Sign in and read your profile." Accepted for this user only.*

### 4. Device authorized
<img width="222" height="166" alt="image" src="https://github.com/user-attachments/assets/15a58eed-cdb4-4b83-b9de-43a9545b648c" />

*Figure 3.3 – Microsoft confirms sign-in to SC300-Lab-Graph on the device.*

### 5–7. Results: allowed vs. denied
<img width="531" height="227" alt="image" src="https://github.com/user-attachments/assets/13e88aed-31ab-4bff-9627-2cd20fa2cfc8" />

*Figure 3.4 – Client summary: /me = 200, identity verified, /users = 403, no secret used, no tokens persisted.*

### 8. Verify in Entra
<img width="725" height="297" alt="image" src="https://github.com/user-attachments/assets/4abb32fb-93f6-466d-b377-b8645fe6451c" />

*Figure 3.5 – Sign-in logs for SC300-Lab-Graph: Interrupted at the consent step (6:00 PM), then Success after user consent (6:04 PM).*

![Figure 3.6](screenshots/day-03/lab-03/06-user-consent-record.png)
*Figure 3.6 – Enterprise app permissions: User.Read granted through user consent, not admin consent.*

## Results
| Check | Expected | Actual |
|---|---|---|
| `profile_read_http` (`/me`) | 200 | `<...>` |
| `expected_identity_verified` | true | `<...>` |
| `directory_list_negative_control_http` (`/users`) | 403 | `<...>` |
| Granted scopes | include `User.Read` (may include openid, profile, email) | `<...>` |
| `client_secret_used` | false | `<...>` |
| `tokens_persisted` | false | `<...>` |

## Validation checklist
- [ ] Token belongs to the expected lab user and tenant
- [ ] `/me` returned 200
- [ ] `/users` returned 403
- [ ] Consent was user-only (no admin consent)
- [ ] No application permission, client secret or certificate was created
- [ ] No token file written; P2 license allocation unchanged

## Findings / notes
- <What happened: consent prompt wording, extra "approve sign-in" step, MFA, anything different from the guide.>
- The 403 is the intended result. I did **not** add permissions to "fix" it.
- <If signed in as SC300-Lab-Admin: the account held an active Cloud Application Administrator role during this lab, and /users was still denied. App scopes, not user roles, limit a delegated token.>

## Cleanup / state after lab
- SC300-Lab-Graph and its user consent are kept as lab evidence. <Or: user consent revoked on DATE.>
- The client exited and kept no tokens.

## Skills demonstrated
OAuth 2.0 device authorization flow · delegated permissions and scopes · user vs. admin consent ·
Microsoft Graph API · least-privilege app design · sign-in log verification

## Redaction
Tenant IDs, client IDs, object IDs, request/correlation IDs, IP addresses, full UPNs and device codes are blurred.
No passwords, MFA codes, tokens or secrets appear in this repository.
