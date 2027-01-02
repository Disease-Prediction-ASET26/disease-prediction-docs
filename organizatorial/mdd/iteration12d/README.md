# Iteration 12d — Doctor reservations and appointments

**Local implementation in progress.** The [application plan](../APP_PLAN.md) connects both
workspaces. A verified doctor publishes a
time they can commit to. A patient chooses the doctor and time, confirms once and sees the same
appointment in both workspaces. The first release is complete when either party can cancel and
both calendars reflect the outcome after refresh.

Doctors publish a whole day at once and patients search by month. See
[Doctor schedules and patient booking](calendar-improvements.md) for the plan, the decisions made
while building it, the test results and screenshots.

## Try the first implementation

1. Start the backend normally. Flyway applies V10 and V11. Under **Admin ? Invitations**,
   select a doctor specialty and clinic. Choose a fictional Iași preset for testing or
   enter the public clinic name and address. Acceptance saves it to the doctor's profile.
   Existing doctors inherit their latest usable slot address or Demo Clinic Copou.
   See the [backend setup](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/docs).
2. As a verified doctor, open **Schedule** and choose **Add slots**. Pick a publication date, enter
   one or more time ranges, switch off the times you do not want and publish them together.
   **Single slot** publishes one time. The publication date is separate from the week on screen.
3. In a separate patient session, open **Appointments** and choose **Find a specialist**.
   Move to the month, filter by specialty and select dates to narrow the list. Choose a time,
   check the details and confirm. The visit appears in **My visits**.
4. Refresh the doctor's schedule. The patient's name should occupy the slot. Cancel as the
   patient and verify the time reopens. Book again and cancel as the doctor to close the slot.

The [appointment contract](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/blob/develop/src/main/resources/openapi/appointment-api.yaml)
and [React pages](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/blob/develop/src/routing/routes/AppointmentRoutes.tsx) cover
the calendar workflow. Email delivery, deployment verification and production rollout remain
open. Calendar changes are visible after refresh or returning focus to the window.

## Starting point

- The [React router](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/blob/develop/src/routing/appRouter.tsx) already reserved
  `/appointments` and `/doctor/schedule`. The new pages reuse the role gates and navigation.
- [Iteration 12c](../iteration12c.md) provides doctor verification, account
  management and report sharing. [ReportRoutingService](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/blob/develop/src/main/java/com/diseaseprediction/service/assessment/ReportRoutingService.java)
  picks the lowest-ID eligible specialist for a report. Booking must honor the patient's selected
  slot even when a different doctor received the report.
- The [Spring contracts](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/main/resources/openapi) previously
  lacked booking operations. The module uses Hanko identity, PostgreSQL, access audit and Spring.
  Availability needs no prediction call, Kafka topic or new service.

## Product decisions to confirm before implementation

| Decision | Proposed first release | Reason |
| --- | --- | --- |
| Confirmation | Immediately confirm a published slot | The doctor commits when publishing. No pending queue or expiring holds. |
| Duration | One-off 30-minute slots starting on the hour or half-hour | A common grid makes overlap checks enforceable with unique indexes. |
| Visit format | In person at the clinic assigned to the doctor during registration | The slot keeps the published address. Use fictional presets only for testing. |
| Access | Allow direct specialty browsing and an optional shortcut from a completed assessment | Patients can book without sharing a report or running another assessment. |
| Consent | Require current patient consent to create a booking. Keep existing reservations visible and cancellable after withdrawal. | Confirm consent wording and retention with the product owner before rollout. |
| Cancellation | Either participant can cancel before the start. Only patient cancellation reopens availability. | A doctor who cancels may be unavailable for that time. |

Use `Europe/Bucharest` as the proposed clinic zone. Display the clinic date, time and zone on every
confirmation. Each slot stores the doctor?s clinic at publication. Defer recurring schedules, payments, video,
waitlists, attendance tracking and rescheduling. A future reschedule should secure the new slot
and release the original in one transaction.

## User journeys

1. **Doctor publishes availability.** Schedule opens on the current week with a mobile list view.
   Show the verification message used by the inbox for unverified doctors. An eligible doctor picks
   a day and time, previews the end time and publishes. Offer **Withdraw** on open slots and
   **Cancel appointment** on booked ones. Show the patient's display name only on their booking.
2. **Patient finds a slot.** Appointments opens with upcoming visits, history and **Find a specialist**.
   Filter by specialty and date, then group available times by doctor. Reuse the exact
   [specialty values](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/blob/develop/src/domain/admin.ts) in a shared module.
   When no matches exist, offer another date or specialty. Distinguish an empty result from a
   failed request and provide retry.
3. **Optional report shortcut.** From a completed, non-emergency report, preselect the top-ranked
   prediction's specialty using the same ranking rule as report routing. Check the assessment
   response and TypeScript decoder for the specialty field. Fall back to manual selection when
   unmapped. Keep the urgency banner and omit the shortcut on emergency or unfinished assessments.
   Keep the filter in UI state. Never send symptoms, assessment IDs or report contents to booking.
4. **Patient confirms.** Show doctor, specialty, clinic address, date, time, duration and cancellation
   policy. Explain that booking leaves report sharing unchanged. Disable duplicate submits. Show a
   confirmation only after the server commits. On conflict refresh times, preserve filters and
   announce the change to screen readers. On timeout retry with the same request ID.
5. **Both manage the visit.** Refresh on page entry, window focus and successful changes. Confirm
   cancellation with the exact visit details. Retain the cancelled entry in both histories, with
   who cancelled and when. A new booking of the same slot gets its own appointment ID.

## Slot and appointment lifecycle

The diagram shows the effective slot state. Store publication and withdrawal on the slot.
Derive occupancy from its current appointment and past or expired labels from server time.
A past booking does not establish attendance.

```mermaid
stateDiagram-v2
    [*] --> Open: Doctor publishes
    Open --> Withdrawn: Doctor withdraws or is deactivated
    Open --> Booked: Patient confirms
    Booked --> Open: Patient cancels before start
    Booked --> Withdrawn: Doctor cancels or is deactivated
    Open --> Expired: Start reached
    Booked --> Past: End reached
```

[Editable diagram](reservation_lifecycle.mmd)

## Backend contract and storage

Start with `src/main/resources/openapi/appointment-api.yaml`, register it in the Maven generator,
run `./mvnw generate-sources` and implement the generated interfaces with thin controllers.
Use the existing API problem format. Identify both participants on the server from the signed-in
user and the slot. Never accept a caller-supplied patient or doctor identity on writes.

| Method and path | Actor and behavior |
| --- | --- |
| `POST /api/doctor/slots` | Active verified doctor publishes `startsAt` with explicit offset. Return 201 and the slot. |
| `POST /api/doctor/slots/batch` | Active verified doctor publishes up to 50 distinct starts of one clinic day. Return 200 with created and skipped starts. Invalid input creates nothing. |
| `DELETE /api/doctor/slots/{slotId}` | Owning doctor withdraws an open future slot. Return 204. A booked slot returns 409. |
| `GET /api/doctor/schedule?from=&to=` | Owning doctor sees open slots, bookings, cancellations and the future times they closed. |
| `GET /api/availability?specialty=&from=&to=` | Patient sees open future slots with slot ID, opaque doctor ID, doctor display name, specialty, times and clinic details. |
| `POST /api/appointments` | Patient submits `slotId` and `requestId`. Return 201 with the confirmed appointment, or 200 for a replay. |
| `GET /api/appointments?from=&to=` | Patient sees only their own appointments, including cancellations. |
| `POST /api/appointments/{id}/cancel` | Either participant cancels. Return the updated record. Repeating cancellation leaves the original actor and time intact. |

Use half-open date ranges, capped at 31 days per request, ordered by start and ID. Use 400 for
invalid times or ranges, 401 for missing authentication, 403 for role or eligibility failures,
404 for inaccessible individual resources and 409 for conflicting changes. Give conflicts distinct
codes such as `slot-unavailable`, `patient-time-conflict` and `appointment-started`.

### PostgreSQL invariants

Add the next Flyway migration after [V9](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/blob/develop/src/main/resources/db/migration/V9__admin_audit_resources.sql).
Use UUID keys, `timestamptz` instants and server-generated timestamps.

- `appointment_slots` holds `id`, `doctor_id` referencing `doctors.user_id`, `starts_at`,
  `created_at` and nullable `withdrawn_at`. Enforce 1,800-second UTC grid alignment and derive
  the end as start plus 30 minutes. Unique active publication per doctor and start where
  `withdrawn_at IS NULL`. Index open publication times for search.
- `appointments` holds `id`, `slot_id`, `patient_id` referencing `patients.user_id`, `starts_at`,
  `request_id`, `created_at`, `cancelled_at` and `cancelled_by` (patient, doctor or system).
  Require both cancellation fields together. Bind `(slot_id, starts_at)` to a unique
  `(id, starts_at)` on slots so the copied time cannot drift. A null cancellation time means
  confirmed. Index patient history by patient and time.
- Two partial unique indexes where `cancelled_at IS NULL` protect `slot_id` and
  `(patient_id, starts_at)`. A unique `(patient_id, request_id)` protects retries even after
  cancellation. Variable durations would require a new overlap constraint before introduction.

### Transaction and account rules

1. For booking, resolve the doctor from the slot. Lock participant user rows in stable ID order,
   then the slot. Recheck account status, verification, ownership where applicable and consent
   using current state. Resolve a repeated request ID before testing availability. Return its
   existing record for the same slot and reject reuse for another slot.
2. Recheck future time, withdrawal and occupancy under lock. Insert and commit. Translate uniqueness
   conflicts into the appropriate 409 after rollback. Never rely on the browser's last search.
3. For cancellation, lock the slot before its appointment and verify the appointment ID. A retry
   against an old cancelled booking must never release a newer reservation. Withdraw the slot in
   the same transaction for doctor cancellations. Reject changes once the visit starts.
4. Extend `AccountAdminService` deactivation under its account lock. Withdraw a doctor's future
   slots and system-cancel future visits for either deactivated participant. Reopen slots only
   when the patient was deactivated and the doctor remains eligible. Preserve history and existing
   report handoff behavior. Reactivation restores no bookings.
5. Extend audit resource types in SQL, Java and the admin UI for slots and appointments. Keep names,
   times of visits, specialty filters and clinical data out of telemetry and request logs. Use the
   existing encrypted profile for display names. Grant no report access through reservations.

## Delivery order and acceptance tests

| Step | Work and exit test |
| --- | --- |
| 1. Agree on the contract | Confirm the product decisions, clinic assignments and cancellation notification channel. Review example payloads with both teams. Generate and compile the Spring API and define matching React client types. |
| 2. Publish and search | Migrate PostgreSQL, implement eligibility and add Schedule plus patient search behind a rollout flag. A verified doctor publishes a slot, a patient finds it, withdrawal removes it. Unverified and inactive accounts cannot publish. |
| 3. Reserve and cancel | Add booking transactions, histories, audit, deactivation and the confirmation UI. Two patients racing for one slot produce one confirmation. One patient racing for two simultaneous doctors also gets one confirmation. |
| 4. Connect reports and notifications | Add the optional specialty shortcut and post-commit confirmation and cancellation notices. Reuse the mail infrastructure with a durable pending-delivery record, retries and deduplication by event and recipient. Send a generic sign-in link. A mail failure leaves the reservation intact. |
| 5. Verify and release | Run backend Testcontainers tests with `./mvnw clean test`, frontend unit and integration suites and production build. Exercise the full journey with separate signed-in users and Mailpit before enabling both pages together. |

Include stale search, lost response, duplicate cancellation after rebooking, foreign IDs, revoked
consent, deactivation racing a booking, past slots, adjacent visits and both daylight-saving
transitions. Test keyboard operation, narrow screens and refresh after sign-in. Verify that a
booking with doctor B leaves a report assigned to doctor A unchanged and inaccessible to B.

Monitor booking conflicts, failed writes and undelivered notices using aggregate counts. If rollout
fails, disable new publication and booking while keeping existing schedules, history, cancellation
and notification processing available. Keep migrations and confirmed appointments intact.
