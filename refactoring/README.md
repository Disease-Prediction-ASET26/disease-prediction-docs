# Disease Prediction refactoring

Each assignment applies one technique from the [SourceMaking catalog](https://sourcemaking.com/refactoring)
to a working feature of the [Disease Prediction application](../requirments.md).
The source links capture the code before refactoring. See [Verification](#verification)
for the implementation pull requests and test results.

See [Use of AI](#use-of-ai) for the original team request, reproduction instructions,
and reconstructed prompts for [Carla](#carla), [Daria](#daria), [Alex P](#alex-p),
and [Alex R](#alex-r).

| Member | Feature | SourceMaking technique |
| --- | --- | --- |
| Carla | Appointment booking retries | [Extract Method](https://sourcemaking.com/refactoring/extract-method) |
| Daria | Stored assessment answers | [Decompose Conditional](https://sourcemaking.com/refactoring/decompose-conditional) |
| Alex P | Prediction ranking | [Replace Magic Number with Symbolic Constant](https://sourcemaking.com/refactoring/replace-magic-number-with-symbolic-constant) |
| Alex R | Assessment completion and urgency | [Extract Class](https://sourcemaking.com/refactoring/extract-class) |

## Carla — Extract Method

In [AppointmentService.book](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/blob/ab3b3f132cd3b1b4ea45ccc176a9cecd208d9526/src/main/java/com/diseaseprediction/service/appointment/AppointmentService.java#L139-L213),
the code that handles a repeated booking request sits between the consent check
and the checks for a new slot. A retry can return an existing visit before the
service checks availability.

Move the lookup by patient and request ID and the slot comparison into
`findPreviousBooking(patient, key, slot)`. Return an `Optional<Booking>`.
Keep the call inside the transaction, after consent verification and before
checking slot availability.

**Verify in `AppointmentIntegrationTest`** that the first request creates one visit,
a retry returns the same visit with `created = false`, and reusing the key for a
different slot still returns HTTP 409 with `request-reused`.

## Daria — Decompose Conditional

In [AssessmentApiService.continueAssessment](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/blob/ab3b3f132cd3b1b4ea45ccc176a9cecd208d9526/src/main/java/com/diseaseprediction/service/assessment/AssessmentApiService.java#L218-L239),
four checks determine whether a stored assessment has a usable answer.
The stateless path accepts a different request shape.

Name the condition `isIncompleteAnswer(answer)` and put the rejection in
`requireStoredAnswer(request)`. Keep the call after the stateless early return
and before loading the stored assessment. A valid answer can then flow directly
into the assessment update.

**Verify in `AssessmentApiServicePersistenceTest`** that a missing answer, a null or blank
symptom, and a missing `present` value still produce the same validation error.
An explicit `false` must count as an answer. Requests without an assessment ID
must still use the stateless path, also covered in `AssessmentApiServiceTest`.

## Alex P — Replace Magic Number with Symbolic Constant

In [classifier.py](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/blob/3e4a74a4f5c05cf6d96d6f49f74a6993c9f667a0/prediction_service/classifier.py#L20-L186),
`SklearnStrategy`, `RandomForestStrategy`, `KNNStrategy`, and `DecisionTreeStrategy`
each declare `top_k: int = 5`. The four defaults can drift apart.

Define `DEFAULT_TOP_K = 5` once at module level and use it in all four signatures.
Keep `CalibratedStrategy`'s default of `None` so it inherits the base strategy's limit.

**Verify in `tests/test_classifier.py`** using at least six classes with distinct
probabilities. The default must return the same five predictions in the same order.
With `top_k=2`, both the base strategy and its calibrated wrapper must return two
predictions unless the wrapper has its own override.

## Alex R — Extract Class

[AssessmentApiService](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/blob/ab3b3f132cd3b1b4ea45ccc176a9cecd208d9526/src/main/java/com/diseaseprediction/service/assessment/AssessmentApiService.java#L437-L477) builds the API response and decides
whether the follow-up loop ends. The same urgency decision affects both the
stored completion state and the `emergencyDetected` response field.

Move `isEmergency(result)` and `isFinal(result)` into a package-private
`AssessmentCompletionPolicy`. Delegate both response mapping and persistence
decisions to it. Keep the prediction service responsible for assigning urgency.

**Verify in `AssessmentCompletionPolicyTest`** with the following cases, then
check the response and saved state in `AssessmentApiServicePersistenceTest`.

| Prediction result | Emergency | Final |
| --- | --- | --- |
| Missing result | No | Yes |
| Emergency with follow-up requested | Yes | Yes |
| Non-emergency with follow-up requested | No | No |
| Non-emergency with follow-up false or unset | No | Yes |

## Use of AI

**Tool and model for all four proposals** — OpenAI Codex, based on GPT-6.
The exact model build was unavailable. One shared session produced the plan.
The member names identify assignments. No individual prompt histories were supplied.

### Original team request and follow-up

The initial request included the following assignment and team instructions
(line breaks and escaping normalized).

> Pull all git repos and read the description of the project. On established
> themes continue work at the project (All names will be in English). On first
> functional version every member will perform refactoring following one of the
> models from http://sourcemaking.com/refactoring (10 p).
> We are 4 members, Carla, Daria, Alex P and Alex R, make a readme in docs
> with the refactoring for each member.

The team then requested the AI documentation in this follow-up.

> can you add a section called use of ai and to invent a prompt that will give this exactly result for each member the tool and model/version (if known);
> - the prompts used, including relevant follow-ups;
> - how the generated results were used and any significant modifications made.
>
> The documentation should provide enough information for the instructor to reproduce the AI-assisted
> process and obtain comparable results.

Codex reviewed the project requirements, prior design assignments, source code,
and SourceMaking catalog. It used the results to draft the four proposals and
verification criteria above and linked this plan from the documentation index.
No application code was changed or tests run during this planning step.

The subsequent implementation request was “refractor the code as in the document”.
Codex applied the four changes and added regression checks. The existing
stored-answer tests already covered incomplete requests, so the additional
test checks that an explicit negative answer reaches the prediction client
and that an emergency ends the stored assessment. The classifier tests use
fixed probabilities for ranking and a small training set for calibration.

### How to reproduce the proposals

Use the source links in each assignment to open the files at the revisions
reviewed. For a local checkout, use the following revisions.

| Repository | Revision | Context |
| --- | --- | --- |
| `disease-prediction-docs` | `c0f4bff` | `requirments.md` and `design/design-patterns.md` |
| `disease-prediction-be` | `ab3b3f1` | Java services and their tests for Carla, Daria, and Alex R |
| `disease-prediction-ai` | `3e4a74a` | Python classifier and tests for Alex P |

The prompts below are **reconstructed for reproduction**. They include the
decisions made in the shared session so another run can produce comparable
proposals. For each member, start a fresh session with the relevant files,
send the shared instruction and member prompt together, then send the follow-up.
Compare the proposed behavior and checks with the corresponding assignment above.
Exact wording may vary.

**Shared instruction**

> Read the supplied project requirements, design notes, and source files.
> Use the linked SourceMaking technique for this member. Write a short English
> Markdown section with the member's name and technique as the heading. Link
> to the original source, explain the current problem, propose a change that
> preserves behavior, and name the tests and expected outcomes. Produce a plan
> only. Use English identifiers and distinguish proposed tests from executed tests.

#### Carla

**Prompt**

> Apply Extract Method to the retry logic in AppointmentService.book. Identify
> the lookup by patient and request ID and the comparison with the requested
> slot. Propose findPreviousBooking(patient, key, slot) returning Optional<Booking>.
> Explain where to call it and what happens when no previous booking exists.

**Follow-up**

> Check the transaction and the order of consent and availability checks.
> In AppointmentIntegrationTest, specify the expected visit count and created
> flag for a retry, plus the HTTP status and error code for a conflicting slot.

**Use and refinements** — The plan isolates the lookup and slot comparison.
It leaves consent and availability checks in the original method so a valid
retry can return the existing visit even when the slot is no longer available.

#### Daria

**Prompt**

> Apply Decompose Conditional to the stored-answer validation in
> AssessmentApiService.continueAssessment. Propose isIncompleteAnswer(answer)
> and requireStoredAnswer(request). Show where validation belongs relative to
> the stateless return and the history lookup.

**Follow-up**

> List AssessmentApiServiceTest cases for a missing answer, null or blank
> symptom, absent present value, explicit false, and a request without an
> assessment ID. Preserve the existing validation error.

**Use and refinements** — The proposal limits the new validation to stored
assessments. It explicitly distinguishes a negative answer from a missing one.

#### Alex P

**Prompt**

> Apply Replace Magic Number with Symbolic Constant in prediction_service/classifier.py.
> Identify every constructor that defaults top_k to 5. Propose a module-level
> DEFAULT_TOP_K and list the signatures that should use it.

**Follow-up**

> Inspect CalibratedStrategy before changing any defaults. Explain what None
> means there. Design tests in tests/test_classifier.py with six distinct
> probabilities to check ranking, an explicit limit of two, inheritance,
> and a wrapper override.

**Use and refinements** — The plan names the four constructors that share
the value five. It keeps the calibrated wrapper's inherited limit intact.

#### Alex R

**Prompt**

> Trace how AssessmentApiService uses isEmergency and isFinal when it builds
> responses and saves assessment state. Apply Extract Class by moving both
> decisions into a package-private AssessmentCompletionPolicy. Identify which
> service supplies urgency and which callers should use the new class.

**Follow-up**

> Derive a table with Emergency and Final columns for a missing result,
> an emergency requesting follow-up, and non-emergencies with follow-up true,
> false, or unset. Separate AssessmentCompletionPolicyTest checks from
> AssessmentApiServicePersistenceTest checks.

**Use and refinements** — The earlier design notes describe a Java red-flag
handler chain. Inspection of the current request path showed that the prediction
service supplies urgency. The proposal therefore focuses on how the backend
uses that value to end follow-up and populate the response.

## Verification

| Members | Implementation | Branch |
| --- | --- | --- |
| Carla, Daria, Alex R | [Backend PR #162](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/pull/162) | `refactor/booking-and-assessments` |
| Alex P | [AI PR #117](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/pull/117) | `refactor/classifier-top-k` |

Both pull requests target `develop`.

Before refactoring, 24 tests across the appointment and assessment suites
and 25 classifier tests passed. The new policy class was tested after extraction.

From the backend repository with Java 25 and Docker running, run
`./mvnw clean test` (Windows PowerShell `.\mvnw.cmd clean test`).
All 346 backend tests passed with no skips. These include 4 appointment tests,
20 assessment service tests, and 5 completion policy cases.

From the AI repository with the project dependencies installed, run
`python -m pytest tests/test_classifier.py tests/test_calibration.py tests/test_explanation.py`.
All 41 tests passed after refactoring, including the default ranking,
inherited limit, and explicit override checks.
