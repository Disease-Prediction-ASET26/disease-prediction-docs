# MDD Iteration 12c — Admin console: invitations, account status and doctor verification (backend + React)

Design and model-to-code record for Iteration 12c of the Model Driven Development cycle (Lab05,
Problem 1). The slice gives the administrator a working console. Admins invite doctors and other
admins by email, verify doctors, deactivate and reactivate accounts, and read the user list, the
access audit and an overview. The first admin comes from configuration.

- **Anchored to:** the Administrator actor in `requirments.md` ("maintaining system security …
  ensuring GDPR compliance"), the agreed behaviour "doctors are verified by an Administrator before
  they can receive reports", NFR-1 (only the owner reads health data), and the roadmap's Iteration
  12 Admin Console ("doctor invites").
- **Builds on:** Iteration 5 (users, `doctors.is_verified`), Iteration 6 (Hanko identity, roles in
  the app database, the access guard and audit trail), Iteration 12a (admin workspace with empty
  states) and Iteration 12b (routing to verified doctors).
- **Lives in:** `disease-prediction-be` (contracts, migrations `V7` and later, services), `disease-prediction-fe`
  (admin pages, invitation flow), `disease-prediction-gitops` (SMTP secret and configuration).
- **Status:** Steps 1–3 designed. Steps 4–6 are filled in after implementation.
- **Out of scope:** GDPR deletion and export requests (needs Right to be Forgotten), the AI model
  page, the React doctor portal, Kafka events.

> Render the `.mmd` files with the VS Code *Markdown Preview Mermaid* extension, IntelliJ's Mermaid
> plugin, or by pasting into <https://mermaid.live>. GitHub renders the fenced `mermaid` blocks
> below automatically.

---

## Step 1 — Requirements envisioning

| # | Requirement |
| --- | --- |
| R1 | The first admin of an environment comes from configuration, without a seed in git. |
| R2 | An admin invites a **doctor** (email, full name, specialty) or another **admin** (email, full name). The invitee gets an email with a single-use link. |
| R3 | An admin lists invitations and can resend or revoke a pending one. Invitations expire after 7 days. |
| R4 | The invitee accepts after signing in with Hanko. The verified email must match the invited one. A doctor enters their licence number when accepting. |
| R5 | An accepted doctor is **unverified** until an admin verifies the licence. Only active, verified doctors receive reports (Iteration 12b). |
| R6 | An admin deactivates any account (patient, doctor, admin) with a reason, and reactivates it. Data is kept. |
| R7 | An admin cannot deactivate their own account, and the system never loses its last active admin. |
| R8 | A deactivated user is refused everywhere except `GET /api/me`, which tells the app the account is deactivated. |
| R9 | An admin reads the user list (search, filter by role and status), the access audit (filter by actor, action, outcome and date) and an overview of counts. |
| R10 | Admins never read health data: symptoms, predictions, reports or clinical notes. |
| R11 | Every admin action and every invitation acceptance is recorded in the access audit. |

## Step 2 — Architecture / platform envisioning

### Decisions and the alternatives considered

| Decision | Chosen | Rejected, and why |
| --- | --- | --- |
| Where roles and invitations live | The app database (as in Iteration 6, decision 4) | Identity-provider roles and invites, the usual enterprise setup with Keycloak or Entra ID. Hanko only authenticates and has no roles or invitations. Moving roles would undo Iteration 6. |
| How an invitee proves who they are | A single-use token in the link **and** a Hanko-verified email that matches | Email match only: an invite sent to the wrong address could be used by its owner without the link. Token only: a forwarded link could be used by anyone. |
| How the first admin is created | Configuration: `ADMIN_BOOTSTRAP_EMAIL`. While no active admin exists, startup issues an ADMIN invitation to that address. | A seed migration puts a real email in git and is the same in every environment. "First login with that email becomes admin" would need a second, token-less path through onboarding. |
| Blocking an account | Deactivation, a status with a history | Deletion. It loses data and belongs to Right to be Forgotten. |
| Hanko Admin API | Not used | Only needed if public signup were turned off. It adds a second service call that can fail and brings no security gain, because the verified email is already the proof. |

### Service view

| Need | Backend | Frontend |
| --- | --- | --- |
| Invitations | `POST/GET /api/admin/invitations`, `…/{id}/resend`, `…/{id}/revoke` | Doctors page: invite form, invitation list |
| Acceptance | `POST /api/me/invitation` | `/invite/:token`, then Hanko, then accept |
| Account status | `POST /api/admin/users/{id}/deactivate`, `…/reactivate` | Users page |
| Doctor verification | `POST /api/admin/doctors/{id}/verify` | Doctors page |
| Read views | `GET /api/admin/users`, `/audit-events`, `/overview` | Users, Access audit, Overview |
| Own status | `GET /api/me` adds `status` and `doctorVerified` | "Account deactivated" and "Waiting for verification" screens |
| Email | `EmailSender` over SMTP: Mailpit locally, OCI Email Delivery in the cluster | — |

All `/api/admin/**` endpoints require the `ADMIN` role in `SecurityConfig`. The contract is a new
`admin-api.yaml`, generated like the others (contract-first).

### Problem codes

| Code | Status | When |
| --- | --- | --- |
| `account-exists` | 409 | Inviting an email that already has an account, or accepting with an account that already has a profile |
| `invitation-exists` | 409 | Inviting an email that already has a pending, unexpired invitation |
| `invitation-invalid` | 400 | Unknown, used, revoked or expired token. One code for all four, so the API does not reveal which tokens exist. |
| `invitation-email-mismatch` | 403 | The signed-in verified email is not the invited one |
| `license-number-taken` | 409 | Another doctor already has that licence number |
| `invalid-invitation` | 400 | Invalid invite: bad email or name, a doctor without a specialty, an administrator with one |
| `invitation-not-found` | 404 | Resend or revoke of an unknown invitation |
| `invitation-not-pending` | 409 | Resend or revoke of an accepted or revoked invitation |
| `self-deactivation` | 409 | An admin deactivates their own account |
| `last-admin` | 409 | Deactivating the last active admin |
| `account-deactivated` | 403 | Any request from a deactivated account except `GET /api/me` |

### Rules that keep the console safe

- **Specialty is a fixed list.** Routing in 12b compares the doctor's specialty with the AI's text
  exactly, so the contract defines an enum with the AI's values (`prediction_service/specialty.py`):
  Allergy & Immunology, Cardiology, Dermatology, Endocrinology, Gastroenterology, General Medicine,
  Hepatology, Infectious Disease, Neurology, Orthopedics, Pulmonology, Rheumatology, Urology, Vascular
  Surgery. A change in the AI list needs the same change here.
- **The token is never stored or logged.** 32 random bytes, base64url, sent only in the email. The
  table keeps its SHA-256 hash. Resend issues a new token, so the old link stops working.
- **Email goes out after commit.** `InvitationService` publishes `InvitationIssued`, and
  `InvitationEmailListener` sends it with `@TransactionalEventListener(AFTER_COMMIT)`. An invitation
  that failed to save never sends an email. A failed send leaves the invitation pending, and the admin
  can resend.
- **Deactivation is checked in one place.** `RoleAuthoritiesConverter` gives a deactivated user no role
  authority, and `AccountStatusFilter` answers `account-deactivated` for every request except
  `GET /api/me`. No endpoint repeats the check. The Hanko session stays valid; the backend refuses it.
- **The last-admin rule holds under concurrency.** Deactivating an admin locks the active admins'
  `users` rows in id order (`SELECT … ORDER BY id FOR UPDATE`) before counting, so two admins cannot
  deactivate each other at the same time. Changing a patient's or doctor's status locks that row.
- **Bootstrap runs once per environment.** On startup, if `ADMIN_BOOTSTRAP_EMAIL` is set and no active
  admin exists, the backend invites that address as the first admin. A PostgreSQL advisory lock
  serialises replicas, and a bootstrap invitation younger than 10 minutes is kept, so replicas
  starting together send one link. A later restart replaces an older bootstrap invitation, so a lost
  or expired link can be recovered by restarting. Once an admin exists, the setting does nothing.
  An address that already has an account is skipped with a warning.
- **No health data in admin views.** The user list shows name, email, role, status, creation date and,
  for doctors, specialty, licence number and verification. The audit rows hold ids and codes only, as
  in Iteration 6 Part B. The overview shows counts only.
- **Routing skips deactivated doctors.** 12b's `findBySpecialtyAndVerifiedTrue` also requires status
  `ACTIVE`.
- **The deactivation reason is encrypted** like other personal data (V2 converter), because an admin
  may write about a person in it. It is stored in `account_status_events`, never in the audit trail.

## Step 3 — Model the slice

### Data model (`admin_er.mmd`)

Each backend step adds its own migration. `V7` adds `users.status` (default `ACTIVE`) and the
append-only `account_status_events` history (the same pattern as `consents`); a deactivation row
must have a reason. The invitations step adds `user_invitations`, with a partial unique index that
allows one `PENDING` invitation per lower-cased email. The admin operations step adds its resource
types to the audit `CHECK` constraint (`V6` already fixed it for `REPORT`, see Step 6).

```mermaid
erDiagram
    users ||--o| patients : "is a"
    users ||--o| doctors : "is a"
    users ||--o| administrators : "is a"
    users ||--o{ account_status_events : "status history"
    administrators |o--o{ account_status_events : "changed by"
    administrators |o--o{ user_invitations : "invited by"
    users |o--o| user_invitations : "accepted as"

    users {
        UUID id PK
        VARCHAR identity_id UK "Hanko user id"
        VARCHAR email
        VARCHAR full_name "encrypted"
        VARCHAR role "PATIENT, DOCTOR, ADMIN"
        VARCHAR status "NEW: ACTIVE, DEACTIVATED"
        TIMESTAMPTZ created_at
    }
    doctors {
        UUID user_id PK, FK
        VARCHAR specialty "one of the AI specialties"
        VARCHAR license_number UK
        BOOLEAN is_verified "set by an admin"
    }
    administrators {
        UUID user_id PK, FK
    }
    account_status_events {
        UUID id PK
        UUID user_id FK
        VARCHAR status "ACTIVE, DEACTIVATED"
        VARCHAR reason "encrypted, required to deactivate"
        UUID changed_by FK "admin"
        TIMESTAMPTZ changed_at
    }
    user_invitations {
        UUID id PK
        VARCHAR email "matched case-insensitively"
        VARCHAR full_name "encrypted"
        VARCHAR role "DOCTOR, ADMIN"
        VARCHAR specialty "doctors only"
        VARCHAR token_hash UK "SHA-256, the token is never stored"
        VARCHAR status "PENDING, ACCEPTED, REVOKED"
        UUID invited_by FK "null for the bootstrap invitation"
        TIMESTAMPTZ created_at
        TIMESTAMPTZ expires_at
        TIMESTAMPTZ accepted_at
        UUID accepted_user_id FK
    }
```

### Structural model (`admin_class.mmd`)

The domain keeps the rules: `User.deactivate` and `reactivate` append an `AccountStatusEvent`;
`UserInvitation` owns its token and state; `Administrator.verifyDoctor` is the existing domain method
that calls the package-private `Doctor.markVerified`. Services coordinate and the security layer
enforces the status.

```mermaid
classDiagram
    namespace Web {
        class AdminController {
            +invite(InvitationRequest) Invitation
            +listInvitations(status) Invitation[]
            +resend(id) Invitation
            +revoke(id) Invitation
            +listUsers(role, status, q, page) UserPage
            +deactivate(id, reason) AdminUser
            +reactivate(id) AdminUser
            +verifyDoctor(id) AdminUser
            +listAuditEvents(filter, page) AuditPage
            +overview() AdminOverview
        }
        class ProfileController {
            +acceptInvitation(token, licenseNumber) Profile
        }
    }
    namespace Services {
        class InvitationService {
            +invite(email, fullName, role, specialty) UserInvitation
            +resend(id) UserInvitation
            +revoke(id) UserInvitation
            +accept(token, licenseNumber) User
        }
        class AccountStatusService {
            +deactivate(userId, reason) User
            +reactivate(userId) User
            -requireAnotherActiveAdmin(User) void
        }
        class DoctorVerificationService {
            +verify(doctorId) Doctor
        }
        class AdminQueryService {
            +users(filter, page) UserPage
            +auditEvents(filter, page) AuditPage
            +overview() AdminOverview
        }
        class BootstrapAdminInitializer {
            +onApplicationReady() void
        }
    }
    namespace Security {
        class RoleAuthoritiesConverter {
            +convert(Jwt) JwtAuthenticationToken
        }
        class AccountStatusFilter {
            +doFilter(request) void
        }
    }
    namespace Mail {
        class EmailSender {
            <<interface>>
            +send(EmailMessage) void
        }
        class SmtpEmailSender
        class InvitationEmailListener {
            +onInvitationIssued(InvitationIssued) void
        }
    }
    namespace Domain {
        class User {
            <<abstract>>
            +status AccountStatus
            +deactivate(reason, by) AccountStatusEvent
            +reactivate(by) AccountStatusEvent
            +isActive() boolean
        }
        class Administrator {
            +verifyDoctor(Doctor) void
        }
        class Doctor {
            +specialty String
            +verified boolean
        }
        class UserInvitation {
            +status InvitationStatus
            +issueToken(now, validity) String
            +accept(email, now) void
            +revoke() void
            +isExpired(now) boolean
        }
        class AccountStatusEvent
    }

    AdminController --> InvitationService
    AdminController --> AccountStatusService
    AdminController --> DoctorVerificationService
    AdminController --> AdminQueryService
    ProfileController --> InvitationService : accept
    InvitationService --> UserInvitation
    InvitationService ..> InvitationEmailListener : InvitationIssued (after commit)
    BootstrapAdminInitializer --> InvitationService : first ADMIN invitation
    InvitationEmailListener --> EmailSender
    SmtpEmailSender ..|> EmailSender
    AccountStatusService --> User
    User "1" *-- "0..*" AccountStatusEvent : history
    User <|-- Administrator
    User <|-- Doctor
    DoctorVerificationService --> Administrator : verifyDoctor
    Administrator ..> Doctor : markVerified
    RoleAuthoritiesConverter ..> User : role only when ACTIVE
    AccountStatusFilter ..> User : 403 account-deactivated
```

### Behavioural model: invitation to verified doctor (`invitation_sequence.mmd`)

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    participant FE as Web App (React)
    participant BE as Backend (Spring Boot)
    participant DB as Database
    participant Mail as Email (Mailpit / OCI Email Delivery)
    participant Hanko
    actor Doctor

    Admin->>FE: Invite doctor (email, name, specialty)
    FE->>BE: POST /api/admin/invitations
    BE->>DB: Any user or pending invitation for this email?
    alt email already used
        BE-->>FE: 409 account-exists or invitation-exists
    else free
        BE->>BE: Random token, keep only its SHA-256 hash
        BE->>DB: Save invitation (PENDING, expires in 7 days)
        BE-->>FE: 201 Invitation (no token in the response)
        Note over BE,Mail: After the transaction commits
        BE->>Mail: Invitation email with /invite/{token}
        Mail-->>Doctor: Email
    end

    Doctor->>FE: Open /invite/{token}
    FE->>FE: Keep the token in sessionStorage
    FE->>Hanko: Sign up or sign in with the invited email
    Hanko-->>Doctor: Passcode email
    Doctor->>Hanko: Passcode
    Hanko-->>FE: Session JWT (email verified)
    Doctor->>FE: Licence number
    FE->>BE: POST /api/me/invitation {token, licenseNumber}
    BE->>DB: Find invitation by token hash
    alt unknown, used, revoked or expired
        BE-->>FE: 400 invitation-invalid
    else verified email differs from the invited email
        BE-->>FE: 403 invitation-email-mismatch
    else valid
        BE->>DB: Create Doctor (unverified), invitation ACCEPTED
        BE-->>FE: Profile (role DOCTOR, doctorVerified false)
        FE-->>Doctor: "Waiting for verification"
    end

    Admin->>FE: Verify doctor
    FE->>BE: POST /api/admin/doctors/{id}/verify
    BE->>DB: doctors.is_verified = true (audited)
    Note over BE,DB: From now on, Iteration 12b routes matching reports to this doctor
```

An admin invitation follows the same flow without the licence number and without verification.

### State models (`invitation_states.mmd`, `account_states.mmd`)

```mermaid
stateDiagram-v2
    direction LR
    [*] --> PENDING : admin invites, or bootstrap at startup
    PENDING --> ACCEPTED : token valid and verified email matches
    PENDING --> REVOKED : admin revokes
    PENDING --> EXPIRED : expires_at passes
    EXPIRED --> PENDING : admin resends (new token, new expiry)
    ACCEPTED --> [*]
    REVOKED --> [*]
    note right of PENDING
        Resend replaces the token hash and the expiry.
        The old link stops working.
    end note
    note right of EXPIRED
        Not stored: the API reports PENDING
        with expires_at in the past as EXPIRED.
    end note
```

```mermaid
stateDiagram-v2
    direction LR
    [*] --> ACTIVE : profile created (patient onboarding or accepted invitation)
    ACTIVE --> DEACTIVATED : admin deactivates, reason required
    DEACTIVATED --> ACTIVE : admin reactivates
    note right of ACTIVE
        Doctors also carry is_verified (false, then true by an admin).
        Report routing needs ACTIVE and verified.
    end note
    note right of DEACTIVATED
        Data is kept. Every request except GET /api/me
        gets 403 account-deactivated.
        Refused for your own account and for the last active admin.
    end note
```

### Baseline vs refined (`baseline_vs_refined.mmd`)

```mermaid
flowchart TB
    subgraph BEFORE["Baseline (after Iterations 12a and 12b)"]
        direction TB
        B1["Every new account becomes a patient.<br/>Doctors and admins can only be inserted by hand"]:::problem
        B2["doctors.is_verified exists, but nothing sets it:<br/>routing (12b) finds no doctor in practice"]:::problem
        B3["No way to block an account"]:::problem
        B4["The access audit is readable only in the database,<br/>and V3 rejects REPORT rows from the doctor inbox"]:::problem
        B5["Admin workspace (12a) shows empty states only"]:::problem
    end
    subgraph AFTER["Refined (Iteration 12c, admin console)"]
        direction TB
        A1["First admin from configuration (bootstrap invitation)"]
        A2["Admins invite doctors and other admins by email:<br/>single-use token plus verified email match"]
        A3["Admins verify doctors: verified doctors receive reports"]
        A4["Admins deactivate and reactivate accounts with a reason.<br/>Never yourself, never the last admin"]
        A5["Admins read users, the access audit and an overview,<br/>never health data"]
        A1 --> A2 --> A3
        A2 --> A4
        A2 --> A5
    end
    BEFORE ==>|"add invitations, account status and admin read APIs"| AFTER
    classDef problem fill:#ffe0e0,stroke:#c0392b,color:#7b1e14;
```

## Step 4 — Model-to-code transformation (plan, one PR each)

1. **Backend: data and status.** `V7`; `AccountStatus`, `AccountStatusEvent`, `User.deactivate` and
   `reactivate`; `RoleAuthoritiesConverter` and `AccountStatusFilter`; `GET /api/me` returns `status`
   and `doctorVerified`; routing requires `ACTIVE`; the doctor inbox skips reports of deactivated
   patients. *Done: 191 backend tests pass (17 new).*
2. **Backend: email.** `spring-boot-starter-mail`, `EmailSender`, `SmtpEmailSender`. Configuration from
   `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`, `MAIL_FROM_ADDRESS` and `APP_PUBLIC_URL`
   (for the link), with Mailpit defaults in `compose.yaml` and `.env.example`. *Done, except
   `APP_PUBLIC_URL`, which comes with the invitations; 198 backend tests pass.*
3. **Backend: invitations.** `admin-api.yaml` (invitation part), `UserInvitation`, `InvitationService`,
   `InvitationEmailListener`, `POST /api/me/invitation`, `BootstrapAdminInitializer`,
   `ADMIN_BOOTSTRAP_EMAIL` and `INVITATION_VALIDITY` (default `7d`). *Done: `V8`, `APP_PUBLIC_URL`;
   the invitee may correct their name when accepting. 216 backend tests pass. Added after local
   testing: patient onboarding is refused (`invitation-pending`) while the email has a usable
   invitation; a public `POST /api/invitations/lookup` gives the sign-in page the role and email,
   so Hanko opens in registration mode with the email filled in; every active administrator is
   emailed when a doctor waits for verification.*
4. **Backend: admin operations and views.** Deactivate (handing on the doctor's open reports, and
   the last-admin rule), reactivate, verify, users, audit events, overview. Every operation carries
   `@AuditedAccess` with the new `ResourceType` values. *Done: `V9`; 229 backend tests pass.*
5. **Frontend.** Admin Overview, Doctors, Users and Access audit pages replace the 12a empty states;
   `/invite/:token`; "Account deactivated" and "Waiting for verification" screens. *Done on
   `disease-prediction-fe` branch `feat/admin-console`: a new Invitations page in the admin
   navigation; `/invite/:token` keeps the token in `sessionStorage` and leaves the address bar at
   once, `/invite/accept` accepts it; patient onboarding sends an invitee there. 153 unit and 83
   integration tests pass.*
6. **GitOps.** The backend's own SMTP credential as an ExternalSecret (separate from Hanko's in
   `auth-system`), `ADMIN_BOOTSTRAP_EMAIL` and `APP_PUBLIC_URL` per environment, SMTP egress on port
   587 if a NetworkPolicy restricts it.

## Step 5 — Validate / test (acceptance criteria)

- With `ADMIN_BOOTSTRAP_EMAIL` set and no admin, startup sends one invitation; accepting it creates an
  admin; a restart afterwards sends nothing.
- An admin invites a doctor; the email arrives in Mailpit; the doctor signs up with that email, enters
  a licence number and sees "Waiting for verification"; the admin verifies; a matching assessment is
  routed to the doctor (12b).
- An admin invites another admin, who can then use the console.
- Accepting with a revoked, expired, reused or unknown token returns `invitation-invalid`; with another
  verified email, `invitation-email-mismatch`. After a resend, the old link fails.
- A deactivated patient, doctor or admin gets `account-deactivated` on every endpoint except
  `GET /api/me`; after reactivation they work again. A deactivated doctor receives no new reports.
- Deactivating a doctor moves their `SENT` and `OPENED` reports to another verified doctor of the
  same specialty, or back to `DRAFT` when there is none; their `REVIEWED` reports stay with them.
- A deactivated patient's reports disappear from doctors' inboxes (list and open), and reappear after
  reactivation.
- Deactivating yourself returns `self-deactivation`; deactivating the last active admin returns
  `last-admin`.
- A patient or doctor gets 403 on every `/api/admin/**` endpoint.
- Every admin action writes an audit row, and doctor inbox reads are audited (fixed by `V6`, Step 6).
- No admin response contains symptoms, predictions, reports or clinical notes.

Tests: Testcontainers for the new migrations and the end-to-end flows above, unit tests for the `UserInvitation` and
account state machines, a mocked `EmailSender` plus one test against a Mailpit container, and frontend
integration tests with MSW for each admin page and the invitation flow.

## Step 6 — Review & refine the model

Filled in after implementation. One finding from modelling, already fixed:

- **Doctor inbox reads are not audited.** Iteration 12b audits the inbox with
  `ResourceType.REPORT`, but the `CHECK` constraint from `V3` allows only `PATIENT_PROFILE`, `CONSENT`
  and `ASSESSMENT`. The insert fails, and `AccessAuditAspect` logs the error and drops the row, so the
  request still succeeds and no test notices. Fixed separately on branch
  `fix/audit-report-resource-type`: `V6` adds `REPORT` to the constraint, a test checks that inbox
  calls write their rows, and another checks that every `AccessAction`, `ResourceType` and
  `AccessOutcome` value can be stored, so a new enum value without a migration now fails a test.

- **An entity lock was not enough for the last-admin rule.** The first version locked the active
  admins through the JPA entity. With JOINED inheritance that locks the `administrators` rows, and
  when PostgreSQL rechecks a row it waited for, it does not see the new status in `users`. Two admins
  deactivating each other at once both succeeded, which the concurrency test showed. The fix locks
  the `users` rows directly.
- **The user search runs in the application.** Names are encrypted, so the database cannot search
  them. Filtering in the backend is fine for the expected number of accounts; a large user base
  would need a searchable name index (for example a keyed hash of name parts).

## Decisions on reports when an account is deactivated

1. **Deactivating a doctor hands their open reports on.** Reports in `SENT` or `OPENED` go to another
   active, verified doctor of the same specialty, using the 12b routing rule. If there is none, they
   return to `DRAFT`. `REVIEWED` reports stay linked to the doctor who reviewed them, so the patient
   keeps the notes and knows who wrote them. Reactivating the doctor gives nothing back. This happens
   in the same transaction as the deactivation.
2. **A deactivated patient's reports leave every doctor's inbox.** The inbox queries skip reports
   whose patient is not `ACTIVE`, and opening one returns 404. The data is kept, because deactivation
   is not deletion; the reports reappear if the patient is reactivated. Deleting the data is the
   patient's right to be forgotten, a later iteration.
3. **Invitations are valid for 7 days** (`INVITATION_VALIDITY`, default `7d`).
