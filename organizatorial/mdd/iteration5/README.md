# Iteration 5: users and consent

Store users and consent before processing a patient assessment.

## Requirements

This slice relates to FR-G1, NFR-1. The identifiers are defined in the
[requirements](../../../project/requirements/). This record explains the lab slice; later iterations
can extend its model.

## Architecture

Flyway manages the schema. User roles and consent are stored locally. Selected personal fields use
field-level encryption.

## Models

### Baseline vs refined

[Editable model](baseline_vs_refined.mmd)

```mermaid
%% MDD Iteration 5 - Before/after: baseline (in-memory user classes with passwords)
%% vs refined (persisted with JPA JOINED inheritance, identity in Keycloak, consent as history,
%% personal data encrypted).
%% Render: VS Code Mermaid preview, IntelliJ, or https://mermaid.live
flowchart TB
    subgraph BEFORE["Baseline (domain skeletons, no persistence)"]
        direction TB
        B1["abstract User<br/>userId, email, passwordHash,<br/>fullName, role, createdAt<br/>login(), logout()"]
        B2["Patient: dateOfBirth,<br/>consentGiven, consentDate"]
        B3["Doctor: specialty,<br/>licenseNumber, isVerified"]
        B4["Administrator (no fields)"]
        B5["role field AND subclass type<br/>store the same fact twice"]:::problem
        B6["(no database, no repositories)"]:::missing
        B1 --> B2
        B1 --> B3
        B1 --> B4
    end

    subgraph AFTER["Refined (Iteration 5)"]
        direction TB
        A1["abstract User @Entity, JOINED<br/>id, identityId, email,<br/>fullName (encrypted), role, createdAt"]
        A2["Patient: dateOfBirth (encrypted)<br/>+ consent history"]
        A3["Doctor: specialty,<br/>licenseNumber, verified"]
        A4["Administrator<br/>verifyDoctor()"]
        A5["Consent @Entity<br/>granted, recordedAt<br/>(one row per grant / revoke)"]
        A6["role = discriminator column<br/>derived from the subclass"]
        A7["Flyway V1 creates the tables,<br/>V2 makes personal data encrypted text.<br/>Hibernate validates them"]
        A8["Repositories:<br/>User, Patient, Doctor, Consent"]
        A9["FieldEncryptor (AES-256-GCM)<br/>+ JPA converters"]
        A1 --> A2
        A1 --> A3
        A1 --> A4
        A2 --> A5
        A1 -.-> A9
        A2 -.-> A9
    end

    KC["Keycloak (Iteration 6)<br/>passwords, login, roles"]:::external

    BEFORE ==>|"persist with JPA + Flyway,<br/>move authentication out,<br/>consent becomes auditable history,<br/>encrypt personal data"| AFTER
    AFTER -.->|"identityId = Keycloak user id"| KC

    classDef missing stroke-dasharray: 5 5,color:#999,stroke:#999;
    classDef problem fill:#ffe0e0,stroke:#c0392b,color:#7b1e14;
    classDef external fill:#e8e8e8,stroke:#666,color:#222;
```

### User consent er

[Editable model](user_consent_er.mmd)

```mermaid
%% MDD Iteration 5 - Data model (ER) for users and consent.
%% JOINED inheritance: one shared users table + one table per user type.
%% Created by Flyway V1; V2 turns the personal-data columns into encrypted text.
%% Hibernate only validates the schema (ddl-auto=validate).
%% Render: VS Code Mermaid preview, IntelliJ, or https://mermaid.live
erDiagram
    users ||--o| patients : "is a"
    users ||--o| doctors : "is a"
    users ||--o| administrators : "is a"
    patients ||--o{ consents : "records"

    users {
        uuid id PK
        varchar identity_id UK "Keycloak user id (token sub)"
        varchar email "NOT NULL"
        varchar full_name "NOT NULL, encrypted AES-256-GCM (V2)"
        varchar role "PATIENT | DOCTOR | ADMIN, discriminator"
        timestamptz created_at "NOT NULL"
    }
    patients {
        uuid user_id PK, FK "-> users.id ON DELETE CASCADE"
        varchar date_of_birth "encrypted AES-256-GCM (V2)"
    }
    doctors {
        uuid user_id PK, FK "-> users.id ON DELETE CASCADE"
        varchar specialty "NOT NULL"
        varchar license_number UK "NOT NULL"
        boolean is_verified "NOT NULL DEFAULT false"
    }
    administrators {
        uuid user_id PK, FK "-> users.id ON DELETE CASCADE"
    }
    consents {
        uuid id PK
        uuid patient_id FK "-> patients.user_id ON DELETE CASCADE"
        boolean granted "NOT NULL, true = grant, false = revoke"
        timestamptz recorded_at "NOT NULL"
    }
```

### User persistence class

[Editable model](user_persistence_class.mmd)

```mermaid
%% MDD Iteration 5 - Structural model: JPA entities (JOINED inheritance), repositories and
%% field-level encryption of personal data.
%% Render: VS Code Mermaid preview, IntelliJ, or https://mermaid.live
classDiagram
    class User {
        <<abstract, @Entity, @Inheritance JOINED>>
        -UUID id
        -String identityId
        -String email
        -String fullName
        -UserRole role
        -OffsetDateTime createdAt
    }
    note for User "role is the discriminator column:<br>set by the subclass, read-only in code"
    class Patient {
        <<@Entity, @DiscriminatorValue PATIENT>>
        -LocalDate dateOfBirth
        -List~Consent~ consents
        +giveConsent() Consent
        +revokeConsent() Consent
        +hasActiveConsent() boolean
    }
    class Doctor {
        <<@Entity, @DiscriminatorValue DOCTOR>>
        -String specialty
        -String licenseNumber
        -boolean verified
        ~markVerified()
    }
    class Administrator {
        <<@Entity, @DiscriminatorValue ADMIN>>
        +verifyDoctor(Doctor)
    }
    class Consent {
        <<@Entity>>
        -UUID id
        -boolean granted
        -OffsetDateTime recordedAt
    }
    note for Consent "Append-only history:<br>the latest row is the current state"
    class UserRole {
        <<enumeration>>
        PATIENT
        DOCTOR
        ADMIN
    }
    class UserRepository {
        <<interface, extends JpaRepository>>
        +findByIdentityId(String) Optional~User~
    }
    class PatientRepository {
        <<interface, extends JpaRepository>>
    }
    class DoctorRepository {
        <<interface, extends JpaRepository>>
        +findByLicenseNumber(String) Optional~Doctor~
    }
    class ConsentRepository {
        <<interface, extends JpaRepository>>
        +findFirstByPatientOrderByRecordedAtDesc(Patient) Optional~Consent~
    }
    class FieldEncryptor {
        <<security, @Component>>
        -SecretKey key
        +encrypt(String) String
        +decrypt(String) String
    }
    note for FieldEncryptor "AES-256-GCM, random IV per value.<br>Stored as v1: + Base64. Key from DATA_ENCRYPTION_KEY"
    class EncryptedStringConverter {
        <<persistence, @Converter>>
    }
    class EncryptedLocalDateConverter {
        <<persistence, @Converter>>
    }

    Patient --|> User
    Doctor --|> User
    Administrator --|> User
    User --> UserRole : role
    Patient "1" *-- "0..*" Consent : consents
    Administrator ..> Doctor : verifies
    UserRepository ..> User : persists
    PatientRepository ..> Patient : persists
    DoctorRepository ..> Doctor : persists
    ConsentRepository ..> Consent : persists
    User ..> EncryptedStringConverter : fullName
    Patient ..> EncryptedLocalDateConverter : dateOfBirth
    EncryptedStringConverter --> FieldEncryptor : uses
    EncryptedLocalDateConverter --> FieldEncryptor : uses
```

## Model-to-code mapping

| Area                     | Current source                                                                                                                                  |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Main implementation      | [Users and consent](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/main/java/com/diseaseprediction/domain) |
| Verification             | [Tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/test)                                               |
| Setup and exact commands | [Repository guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/docs)                                       |

## Validation

Check migrations, persistence, consent changes, and encrypted-field behavior. Use the linked source
and current CI results for the latest test status. Model diagrams are not evidence that a deployment
was verified.

## Review

Keep this model consistent with its slice and update the [MDD index](../) when the scope changes.
Shared behavior is explained in the [application flows](../../../project/flows/).
