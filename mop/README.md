# Lab 9 — Monitoring-Oriented Programming

The Java backend observes report and assessment operations at runtime, checks each observed transition against a safety property, and runs a handler for validation or violation. The implementation uses handwritten Java instrumentation following the course's `HasNext` and `SafeEnum` examples. A `before` event captures the initial state, an `afterReturning` event captures the outcome of a successful call, and a separate monitor evaluates the observations.

## 1. Mandatory component — Specialist report lifecycle

The patient sends a report to a specialist, who can open it and submit clinical notes. If the assigned doctor is deactivated before reviewing it, the backend can hand the report to another doctor or return it to draft. [MDD Iteration 12c](https://github.com/Disease-Prediction-ASET26/disease-prediction-docs/blob/main/mdd/iteration12c/report-review-wiring.md)

### Safety property

Every report operation must start in an allowed state. On successful return, the report state must match the cell in the transition table. Each column represents the state observed at entry.

| **Observed operation** | **DRAFT** | **SENT** | **OPENED** | **REVIEWED** |
|---|---|---|---|---|
| Send | SENT | Forbidden | Forbidden | Forbidden |
| Open | Forbidden | OPENED | OPENED | REVIEWED |
| Review | Forbidden | REVIEWED | REVIEWED | REVIEWED |
| Hand over to another doctor | Forbidden | SENT | SENT | Forbidden |
| Return to draft | Forbidden | DRAFT | DRAFT | Forbidden |

Review may start directly from `SENT`. A handoff after opening makes the report `SENT` again so the replacement doctor can work on it.

### Observation and verification

1. On entry to `StoredReport.sendTo`, `open`, `review`, `handOverTo`, or `returnToDraft`, the method passes its operation and current status to `ReportLifecycleMonitor.before`.
2. The monitor looks up the expected status. A forbidden entry triggers the violation handler immediately at `WARN`. The domain method still applies its own guard.
3. Before a successful return, the method passes its resulting status to `afterReturning`. A match triggers the validation handler at `INFO`. A mismatch triggers the violation handler at `WARN` with the expected and actual states.

### Example traces

Sending a draft, opening it, and reviewing it produces these validation messages.

```text
MOP report.lifecycle validated: operation=SEND from=DRAFT to=SENT
MOP report.lifecycle validated: operation=OPEN from=SENT to=OPENED
MOP report.lifecycle validated: operation=REVIEW from=OPENED to=REVIEWED
```

Calling `review` on a draft triggers a warning at entry. A regression that made `sendTo` return with status `OPENED` would trigger a warning at successful return.

```text
MOP report.lifecycle violation: operation=REVIEW from=DRAFT
MOP report.lifecycle violation: operation=SEND from=DRAFT expected=SENT actual=OPENED
```

## 2. Bonus component — Assessment follow-up lifecycle

The backend records follow-up answers on the same stored assessment. Each answer advances the round counter. The assessment stays open for more questions or becomes complete when the workflow ends. The assessment is limited to a maximum of six rounds to prevent an unbounded follow-up question cycle. [MDD Iteration 7](https://github.com/Disease-Prediction-ASET26/disease-prediction-docs/blob/main/mdd/iteration7/README.md)

### Safety property

A stored answer can be recorded only on an `IN_PROGRESS` assessment that has not reached the maximum number of rounds.

If the call returns successfully:

- The round count must increase by exactly one.
- The round count must never exceed six.
- The final status must reflect the completion flag passed to the domain method.
- When the sixth round is reached, the assessment must become `COMPLETED`.

| **Status on entry** | **Previous rounds** | **Completion flag** | **Expected status on return** | **Expected rounds** |
|---|---|---|---|---|
| `IN_PROGRESS` | 0–4 | `false` | `IN_PROGRESS` | Previous rounds + 1 |
| `IN_PROGRESS` | 0–4 | `true` | `COMPLETED` | Previous rounds + 1 |
| `IN_PROGRESS` | 5 | `true` | `COMPLETED` | 6 |
| `IN_PROGRESS` | 5 | `false` | Forbidden | — |
| `IN_PROGRESS` | 6 or more | Either | Forbidden | — |
| `COMPLETED` | Any | Either | Forbidden | — |

The exact round increment guarantees progress for each successful follow-up operation. The upper bound of six rounds and mandatory completion at the limit ensure that the domain workflow cannot continue accepting follow-up answers indefinitely.

Monitoring these conditions allows the backend to detect regressions that could otherwise lead to an infinite follow-up cycle.

### Observation and verification

1. On entry to `StoredAssessment.recordFollowUp`, the method passes its current status, round count, and completion flag to `AssessmentFollowUpMonitor.before`. A violation must be reported at `WARN` if the assessment is already complete, the maximum round count has been reached, or the completion flag would leave the assessment open after the sixth round.
2. For an allowed operation, the monitor derives the expected next state and round count from the entry observation. The method passes its actual state and round count to `afterReturning` on success.
3. The monitor verifies that the round count has increased by exactly one, does not exceed six, and that the resulting status matches the expected status.
4. When all conditions match, the validation handler logs at `INFO`. An incorrect status, incorrect round increment, exceeded round limit, or failure to complete at the sixth round triggers the violation handler at `WARN`.

The older stateless follow-up path creates a new assessment. This monitor observes answers recorded on an existing assessment.

### Infinite loop prevention

Without a guaranteed round increment and an upper bound, the assessment could remain `IN_PROGRESS` indefinitely, repeatedly generating follow-up questions.

The combination of strict progress, a maximum of six rounds, and mandatory completion at the limit defines a bounded assessment lifecycle.

The domain logic enforces these constraints, while the runtime monitor verifies that they are respected. This provides an additional mechanism for detecting regressions that could cause an unbounded follow-up workflow.

### Example traces

A final answer on an in-progress assessment with three rounds advances it to round four and completes it. Attempting to record another answer on that assessment triggers a warning at entry. A successful call that skipped from round three to round five would trigger a warning on return.

```text
MOP assessment.followup validated: from=IN_PROGRESS to=COMPLETED rounds=4
MOP assessment.followup violation: operation=RECORD_ANSWER from=COMPLETED
MOP assessment.followup violation: expected=COMPLETED actual=COMPLETED expectedRounds=4 actualRounds=5
```

An assessment reaching its sixth round must be completed. The following illustrates the expected validation and violation traces for the maximum-round property.

```text
MOP assessment.followup validated: from=IN_PROGRESS to=COMPLETED rounds=6
MOP assessment.followup violation: expected=COMPLETED actual=IN_PROGRESS expectedRounds=6 actualRounds=6
MOP assessment.followup violation: maximumRounds=6 actualRounds=7
```

## Runtime behavior

Each monitor keeps the entry observation in a short-lived record tied to that method call. The first observed operation can therefore use the existing state of an entity loaded from the database, and independent calls keep separate observations.

The monitors log operation names, states, and round counts. A call rejected by an earlier API or service guard never reaches the observed domain method. A domain call that throws an input-validation exception produces no successful-return event. A validated event describes the in-memory transition. The surrounding transaction can still roll back.

The monitors detect and report property violations rather than modifying application state. Prevention of an infinite follow-up cycle relies on the domain logic enforcing the maximum round count and completion rules, while monitoring verifies their correctness at runtime.

## Demonstration

Run `WorkflowMonitoringTest` from the backend repository. It covers valid and forbidden calls through the domain methods and injects incorrect return observations to show both monitors detecting a regression. The five original monitor tests passed as part of the 244-test backend suite. The focused run needs no database.

```powershell
.\mvnw.cmd '-Dtest=WorkflowMonitoringTest' test
```

The maximum-round property should additionally be tested by verifying:

- Successful completion at the sixth round.
- Detection of an assessment remaining `IN_PROGRESS` after six rounds.
- Detection of a round count greater than six.
- Rejection of further answers after completion.

In the running app, send a completed report, then open and review it as its assigned doctor. The backend logs `MOP report.lifecycle validated` at each transition.

Answer a follow-up on a stored assessment to see `MOP assessment.followup validated`. Verify that the assessment completes no later than its sixth round and cannot continue generating follow-up rounds indefinitely.
## Use of AI

**Tool** — OpenAI Codex.

The following representative prompt summarizes the assignment and implementation work.

> Read the Disease Prediction project's MDD documentation, especially Iterations 7 and 12c,
> and trace the workflows to the Java backend. Use the course's `HasNext` and `SafeEnum`
> examples to implement two MOP monitors. For the mandatory component, observe specialist
> report operations and verify that each operation starts in an allowed state and reaches
> the expected state on success. For the bonus component, check that a stored follow-up answer
> is recorded only while the assessment is in progress, advances the round count by one, and
> sets the status according to the completion flag. Log a validation or violation using only
> the operation and state data needed to explain the verdict. Test both outcomes and document
> the safety properties, observation points, and example traces in English, with the mandatory
> component before the bonus.

Codex read the MDD models and traced the workflows to `StoredReport` and `StoredAssessment`.
It implemented the observation hooks and verifier classes, added five tests covering normal
transitions, forbidden attempts, and incorrect return states, and wrote this document. The
full backend run passed 244 tests.
