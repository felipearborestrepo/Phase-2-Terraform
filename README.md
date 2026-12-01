# Phase 2 Terraform

### Step 16: OIDC sign-in

**Goal:** Let NovaLab employees sign in to an app with Entra ID using OpenID Connect, and inspect the ID token to understand what the app receives.

**What I did:**
1. Granted the Terraform service principal `Application.ReadWrite.OwnedBy`, so it can manage only the app registrations it owns.
2. Defined the **NovaLab Employee Portal** app registration and service principal in Terraform, through a pull request, plan and approved apply.
3. Assigned the app to **NovaLab Synced Users**, so only enabled employees can sign in.
4. Wrote a Python app that signs in with the Authorization Code flow and PKCE, then prints the ID token's claims.
5. Tested access: an assigned user signed in.

<img width="1019" height="797" alt="Screenshot 2026-11-24 at 23 29 15" src="https://github.com/user-attachments/assets/d2a3aed5-4fd0-4ca3-a065-47671a19bf1d" />

<img width="819" height="542" alt="Screenshot 2026-11-24 at 18 05 38" src="https://github.com/user-attachments/assets/5ffd75f5-8d9f-47fd-a7dc-7cb5a824be37" />

<img width="1399" height="959" alt="Screenshot 2026-11-24 at 23 29 45" src="https://github.com/user-attachments/assets/3f7b9dbb-e161-45e9-b84c-796a3f9d436f" />

<img width="1260" height="707" alt="Screenshot 2026-11-24 at 15 06 58" src="https://github.com/user-attachments/assets/05f7fc3e-3454-4016-b341-2ded5f0ba168" />

<img width="849" height="640" alt="Screenshot 2026-11-24 at 17 02 58" src="https://github.com/user-attachments/assets/23a7e9e4-bb1e-4894-969d-361558e3d51c" />

**What OIDC is:**
OpenID Connect answers "who is this user?" for an app. It's built on OAuth 2.0 and returns a signed **ID token** (a JWT) describing the user.

**The flow (Authorization Code + PKCE):**

```
1. The app creates a random secret (code verifier) and its hash (code challenge)
2. The browser goes to Entra with client_id, redirect_uri, scopes and the code challenge
3. Entra signs the user in (password, MFA, Conditional Access, assignment check)
4. Entra redirects to http://localhost with a one-time authorization code
5. The app exchanges the code plus the code verifier for tokens
6. Entra checks the verifier matches the challenge, then returns the ID token
```

PKCE means a stolen authorization code is useless without the verifier, which never left the app. That's why a **public client** (an app on the user's device) can sign users in safely **without a client secret**.

| `Need admin approval` at sign-in | The tenant doesn't allow users to consent to apps, so the `User.Read` scope needed an admin's approval | Granted admin consent for the tenant (portal, or `az ad app permission admin-consent`). This restriction protects against consent phishing |

<img width="734" height="466" alt="Screenshot 2026-11-24 at 16 48 10" src="https://github.com/user-attachments/assets/dcbf06d8-fab3-40de-9736-5113022a1f81" />

<img width="816" height="622" alt="Screenshot 2026-11-24 at 18 09 27" src="https://github.com/user-attachments/assets/a3e719d6-8ac0-4831-a61c-b6b2da212ccb" />

**The app registration:**

| Setting | Meaning |
|---|---|
| `sign_in_audience = "AzureADMyOrg"` | Only accounts in my tenant |
| `public_client` + `http://localhost` | Runs on the device; Entra returns the code to a local port |
| `group_membership_claims = ["SecurityGroup"]` | Put the user's security group IDs in the token |
| `optional_claims` `email` | Add the email to the ID token |
| `required_resource_access` `User.Read` | Request permission to read the signed-in user's profile |
| `app_role_assignment_required = true` | Only assigned users and groups can sign in |


<img width="716" height="606" alt="Screenshot 2026-11-24 at 23 24 23" src="https://github.com/user-attachments/assets/6cc19c94-092d-4b43-b491-058aeb0b830a" />

**App registration vs service principal:** the application is the global definition; the service principal (the "Enterprise application") is its instance in my tenant, where assignment and sign-in policies apply.

**Reading the ID token:**

| Claim | Meaning |
|---|---|
| `iss` | The issuer: my Entra tenant |
| `aud` | The audience: this app's client ID; apps must reject tokens issued for others |
| `oid` | The user's object ID |
| `tid` | The tenant ID |
| `groups` | Security group object IDs, not names, because IDs never change |
| `alg`, `kid` (header) | The signing algorithm and the key used; apps verify the signature with Entra's published keys |

<img width="1661" height="584" alt="Screenshot 2026-11-24 at 23 25 03" src="https://github.com/user-attachments/assets/c9c20ae9-f5cc-4552-8f26-1cc45b3f8dd9" />

**Least privilege decisions:**
- `Application.ReadWrite.OwnedBy` instead of `Application.ReadWrite.All`: the service principal can't modify apps it didn't create.
- The group assignment is done in the portal: automating it would require `AppRoleAssignment.ReadWrite.All`, which can grant any app any permission, including itself.

<img width="999" height="610" alt="Screenshot 2026-11-24 at 14 49 04" src="https://github.com/user-attachments/assets/95f39bbb-5246-4a81-82e4-98824046f79f" />

**Access test:**

| User | Result | Why |
|---|---|---|
| Sam Chen (enabled, in NovaLab Synced Users) | Signed in | Assigned through the group |

<img width="805" height="611" alt="Screenshot 2026-11-24 at 18 03 15" src="https://github.com/user-attachments/assets/9b89d6a3-3df0-43d2-bea4-3bd4353d6dee" />

<img width="770" height="536" alt="Screenshot 2026-11-24 at 18 06 26" src="https://github.com/user-attachments/assets/b007449a-fa1b-4289-bda6-ab60fb580b9a" />

<img width="865" height="273" alt="Screenshot 2026-11-24 at 19 15 56" src="https://github.com/user-attachments/assets/839c8b2b-eb59-4d57-816a-1c8fcd5593a8" />

**Key terms:**
- **ID token:** a signed JWT that tells an app who the user is.
- **Public client:** an app that can't keep a secret (desktop, mobile, single-page app).
- **PKCE:** proof that the app redeeming the code is the one that requested it.
- **Consent:** a user or admin approving the permissions an app asks for.
- **Claims:** the fields inside a token.

**Commands used (in order):**

1. *(Entra: granted `Application.ReadWrite.OwnedBy` with admin consent.)* Create a branch.
   ```bash
   git checkout main
   git pull
   git checkout -b oidc-portal-app
   ```

2. *(VS Code: created `entra/apps.tf`, added the output.)* Format, commit, push, open a pull request and wait for checks and the plan.
   ```bash
   terraform fmt -recursive
   git add .
   git commit -m "Step 16: NovaLab Employee Portal app registration (OIDC)"
   git push -u origin oidc-portal-app
   gh pr create --fill
   gh pr checks --watch
   ```

3. Merge; then *(HCP Terraform: confirmed and applied the run)*.
   ```bash
   gh pr merge --merge --delete-branch
   git pull
   ```

4. *(Entra: assigned NovaLab Synced Users to the app; reset Sam Chen's password.)* Create a Python environment and install MSAL.
   ```bash
   mkdir -p apps/oidc-signin
   cd apps/oidc-signin
   python3 -m venv .venv
   source .venv/bin/activate
   pip install msal
   ```

5. Read the app's client ID from Terraform's outputs, and the tenant ID from the Azure CLI.
   ```bash
   cd ../../entra
   terraform output -raw employee_portal_client_id
   az account show --query tenantId -o tsv
   cd ../apps/oidc-signin
   ```

6. Set the IDs and run the sign-in.
   ```bash
   export NOVALAB_CLIENT_ID="<client ID>"
   export NOVALAB_TENANT_ID="<tenant ID>"
   python3 signin.py
   ```

### Step 17a: Register the NovaLab HR API (OAuth 2.0)

**Goal:** Register an API in Entra ID that accepts OAuth 2.0 access tokens, and let the Employee Portal request permission to call it on behalf of a signed-in user.

**What I did:**
1. Added the **NovaLab HR API** app registration to `entra/apps.tf`, exposing one delegated scope: `Employees.Read`.
2. Gave the API its identifier URI, `api://<client ID>`, and a service principal.
3. Updated the **Employee Portal** to request the `Employees.Read` scope.
4. Applied it through a pull request, an HCP Terraform plan and an approved apply.
5. Granted admin consent for the new scope.

<img width="1592" height="757" alt="Screenshot 2026-11-29 at 20 44 02" src="https://github.com/user-attachments/assets/23976cfb-ce8b-43da-82c2-152e02dfea0e" />

<img width="1366" height="755" alt="Screenshot 2026-11-29 at 20 43 15" src="https://github.com/user-attachments/assets/c24c414d-efbf-479b-bbc8-9e9bcdc9f896" />

<img width="1343" height="743" alt="Screenshot 2026-11-29 at 20 44 58" src="https://github.com/user-attachments/assets/70408bc7-9ebb-4a43-8be6-5674551795d1" />

**Why it matters:**
Step 16 used OIDC to answer **"who is this user?"** with an ID token. This step prepares OAuth 2.0, which answers **"what may this app do?"** with an access token. An API should never trust a caller just because it signed in; it should check that the token was issued **for this API**, with the **right permission**.

**The three roles in OAuth 2.0:**

| Role | In this project | Job |
|---|---|---|
| **Client** | NovaLab Employee Portal | Requests an access token and calls the API |
| **Authorization server** | Microsoft Entra ID | Signs the user in, checks consent, issues the token |
| **Resource server** | NovaLab HR API | Accepts the token and decides what to return |

**Where a scope lives:**

| Step | Where | What |
|---|---|---|
| The API **defines** the scope | HR API > Expose an API | `api://<client ID>/Employees.Read` |
| The client **requests** it | Employee Portal > API permissions | `required_resource_access` |
| An admin **approves** it | Admin consent | Users in this tenant can't consent themselves |

**The code:**

| Piece | Meaning |
|---|---|
| `random_uuid` | Every scope needs a permanent unique ID; Terraform generates it once and keeps it in state |
| `oauth2_permission_scope` | A **delegated permission** the API offers: the app acts on behalf of a signed-in user |
| `type = "User"` | The scope could be consented to by users (this tenant still requires an admin) |
| `requested_access_token_version = 2` | Entra issues v2 access tokens for this API, so the token's `aud` is the API's client ID |
| `group_membership_claims` on the API | Puts the user's group IDs in access tokens for this API, so the API can authorize by group |
| `azuread_application_identifier_uri` | Sets the API's name, `api://<client ID>`, after the app exists (an app can't reference its own client ID while being created) |
| `lifecycle { ignore_changes = [identifier_uris] }` | Stops the application resource from fighting the identifier URI resource over the same setting |
| Second `required_resource_access` on the portal | The portal now requests two permissions: Graph `User.Read` and HR API `Employees.Read` |

<img width="876" height="764" alt="Screenshot 2026-11-29 at 21 29 41" src="https://github.com/user-attachments/assets/a31cf5f5-8d4f-4a78-b4b4-9a54fd7a6e49" />

**Delegated vs application permissions:**

| | Delegated (scope) | Application (app role) |
|---|---|---|
| Who it acts for | A signed-in user | The app itself, no user |
| Limited by | The user's own access **and** the scope | Only the permission granted |
| OAuth flow | Authorization Code + PKCE | Client Credentials |
| In this project | Employee Portal → HR API | The Terraform service principal → Microsoft Graph (Step 7) |

The Client Credentials flow normally needs a client secret or certificate. This project already runs it **without** one: the Terraform service principal signs in with workload identity federation, so I didn't create a secret just for a demo.

**Troubleshooting:**

| Problem | Cause | Fix |
|---|---|---|
| `check (entra)` failed: `Unsupported block type` | The second `required_resource_access` block was pasted inside the first block's `resource_access` | Made the two blocks siblings at the same level |
| Block not recognized | Typo: `required_resources_access` | `required_resource_access`; the two blocks must have the same shape |
| Red `{` on the resource in VS Code | `resource_access` was never closed, so the resource was one `}` short | Added the missing `}`; clicking after a `{` highlights its matching `}` |
| `terraform output`: `Failed to read organization ... unauthorized` | The HCP Terraform token from `terraform login` had expired | Ran `terraform login` again; alternatively read the client ID from Entra with `az ad app list` |

**Lesson:** running `terraform validate` locally catches structural mistakes in seconds, before the pipeline does.

**Key terms:**
- **Access token:** a token an app sends to an API to prove what it's allowed to do.
- **Resource server:** an API that accepts access tokens.
- **Scope:** a delegated permission an API offers, like `Employees.Read`.
- **Identifier URI:** the API's name in scopes (`api://...`).
- **`aud` (audience):** the API a token was issued for; an API must reject tokens meant for anyone else.

**Commands used (in order):**

1. Start from the latest `main` and create a branch.
   ```bash
   git checkout main
   git pull
   git checkout -b hr-api-app
   ```

2. *(VS Code: added the HR API to `entra/apps.tf`, the HR API permission to the Employee Portal, and the `hr_api_client_id` output.)* Format and validate locally.
   ```bash
   cd entra
   terraform fmt
   terraform validate
   cd ..
   ```

3. Commit, push, open a pull request and wait for the checks and the HCP Terraform plan.
   ```bash
   git add .
   git commit -m "Step 17: Register the NovaLab HR API (OAuth 2.0)"
   git push -u origin hr-api-app
   gh pr create --fill
   gh pr checks --watch
   ```

4. Merge and update my local `main`; then *(HCP Terraform: confirmed and applied the run)*.
   ```bash
   gh pr merge --merge --delete-branch
   git pull
   ```
   <img width="882" height="530" alt="Screenshot 2026-11-29 at 21 37 27" src="https://github.com/user-attachments/assets/b47ab634-5251-4208-8f9c-76bd451ed627" />

5. Read the HR API's client ID, from Terraform's outputs or directly from Entra.
   ```bash
   cd entra
   terraform output -raw hr_api_client_id; echo
   ```
<img width="702" height="42" alt="Screenshot 2026-11-29 at 21 32 57" src="https://github.com/user-attachments/assets/7f729486-9431-4a18-9129-a9bf40afdf59" />

6. Grant admin consent for the Employee Portal's permissions, then confirm both grants.
   ```bash
   export NOVALAB_CLIENT_ID="<Employee Portal client ID>"
   az ad app permission admin-consent --id $NOVALAB_CLIENT_ID
   az ad app permission list-grants --id $NOVALAB_CLIENT_ID -o table
   ```
<img width="818" height="100" alt="Screenshot 2026-11-29 at 21 31 44" src="https://github.com/user-attachments/assets/96924206-a956-4328-a4ed-23eac1c1af75" />

7. Get the object IDs of the groups allowed to read HR data.
   ```bash
   az ad group show --group SG-IT --query id -o tsv
   az ad group show --group SG-HR --query id -o tsv
   ```
8. Translate a group ID from the token into its name.
   ```bash
   az ad group show --group <group ID> --query displayName -o tsv
   ```
<img width="777" height="108" alt="Screenshot 2026-11-29 at 21 33 29" src="https://github.com/user-attachments/assets/16c0dad8-83be-4f9c-a9c1-4ea9010835dd" />


### Step 17b: Protect the HR API with OAuth 2.0 access tokens

**Goal:** Build an API that only accepts valid access tokens issued for it, with the right scope, for users in allowed groups, and prove each check by breaking it on purpose.

**What I did:**
1. Wrote the **NovaLab HR API** (`apps/hr-api/api.py`), which returns the employee list from `users.yaml`.
2. Wrote a **client** (`apps/hr-api/call_api.py`) that signs a user in through the Employee Portal, gets an access token for the API, and calls it.
3. Ran five tests: no token, a fake token, an ID token, an allowed user, and a user outside the allowed groups.

<img width="1040" height="737" alt="Screenshot 2026-12-01 at 17 06 40" src="https://github.com/user-attachments/assets/f62c88e0-3128-4343-bde9-203a41f7d79f" />

<img width="845" height="344" alt="Screenshot 2026-12-01 at 17 03 16" src="https://github.com/user-attachments/assets/48712750-b8f3-4dea-ad6e-11dff6b53322" />

**The flow:**

```
1. The client asks Entra for scope api://<HR API>/Employees.Read (Authorization Code + PKCE)
2. Entra signs the user in, checks admin consent, issues an ACCESS TOKEN for the HR API
3. The client calls GET /employees with "Authorization: Bearer <token>"
4. The API validates the token, then authorizes the user
5. 200 with data, or 401 / 403 with the reason
```

**What the API checks, in order:**

| # | Check | How | Fails with |
|---|---|---|---|
| 1 | A bearer token is present | `Authorization: Bearer ...` header | 401 |
| 2 | **Signature** is Entra's | Public keys from the tenant's JWKS endpoint (`/discovery/v2.0/keys`), matched by `kid` | 401 |
| 3 | **Issuer** (`iss`) is my tenant | `https://login.microsoftonline.com/<tenant>/v2.0` | 401 |
| 4 | **Audience** (`aud`) is this API | Must equal the HR API's client ID | 401 |
| 5 | **Not expired** (`exp`) | Token lifetime | 401 |
| 6 | **Scope** (`scp`) includes `Employees.Read` | The app was granted permission to call the API | 403 |
| 7 | **Group** (`groups`) is SG-HR or SG-IT | The user is allowed to see HR data | 403 |

Checks 1–5 answer **"is this a genuine token meant for me?"** (authentication of the token → 401). Checks 6–7 answer **"is this caller allowed?"** (authorization → 403).

**Two layers of authorization:**
- **Scope** limits the **app**: the Employee Portal may call the HR API only for `Employees.Read`.
- **Groups** limit the **user**: only HR and IT may see employee data.
A delegated token can never do more than both allow.

**Test results:**

| # | Request | Result | Why |
|---|---|---|---|
| 1 | No token | **401** | Missing bearer token |
| 2 | `Bearer not-a-real-token` | **401** | Not a valid JWT |
| 3 | Sam's **ID token** | **401** | `aud` is the Employee Portal, not the HR API |
| 4 | Sam's access token (IT) | **200** | Valid token, scope present, user in SG-IT |
| 5 | Alex's access token (Finance) | **403** | Valid token and scope, but user not in an allowed group |

**ID token vs access token:**

| | ID token | Access token |
|---|---|---|
| Answers | Who is the user? | What may this app do at this API? |
| Audience (`aud`) | The client app | The API |
| Read by | The client app | The API |
| Protocol | OIDC | OAuth 2.0 |

Test 3 shows why an API must check `aud`: the ID token had a genuine Entra signature, but it was never meant for this API.

**Why not trust the token without checking?** Anyone can create a JWT-shaped string (Test 2). Only the signature check proves Entra issued it, and only `iss` and `aud` prove it came from my tenant **for this API**.

**Key terms:**
- **Bearer token:** whoever holds the token can use it, so it must be short-lived and sent only over HTTPS in production.
- **JWKS:** the public keys Entra publishes so APIs can verify token signatures.
- **`scp`:** the delegated scopes in an access token.
- **401 Unauthorized:** the token is missing or invalid for this API.
- **403 Forbidden:** the token is valid, but the caller isn't allowed.

**Commands used (in order):**

1. Create a branch, a folder, and a Python environment with the packages.
   ```bash
   git checkout main
   git pull
   git checkout -b hr-api-code
   mkdir -p apps/hr-api
   cd apps/hr-api
   python3 -m venv .venv
   source .venv/bin/activate
   pip install flask "pyjwt[crypto]" pyyaml requests msal
   ```
<img width="785" height="407" alt="Screenshot 2026-12-01 at 17 01 44" src="https://github.com/user-attachments/assets/14cab79f-dfcf-4512-9532-03933afbc75a" />

2. *(VS Code: wrote `api.py`, `call_api.py` and `requirements.txt`.)* Terminal 1: set the API's settings and start it on port 5001.
   ```bash
   export NOVALAB_TENANT_ID="<tenant ID>"
   export HR_API_CLIENT_ID="<HR API client ID>"
   export HR_ALLOWED_GROUP_IDS="<SG-IT ID>,<SG-HR ID>"
   python3 api.py
   ```
<img width="847" height="147" alt="Screenshot 2026-12-01 at 17 02 17" src="https://github.com/user-attachments/assets/97e41dac-dc9c-4bfe-8b0c-6eaa2db24032" />

3. Terminal 2: activate the environment and set the client's settings.
   ```bash
   cd ~/Desktop/identity-platform-iac/apps/hr-api
   source .venv/bin/activate
   export NOVALAB_CLIENT_ID="<Employee Portal client ID>"
   export NOVALAB_TENANT_ID="<tenant ID>"
   export HR_API_CLIENT_ID="<HR API client ID>"
   ```
<img width="820" height="50" alt="Screenshot 2026-12-01 at 17 05 20" src="https://github.com/user-attachments/assets/e0b5ac27-640f-4fb9-b553-f569aa8c0def" />

| `Need admin approval` again, after Step 16's consent | Admin consent covers only the permissions that existed when it was granted; `Employees.Read` was added later | Granted admin consent again; `list-grants` then showed both `User.Read` and `Employees.Read` |

```bash
az ad app permission admin-consent --id fe127f5b-481b-44c6-a565-b6a037078987
az ad app permission list-grants --id fe127f5b-481b-44c6-a565-b6a037078987 -o table
```
<img width="1168" height="110" alt="Screenshot 2026-12-01 at 16 49 20" src="https://github.com/user-attachments/assets/dfae4fdb-900a-4313-9b35-8d9156538645" />

4. Test 1: call the API without a token.
   ```bash
   curl -i http://localhost:5001/employees
   ```
<img width="785" height="254" alt="Screenshot 2026-12-01 at 16 51 23" src="https://github.com/user-attachments/assets/dd733604-53f6-4be1-b3f1-33c340437a45" />

5. Test 2: call it with a fake token.
   ```bash
   curl -i -H "Authorization: Bearer not-a-real-token" http://localhost:5001/employees
   ```
<img width="842" height="141" alt="Screenshot 2026-12-01 at 16 51 59" src="https://github.com/user-attachments/assets/9f799970-1f02-4d06-a61f-9f1b98c0e8a5" />

6. Test 3: send the ID token instead of the access token.
   ```bash
   python3 call_api.py idtoken
   ```

<img width="839" height="374" alt="Screenshot 2026-12-01 at 16 56 35" src="https://github.com/user-attachments/assets/4fec05d0-1e31-4151-b319-7322eb0e1e74" />

7. Tests 4 and 5: send the access token, signed in as Sam Chen (IT), then as Alex Rivera (Finance).
   ```bash
   python3 call_api.py
   ```
<img width="732" height="528" alt="Screenshot 2026-12-01 at 16 23 35" src="https://github.com/user-attachments/assets/4b6b1643-f7ca-489e-9269-d5b53a67fcc0" />

<img width="853" height="558" alt="Screenshot 2026-12-01 at 16 57 10" src="https://github.com/user-attachments/assets/8615967f-7aa6-4d6b-b547-1a4a62fad319" />

<img width="853" height="157" alt="Screenshot 2026-12-01 at 16 58 36" src="https://github.com/user-attachments/assets/f9cd54ad-1bd6-44ef-a8da-e709c04067cf" />

8. *(Terminal 1: stopped the API with Ctrl+C.)* Leave the environment, then save through a pull request.
   ```bash
   deactivate
   cd ../..
   git add .
   git commit -m "Step 17: HR API protected with OAuth 2.0 access tokens"
   git push -u origin hr-api-code
   gh pr create --fill
   gh pr checks --watch
   gh pr merge --merge --delete-branch
   git pull
   ```
