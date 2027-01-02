# Project overview

Pocket Doc helps a patient describe symptoms, receive a ranked assessment, and share a report with a
specialist. Doctors review assigned reports and publish appointment availability. Administrators
manage invitations, verification, and account status.

## What the system does

1. Hanko signs the user in. The backend checks the session and the local account.
2. A patient completes a profile and gives consent before submitting symptoms.
3. The prediction service maps symptoms, checks red flags, and produces a result. It can ask
   follow-up questions before completing an assessment.
4. The backend saves the assessment and its draft report. The patient can send an eligible report to
   a verified specialist and later read the review.
5. A patient can search availability and book a doctor's slot. Booking and report sharing are
   separate actions.

## Boundaries and limits

- Results are project predictions, not a medical diagnosis or proof of clinical accuracy.
- Dataset scores and probability calibration do not establish clinical performance.
- Patient, doctor, and administrator views share one React application.
- The Java backend owns authorization and persistence. The Python service receives prediction inputs
  and does not own patient sessions or saved records.
- Some interface routes are placeholders. Requirements are not all shipped features; see
  [requirements and implementation scope](requirements/).

## Read next

- [Architecture](architecture/): components, clusters, access, and traffic.
- [Application flows](flows/): assessments, report review, and appointments.
- [Delivery](delivery/): provisioning, builds, promotion, and GitOps.
- [Repository map](repositories/): implementation ownership and practical guides.
- [Contribution guide](contributing/): shared working and writing rules.
- [Lab index](../organizatorial/): models, reports, research, and team information.
