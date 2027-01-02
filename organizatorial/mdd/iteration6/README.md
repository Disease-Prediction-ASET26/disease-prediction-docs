# Iteration 6: identity and data-access aspects

Use Hanko sessions and enforce consent, ownership, and access audit rules.

## Requirements

This slice relates to FR-G1, NFR-1. The identifiers are defined in the
[requirements](../../../project/requirements/). This record explains the lab slice; later iterations
can extend its model.

## Architecture

The security chain validates identity and account state. Service aspects apply audit, consent, and
ownership checks. Spring proxies do not intercept a bean calling itself.

## Models

### Access guard class

[Editable model](access_guard_class.mmd)

```mermaid
classDiagram
    class AuditedAccess {
        <<annotation>>
        +AccessAction action
        +ResourceType resource
        +String resourceId = SpEL, optional
    }
    class RequiresActiveConsent {
        <<annotation>>
    }
    class OwnedResource {
        <<annotation>>
        +ResourceType resource
        +String id = SpEL over method arguments
    }
    class AccessAuditAspect {
        <<@Aspect, @Order 1>>
        +around(ProceedingJoinPoint, AuditedAccess) Object
    }
    class ConsentAspect {
        <<@Aspect, @Order 2>>
        +before(JoinPoint, RequiresActiveConsent)
    }
    class OwnershipAspect {
        <<@Aspect, @Order 3>>
        +before(JoinPoint, OwnedResource)
    }
    class ResourceIdExtractor {
        +extract(JoinPoint, String spel) UUID
    }
    class OwnershipResolver {
        <<interface, Strategy>>
        +resource() ResourceType
        +ownerOf(UUID resourceId) Optional~UUID~
        +isSharedWith(UUID resourceId, UUID doctorId) boolean
    }
    class OwnershipResolverRegistry {
        +resolverFor(ResourceType) OwnershipResolver
    }
    class PatientProfileOwnershipResolver
    class AssessmentOwnershipResolver {
        <<Iteration 7>>
    }
    class AuditTrail {
        +record(AccessAuditEvent)
    }
    note for AuditTrail "@Transactional(REQUIRES_NEW):<br>denied calls are recorded<br>even when the caller rolls back"
    class AccessAuditEvent {
        <<@Entity, append-only>>
        -UUID id
        -OffsetDateTime occurredAt
        -UUID actorUserId
        -UserRole actorRole
        -AccessAction action
        -ResourceType resourceType
        -UUID resourceId
        -AccessOutcome outcome
        -String reasonCode
        -String requestId
    }
    class DeniedAccessMonitor {
        <<stretch goal>>
        +onDenied(UUID actor)
        +isBlocked(UUID actor) boolean
    }
    class AccessOutcome {
        <<enumeration>>
        ALLOWED
        DENIED
        FAILED
    }
    class CurrentUserService {
        <<Iteration 6>>
    }

    AccessAuditAspect ..> AuditedAccess : intercepts
    ConsentAspect ..> RequiresActiveConsent : intercepts
    OwnershipAspect ..> OwnedResource : intercepts
    AccessAuditAspect --> AuditTrail
    AccessAuditAspect --> DeniedAccessMonitor
    AuditTrail ..> AccessAuditEvent : persists
    AccessAuditEvent --> AccessOutcome
    OwnershipAspect --> ResourceIdExtractor
    OwnershipAspect --> OwnershipResolverRegistry
    OwnershipResolverRegistry o-- OwnershipResolver
    PatientProfileOwnershipResolver ..|> OwnershipResolver
    AssessmentOwnershipResolver ..|> OwnershipResolver
    ConsentAspect --> CurrentUserService
    OwnershipAspect --> CurrentUserService
    AccessAuditAspect --> CurrentUserService
```

### Access guard sequence

[Editable model](access_guard_sequence.mmd)

```mermaid
sequenceDiagram
    autonumber
    actor P as Patient
    participant SEC as Spring Security filters
    participant C as AssessmentController
    participant AUD as AccessAuditAspect (order 1)
    participant CON as ConsentAspect (order 2)
    participant PS as ProfileService
    participant S as AssessmentApiService.runAssessment
    participant AT as AuditTrail (own transaction)
    participant DB as access_audit_events

    P->>SEC: POST /api/assessments + Hanko token
    alt no token, or not a patient
        SEC-->>P: 401 / 403 (never reaches the aspects, not audited)
    end
    SEC->>C: authenticated patient
    C->>AUD: runAssessment(request)
    AUD->>CON: proceed()
    CON->>PS: requireConsentingPatient()
    alt no consent / no verified email
        PS-->>CON: ApiProblemException 403 consent-required
        CON-->>AUD: exception
        AUD->>AT: record(CREATE, ASSESSMENT, DENIED, "consent-required")
        AT->>DB: INSERT
        AUD-->>P: 403 consent-required
    else consent active
        PS-->>CON: ok
        CON->>S: method body runs
        alt invalid input or prediction service down
            S-->>AUD: exception
            AUD->>AT: record(..., FAILED, "InvalidAssessmentRequestException")
            AT->>DB: INSERT
            AUD-->>P: 400 / 503
        else success
            S-->>AUD: AssessmentResponse
            AUD->>AT: record(CREATE, ASSESSMENT, ALLOWED, null)
            AT->>DB: INSERT
            AUD-->>P: 200 prediction
        end
    end
    Note over AT,DB: If the INSERT fails, the error is only logged.<br/>The patient still gets the normal response.
```

### Baseline vs refined

[Editable model](baseline_vs_refined.mmd)

```mermaid
flowchart TB
    subgraph BEFORE["Baseline (after Iteration 5)"]
        direction TB
        B1["POST /api/assessments<br/>is public"]:::problem
        B2["users.identity_id exists,<br/>but nothing fills it"]
        B3["Plan: Keycloak in Compose and K3s,<br/>roles in Keycloak,<br/>React OIDC login (PKCE)"]
        B4["No endpoint creates or reads users"]:::missing
        B5["Consent stored, never checked"]:::problem
    end

    subgraph AFTER["Refined (Iteration 6)"]
        direction TB
        A1["Every /api/** request needs<br/>a Hanko session JWT (Bearer)"]
        A2["Backend checks RS256 signature (JWKS),<br/>exp, iss, aud, then the Hanko session<br/>(cached, fails closed)"]
        A3["identity_id = Hanko user id (sub).<br/>First login: GET /api/me 404,<br/>POST /api/me creates Patient + consent"]
        A4["Roles stay in the app database.<br/>New users are PATIENT,<br/>doctors promoted inside the app"]
        A5["Assessments need ROLE_PATIENT<br/>and an active consent"]
        A6["React: hanko-auth, AuthProvider,<br/>RequireAuth, onboarding, Bearer client"]
    end

    HK["Hanko v3.1.0 (deployed by DevOps)<br/>credentials, passkeys, passcodes, Google,<br/>15 min to 1 h sessions"]:::external

    BEFORE ==>|"replace Keycloak with the Hanko<br/>instance DevOps already runs,<br/>protect the API on the server,<br/>add first-login onboarding,<br/>enforce consent"| AFTER
    AFTER -.->|"sub, email claim,<br/>/sessions/validate"| HK

    classDef missing stroke-dasharray: 5 5,color:#999,stroke:#999;
    classDef problem fill:#ffe0e0,stroke:#c0392b,color:#7b1e14;
    classDef external fill:#e8e8e8,stroke:#666,color:#222;
```

### Identity class

[Editable model](identity_class.mmd)

```mermaid
classDiagram
    namespace Backend {
        class SecurityConfig {
            <<@Configuration>>
            +securityFilterChain(HttpSecurity) SecurityFilterChain
        }
        class HankoProperties {
            <<@ConfigurationProperties app.auth.hanko>>
            -URI apiUrl
            -Duration sessionCheckTtl
        }
        class HankoSessionClient {
            <<interface>>
            +validate(String sessionToken) SessionStatus
        }
        class HttpHankoSessionClient {
            <<RestClient>>
        }
        class HankoSessionCheckFilter {
            <<OncePerRequestFilter>>
            -Cache sessionIdToStatus
        }
        class RoleAuthoritiesConverter {
            <<Converter Jwt to Authentication>>
            +convert(Jwt) AbstractAuthenticationToken
        }
        class AuthenticatedIdentity {
            <<record>>
            +String subject
            +String sessionId
            +String email
            +boolean emailVerified
        }
        class CurrentUserService {
            +identity() AuthenticatedIdentity
            +currentUser() Optional~User~
            +requirePatient() Patient
        }
        class ProfileController {
            <<implements generated ProfileApi>>
            +getProfile() Profile
            +createProfile(CreateProfileRequest) Profile
            +recordConsent(ConsentRequest) Profile
        }
        class ProfileService {
            +getProfile(AuthenticatedIdentity) Profile
            +createPatient(AuthenticatedIdentity, CreateProfileRequest) Profile
            +recordConsent(Patient, boolean) Profile
            +requireActiveConsent(Patient)
        }
        class UserRepository {
            <<Iteration 5>>
            +findByIdentityId(String) Optional~User~
        }
    }
    namespace Frontend {
        class AuthProvider {
            <<React context>>
            +status loading | anonymous | authenticated
            +getToken() string
            +logout()
        }
        class ProfileProvider {
            <<React context>>
            +status loading | needs-onboarding | ready
            +profile Profile
        }
        class RequireAuth {
            <<route guard>>
        }
        class RequireProfile {
            <<route guard>>
        }
        class LoginRoute {
            <<hanko-auth>>
        }
        class OnboardingRoute
        class AccountRoute {
            <<hanko-profile, consent, logout>>
        }
        class AuthorizedFetch {
            +fetch(path, init) Response
        }
        class HttpProfileApiClient
        class HttpAssessmentApiClient {
            <<Iteration 3>>
        }
    }

    SecurityConfig --> RoleAuthoritiesConverter : jwtAuthenticationConverter
    SecurityConfig --> HankoSessionCheckFilter : after bearer filter
    HankoSessionCheckFilter --> HankoSessionClient
    HttpHankoSessionClient ..|> HankoSessionClient
    HttpHankoSessionClient --> HankoProperties
    RoleAuthoritiesConverter --> UserRepository : role by sub
    CurrentUserService --> UserRepository
    CurrentUserService ..> AuthenticatedIdentity : creates from Jwt
    ProfileController --> ProfileService
    ProfileController --> CurrentUserService
    ProfileService --> UserRepository

    RequireAuth --> AuthProvider
    RequireProfile --> ProfileProvider
    ProfileProvider --> HttpProfileApiClient
    HttpProfileApiClient --> AuthorizedFetch
    HttpAssessmentApiClient --> AuthorizedFetch
    AuthorizedFetch --> AuthProvider : Bearer token, 401 means logout
```

### Login sequence

[Editable model](login_sequence.mmd)

```mermaid
sequenceDiagram
    autonumber
    actor Patient
    participant App as Patient Web App (React)
    participant Hanko as Hanko (identity)
    participant API as API Backend (Spring Boot)
    participant DB as App database (PostgreSQL)

    Patient->>App: Open a protected page
    App->>App: RequireAuth: no session
    App-->>Patient: Redirect to /login (hanko-auth)
    Patient->>Hanko: Register or log in (email passcode, passkey or Google)
    Hanko-->>App: Session JWT (X-Auth-Token), stored by the Hanko SDK
    App->>App: onSessionCreated: status = authenticated

    App->>API: GET /api/me, Authorization: Bearer JWT
    API->>API: Check signature (RS256, JWKS), exp, iss, aud
    API->>Hanko: POST /sessions/validate (cached per session_id)
    Hanko-->>API: is_valid = true
    API->>DB: Find user by identity_id = sub
    DB-->>API: not found
    API-->>App: 404 profile-not-found
    App-->>Patient: Redirect to /onboarding

    Patient->>App: Full name, date of birth, consent
    App->>API: POST /api/me, Bearer JWT
    API->>DB: Insert users + patients + first consents row
    API-->>App: 201 Profile (role PATIENT)

    Patient->>App: Submit an assessment
    App->>API: POST /api/assessments, Bearer JWT
    API->>DB: Load role by sub (ROLE_PATIENT), check active consent
    API-->>App: 200 prediction result

    alt Session expired or logged out
        App->>API: Request with expired or revoked JWT
        API-->>App: 401 (WWW-Authenticate: Bearer)
        App-->>Patient: Redirect to /login
    else Hanko unreachable
        API-->>App: 503 identity-unavailable (deny, do not trust the token)
    end
```

## Model-to-code mapping

| Area                     | Current source                                                                                                                                                   |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Main implementation      | [Identity and data-access aspects](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/main/java/com/diseaseprediction/security) |
| Verification             | [Tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/test/java/com/diseaseprediction/security)                            |
| Setup and exact commands | [Repository guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/docs)                                                        |

## Validation

Check invalid sessions, email verification, account status, consent, ownership, and audit outcomes.
Use the linked source and current CI results for the latest test status. Model diagrams are not
evidence that a deployment was verified.

## Review

Keep this model consistent with its slice and update the [MDD index](../) when the scope changes.
Shared behavior is explained in the [application flows](../../../project/flows/).

The aspects are `@AuditedAccess`, `@RequiresActiveConsent`, and `@OwnedResource`. Audit wraps
consent and ownership so refusals are recorded. Security-chain rejections happen before these
service aspects. See the [recorded AI use](../../ai-use.md) for the disclosure.
