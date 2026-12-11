# MDD Iteration 12b — Specialty routing and the doctor inbox (AI + backend, FR-P4, FR-D1)

See the [Iteration 12c follow-on](../iteration12c/report-review-wiring.md) for the current
patient send action, React inbox and review, and patient readback.

Design and model-to-code record for the specialty-routing slice. It wires a completed patient
assessment to the right specialist by specialty, gives the doctor an inbox to review the report,
and sends the doctor's clinical notes back to the patient, so communication runs both ways.

- **Anchored to:** FR-P4 (map predicted diseases to specialties for direct routing), FR-D1 (a
  secure inbox for doctors to review patient reports), and UC1 step 5 (the patient's report reaches
  a specialist).
- **Lives in:** `disease-prediction-be` on branch `feat/specialty-report-routing` (from `develop`,
  PR into `develop`). The AI service already maps disease to specialty; no AI change was needed.
- **Status:** backend done and tested (172 backend tests pass, 25 new).
- **Out of scope:** the doctor-facing React portal (the API is ready for it); doctor sign-up and
  the administrator verification flow (doctors are seeded verified for now); email or Kafka
  notifications when a report is routed or reviewed.

> Render the `.mmd` files with the VS Code *Markdown Preview Mermaid* extension, IntelliJ's Mermaid
> plugin, or by pasting into <https://mermaid.live>.

---

## Step 1 — Requirements envisioning

- Slice: once an assessment is final, route its report to a specialist who treats the predicted
  condition, let that specialist review it, and show the patient the response.
- The specialty comes from the **top-ranked prediction**, which the AI service already maps
  (e.g. *Hypertension → Cardiology*). If the top prediction has no specialty, or no verified doctor
  practises it, the report stays a draft; routing never fails the assessment.
- Two-way communication means the loop closes: patient → report → specialist → clinical notes →
  patient. The patient reads the doctor's specialty, review time and notes on their own assessment.

| Report status | Meaning |
| --- | --- |
| `DRAFT` | Created with the assessment; not yet routed |
| `SENT` | Routed to a matching verified specialist (FR-P4) |
| `OPENED` | The specialist has opened it |
| `REVIEWED` | The specialist has added clinical notes (FR-D1) |

## Step 2 — Architecture / platform envisioning (SOA)

Each service keeps its role; the change is in the backend.

| Layer | Before | After |
| --- | --- | --- |
| AI (Python) | Maps disease → specialty on each prediction | Unchanged |
| Backend (Java) | Drops the specialty; every report stays `DRAFT`; no doctor API | Relays the specialty, routes the report by it, exposes a doctor inbox, returns clinical notes |
| Frontend (React) | — | No change this slice; the API is ready for a doctor portal |

The backend stays contract-first. The specialty is added to `DiseasePrediction` in
`assessment-api.yaml`, and a new `doctor-api.yaml` defines the inbox endpoints. Both are regenerated
with `./mvnw generate-sources`; no generated code is hand-edited.

### Routing rule (FR-P4)

- Trigger: an assessment becomes final (no follow-up needed, or an emergency ends the loop).
- Input: the specialty of the rank-1 prediction.
- Match: a **verified** doctor whose `specialty` equals it, chosen deterministically (lowest id).
- Effect: the report moves `DRAFT → SENT` and is linked to that doctor, inside the same
  transaction that stores the assessment.
- No match (no specialty, or no verified doctor): the report stays `DRAFT`.

### Doctor inbox (FR-D1)

| Endpoint | Transition | Purpose |
| --- | --- | --- |
| `GET /api/doctor/reports` | — | List the reports routed to the signed-in doctor |
| `GET /api/doctor/reports/{id}` | `SENT → OPENED` | Open one report with its symptoms and result |
| `POST /api/doctor/reports/{id}/review` | `→ REVIEWED` | Add clinical notes for the patient |

Access is scoped to the signed-in doctor: every query filters by the doctor's id, so a doctor sees
and acts only on reports routed to them. The `DOCTOR` role is required by the security chain; an
unverified doctor is refused with `doctor-not-verified`.

## Step 3 — Model the slice

### Structural model (`routing_class.mmd`)

See [`routing_class.mmd`](routing_class.mmd): `ReportRoutingService` reads the top prediction's
specialty, finds a verified `Doctor` via `DoctorRepository`, and calls `StoredReport.sendTo(...)`.
`DoctorInboxService` lists, opens and reviews reports through `StoredReportRepository`. The report's
status transitions are invariants on `StoredReport`.

### Sequence (`routing_sequence.mmd`)

See [`routing_sequence.mmd`](routing_sequence.mmd): the full flow from assessment submission through
routing, the specialist's review, and the notes returning to the patient.

### Baseline vs refined (`baseline_vs_refined.mmd`)

See [`baseline_vs_refined.mmd`](baseline_vs_refined.mmd).

## Step 4 — Model-to-code transformation

**Contract (`disease-prediction-be`, contract-first)**

- `assessment-api.yaml` — adds `specialty` to `DiseasePrediction`; enriches `ReportSummary` with
  `doctorSpecialty`, `reviewedAt` and `clinicalNotes` so the patient reads the doctor's response.
- `doctor-api.yaml` (new) — `DoctorReportSummary`, `DoctorReportDetail`, `ReviewReportRequest`, and
  the three inbox operations. Registered as a third generator execution in `pom.xml`.

**Domain and persistence**

- `StoredReport` — adds the state machine: `sendTo(doctor, when)` (`DRAFT → SENT`), `open()`
  (`SENT → OPENED`, a no-op once open), `review(notes, when)` (`→ REVIEWED`, rejects blank notes and
  a still-draft report). Adds the `reviewed_at` column (migration `V5`).
- `DoctorRepository.findBySpecialtyAndVerifiedTrue(...)` and a new `StoredReportRepository`
  (inbox queries, scoped by doctor id). `V5` also adds a partial index on verified doctors by
  specialty.

**Services and web**

- `ReportRoutingService` — the FR-P4 routing rule; called from `AssessmentHistoryService` when an
  assessment is stored final, inside the transaction so `SENT` and the doctor link persist.
- `HttpPredictionClient` — maps the AI's `specialty` field onto each prediction (it was dropped
  before).
- `DoctorInboxService` + `DoctorInboxController` — the FR-D1 inbox, access-guarded and audited.
- `SecurityConfig` — `/api/doctor/**` requires the `DOCTOR` role.

## Step 5 — Validate / test

| Scope | Result |
| --- | --- |
| `StoredReport` state machine (unit) | DRAFT→SENT→OPENED→REVIEWED, and every rejected transition |
| `ReportRoutingService` (unit) | routes on the rank-1 specialty; no match or no specialty leaves DRAFT; deterministic doctor choice |
| Doctor inbox end-to-end (Testcontainers) | route → list → open → review → patient reads notes back; cross-doctor access is 404; unverified doctor is 403; a patient cannot reach the inbox; blank notes are 400 |
| Full backend suite | 172 tests pass (25 new), 0 failures |

Acceptance criteria:

- A completed assessment whose top disease maps to Cardiology is routed to a verified cardiologist;
  the report is `SENT` with that doctor attached.
- The doctor lists the report, opens it (`OPENED`), and reviews it with notes (`REVIEWED`).
- The patient then sees `REVIEWED`, the doctor's specialty, the review time, and the clinical notes
  on their own assessment.
- With no verified doctor in the specialty, the report stays `DRAFT` and appears in no inbox.
- A doctor cannot open another doctor's report; a patient cannot reach the inbox.

## Step 6 — Review & refine the model

1. **One routing rule, in one place.** `ReportRoutingService` holds the FR-P4 rule; the status
   transitions are invariants on `StoredReport`, so no caller can set an invalid status.
2. **Specialty from the top prediction only.** Routing uses the rank-1 specialty; it does not fall
   back to a lower-ranked disease, which would route on a less likely condition.
3. **Best-effort routing.** No specialty or no verified doctor leaves the report `DRAFT` rather than
   failing the assessment. A later iteration can re-route drafts when a matching doctor appears.
4. **Least privilege on the inbox.** Every doctor query filters by the signed-in doctor's id, and
   the `DOCTOR` role plus the verified check gate the endpoints. A foreign report is a 404, not a
   403, so the inbox does not reveal which report ids exist.
5. **Two-way, but asynchronous.** The patient reads the reply by reloading the assessment. Pushing a
   notification (email or Kafka) is a later iteration (roadmap 11 and 13).
6. **Backward compatible.** The new response fields are nullable; older clients ignore them.

## Roadmap check

| Roadmap iteration | Status |
| --- | --- |
| 12 — Doctor and admin apps (React) | Backend portion done (FR-P4 routing + FR-D1 inbox API); the React doctor portal and the admin verification flow remain |
