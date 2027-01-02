# Doctor schedules and patient booking

This plan extends the [Iteration 12d requirements](README.md). It covers
`/doctor/schedule` and `/appointments`. All interface text stays in English.

**Implemented on feature branches.** See [what was built](#what-was-built) and the
[verification results](#verification-results). It still needs review and a check with real sign-in.

## What users should be able to do

**Doctor.** On Schedule, select a day and choose **Add slots**. Enter 09:00–12:00
and 13:00–16:00. The preview shows twelve 30-minute slots and leaves lunch free.
Turn off 10:30 to publish eleven. If 14:00 is already booked, the preview marks
it as booked, protects it from changes and offers **Publish 10 slots**. Show
the clinic and date beside the action. Keep single-slot publishing available.

**Patient.** On Find a specialist, choose a specialty and see the entire month.
Each day shows how many future slots are open. With no dates selected, list all
open times for the month. Select the 6th, 9th and 14th to narrow the list to
those dates. Select a date again to remove it. **Show whole month** clears the
date filter. Counts for other days remain visible. Picking several dates filters
the search. It never creates several bookings.

## Implementation plan

### 1. Separate browsing from editing

Split the shared calendar in `AppointmentRoutes.tsx` into focused controls for
doctor publication, availability search, visit lists and confirmation. Reuse
the existing navigation, role gates, API client, loading states and clinic-time
helpers. Keep the doctor's edit date independent of the displayed week.
Keep My visits separate from search. Changing the month resets selected dates
and any unconfirmed slot, retains specialty and announces the new month.

### 2. Publish a day's slots together

- Add a proposed `POST /api/doctor/slots/batch` to `appointment-api.yaml`
  before implementing the Spring controller, service and TypeScript client.
  Keep the existing single-slot endpoint. Regenerate the API with Maven.
- Send a bounded list of distinct, offset-aware start instants for one clinic
  day. Accept at most the number of half-hour starts on that local date, up to
  50 on a clock-change day. Derive doctor and clinic from the verified account.
- Generate candidates from one or more non-overlapping time ranges. Include
  the start, exclude the end and allow individual exclusions. Reject invalid
  ranges. Distinguish open, booked, past and newly selected times in the preview.
- Recommended conflict behavior: reject the entire batch for invalid input or
  authorization failure. For valid requests, insert only missing times within
  one transaction. Reuse the account lock and database uniqueness rules.
  Return created and skipped starts separately. A retry must never duplicate
  slots, change a booking or reopen a withdrawn time without explicit intent.
  Refresh before reporting the outcome of an uncertain request.
- Use one submission, prevent double clicks and show an accurate result such
  as “10 slots published. 1 time was already taken.” Keep the user's ranges
  available for correction. Preserve cancellation, withdrawal and audit rules.

### 3. Show all availability for a month

- Use the existing availability endpoint and specialty filter. Build month
  boundaries in `Europe/Bucharest`. Query two adjacent intervals, from the
  first to the 16th and from the 16th to the next month's first day. Use
  inclusive starts and exclusive ends. This respects the backend's 31-day
  elapsed-time limit even when clocks go back.
- Merge by slot ID, sort by instant, and group by clinic date, then doctor and
  clinic. Use a stable public doctor identifier for grouping. The current
  `Visit` type has only a name, so extend the availability contract if needed
  to distinguish doctors with identical names. Book by slot ID.
- Keep date selection local. Do not fetch again for each date click. Ignore
  stale responses after navigation. If either interval fails, mark the month
  incomplete and offer Retry. Never present missing data as zero availability.
- Provide Previous month, Today, Next month, Show whole month and Earliest
  available. The last action moves focus to the first matching time without
  reserving it. Use a clear empty state with a way to broaden the search.
- Show the chosen doctor, specialty, clinic address, date, time, zone, duration
  and cancellation policy before confirming. Preserve the same request ID on
  timeout. After a conflict refresh counts and results, keep filters and
  announce the change. Refresh on window focus and successful changes.

### 4. Align the interface

Use the existing design system and scoped `appointments.css` styles. Replace
the shared wrapping action row with a grid for labeled controls and a separate
navigation row. Align inputs and buttons along their lower edge. Use consistent
control heights, spacing and padding. Keep long clinic names and addresses
inside their column.

| Desktop | Mobile |
| --- | --- |
| Month grid on the left, matching times on the right | Compact month above a chronological list |
| Doctor ranges beside the preview | Ranges, preview and publish action stacked in that order |
| Stable columns for visit details, status and actions | One card per visit with full-width primary action |

Use Monday-first weeks, visible focus, accessible date labels with counts,
keyboard navigation, pressed states and text or icons in addition to color.
Make repeated autumn times distinguishable by offset. Show a loading state,
an empty state, a retryable failure and a success message in the same layout.

### 5. Verify before release

- Test the doctor example above, overlapping ranges, stale previews,
  concurrent submissions, retries, past times, account eligibility and
  publication on both daylight-saving transitions.
- Test February in a leap year, October's extra hour, December to January,
  the 16th boundary, partial failures, rapid navigation and multi-date selection.
- Verify that two patients cannot reserve the same slot. A patient cancellation
  reopens the time and a doctor cancellation closes it. Preserve consent,
  history, the report shortcut and independence from report sharing.
- Run backend `./mvnw clean test` with Docker and the frontend's lint, unit,
  integration and production build scripts. Verify the actual screens with
  separate doctor and patient sessions at 360, 768 and 1440 pixels. Check
  keyboard operation, wrapping, zoom, focus after errors and horizontal overflow.

## What was built

| Area | Where |
| --- | --- |
| Contract | [`appointment-api.yaml`](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/blob/develop/src/main/resources/openapi/appointment-api.yaml): `POST /api/doctor/slots/batch`, `withdrawn` on the doctor's schedule, `doctorId` on entries |
| Batch rules | [`AppointmentService.publishBatch`](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/blob/develop/src/main/java/com/diseaseprediction/service/appointment/AppointmentService.java) and `CalendarQueries.lockTimes` |
| Clinic dates and ranges | [`clinicTime.ts`](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/blob/develop/src/domain/clinicTime.ts) and `slotRanges.ts` |
| Screens | [`components/appointments`](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/tree/develop/src/components/appointments): `SlotPublisher`, `DoctorSchedule`, `AvailabilitySearch`, `MonthCalendar`, `MyVisits` |

No migration was needed. The existing unique indexes and account locks cover the batch.

### Decisions made while building

1. **Closed times need explicit intent.** The server skips a time the doctor withdrew, or closed by
   cancelling a visit, with the reason `WITHDRAWN`. The request reopens it only when the start is
   also listed in `reopen`. The preview shows such times switched off as **Closed by you**.
2. **A withdrawal beats a retry.** The batch locks the day's slots before it reads their state, so
   a retry that arrives during a withdrawal does not publish the time again.
3. **Skipped times carry a reason:** `OPEN`, `BOOKED` or `WITHDRAWN`. A retry of a finished batch
   returns every start as skipped.
4. **An uncertain publication is never sent again automatically.** The page reads the day from the
   server and reports how many slots are live.
5. **A lost booking response keeps the chosen time and its request ID.** Confirming again returns
   the same visit.
6. **`doctorId` is the account's random ID.** It groups times and separates doctors with the same
   name. Booking still uses the slot ID.
7. **My visits also uses months,** with upcoming visits first, then past and cancelled ones.
   Weeks on the doctor's schedule start on Monday.

## Verification results

Checked on 31 December 2026.

| Check | Result |
| --- | --- |
| Backend `./mvnw clean test` with Docker | 354 tests pass, 8 of them new for batch publication |
| Frontend unit and integration tests | 187 and 102 pass |
| Types, lint, formatting, production build | Pass |
| Browser, separate doctor and patient sessions at 360, 768 and 1440 pixels | Pass. No horizontal overflow, clipped text or uneven control rows. Dark mode and a 640 pixel viewport, equal to 200% zoom at 1280, also checked. |

The browser check used the real frontend, backend and PostgreSQL with fictional accounts. It
covered the doctor example above, a slot taken by a second patient during booking, a lost booking
response, cancellation, a half-loaded month and an empty month.

Not covered:

- Sign-in with a real Hanko server. A local stand-in signed the test tokens.
- A screen reader. Roles, names, focus and keyboard use were checked by tests and in the browser.
- The report shortcut was tested with its specialty filter, but not from a new AI assessment.

### Screenshots

All people, clinics and visits are fictional.

| | 1440 | 768 | 360 |
| --- | --- | --- | --- |
| Doctor preview | ![Doctor preview on desktop](screenshots/doctor-preview-1440.png) | ![Doctor preview on a tablet](screenshots/doctor-preview-768.png) | ![Doctor preview on a phone](screenshots/doctor-preview-360.png) |
| Patient confirmation | ![Patient confirmation on desktop](screenshots/patient-review-1440.png) | ![Patient confirmation on a tablet](screenshots/patient-review-768.png) | ![Patient confirmation on a phone](screenshots/patient-review-360.png) |
