# Runtime workflow monitors

The Java backend observes report and assessment operations at runtime, checks each observed
transition against a safety property, and runs a handler for validation or violation. The
implementation uses handwritten Java instrumentation following the course's `HasNext` and `SafeEnum`
examples. A `before` event captures the initial state, an `afterReturning` event captures the
outcome of a successful call, and a separate monitor evaluates the observations.

## Mandatory component: specialist report lifecycle

The patient sends a report to a specialist, who can open it and submit clinical notes. If the
assigned doctor is deactivated before reviewing it, the backend can hand the report to another
doctor or return it to draft. [MDD Iteration 12c](../mdd/iteration12c/)

### Safety property

Every report operation must start in an allowed state. On successful return, the report state must
match the cell in the transition table. Each column represents the state observed at entry.

| **Observed operation**      | **DRAFT** | **SENT**  | **OPENED** | **REVIEWED** |
| --------------------------- | --------- | --------- | ---------- | ------------ |
| Send                        | SENT      | Forbidden | Forbidden  | Forbidden    |
| Open                        | Forbidden | OPENED    | OPENED     | REVIEWED     |
| Review                      | Forbidden | REVIEWED  | REVIEWED   | REVIEWED     |
| Hand over to another doctor | Forbidden | SENT      | SENT       | Forbidden    |
| Return to draft             | Forbidden | DRAFT     | DRAFT      | Forbidden    |

Review may start directly from `SENT`. A handoff after opening makes the report `SENT` again so the
replacement doctor can work on it.

### Observation and verification

1. On entry to `StoredReport.sendTo`, `open`, `review`, `handOverTo`, or `returnToDraft`, the method
   passes its operation and current status to `ReportLifecycleMonitor.before`.
2. The monitor looks up the expected status. A forbidden entry triggers the violation handler
   immediately at `WARN`. The domain method still applies its own guard.
3. Before a successful return, the method passes its resulting status to `afterReturning`. A match
   triggers the validation handler at `DEBUG`. A mismatch triggers the violation handler at `WARN`
   with the expected and actual states.

### Example traces

Sending a draft, opening it, and reviewing it produces these validation messages.

```text
MOP report.lifecycle validated: operation=SEND from=DRAFT to=SENT
MOP report.lifecycle validated: operation=OPEN from=SENT to=OPENED
MOP report.lifecycle validated: operation=REVIEW from=OPENED to=REVIEWED
```

Calling `review` on a draft triggers a warning at entry. A regression that made `sendTo` return with
status `OPENED` would trigger a warning at successful return.

```text
MOP report.lifecycle violation: operation=REVIEW from=DRAFT
MOP report.lifecycle violation: operation=SEND from=DRAFT expected=SENT actual=OPENED
```

## Bonus component: assessment follow-up lifecycle

The backend records answers on the same stored assessment. The monitor observes its status, round
count, and completion flag. See [MDD iteration 7](../mdd/iteration7/).

### Safety property

An answer must enter on an `IN_PROGRESS` assessment. After a successful call, the round count must
increase by exactly one. The resulting status must be `COMPLETED` when the completion flag is true,
or `IN_PROGRESS` otherwise.

| Status on entry | Completion flag | Expected status | Expected rounds      |
| --------------- | --------------- | --------------- | -------------------- |
| `IN_PROGRESS`   | `false`         | `IN_PROGRESS`   | Previous rounds + 1  |
| `IN_PROGRESS`   | `true`          | `COMPLETED`     | Previous rounds + 1  |
| `COMPLETED`     | Either          | Entry violation | No successful answer |

### Observation and verification

1. `StoredAssessment.recordFollowUp` passes the entry state to `AssessmentFollowUpMonitor.before`.
2. The monitor warns if the assessment is already complete and derives the expected next state and
   round count.
3. After a normal return, `afterReturning` compares the actual values with the expected values. A
   match logs at DEBUG; a mismatch logs at WARN.

```text
MOP assessment.followup validated: from=IN_PROGRESS to=COMPLETED rounds=4
MOP assessment.followup violation: operation=RECORD_ANSWER from=COMPLETED
MOP assessment.followup violation: expected=COMPLETED actual=COMPLETED expectedRounds=4 actualRounds=5
```

### Loop termination boundary

The current monitor checks progress and completion consistency. It does not impose a fixed six-round
limit. The prediction service controls question selection and its configurable cap, which defaults
to five questions. The backend uses the returned follow-up state to decide when to complete the
assessment. See the
[prediction service guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/docs)
for that configuration.

## Runtime behavior

Each monitor keeps the entry observation in a short-lived record tied to that method call. The first
observed operation can therefore use the existing state of an entity loaded from the database, and
independent calls keep separate observations.

The monitors log operation names, states, and round counts. A call rejected by an earlier API or
service guard never reaches the observed domain method. A domain call that throws an
input-validation exception produces no successful-return event. A validated event describes the
in-memory transition. The surrounding transaction can still roll back.

The monitors report violations without changing application state. They verify in-memory
transitions, not every condition that can end the cross-service workflow.

## Verification and demonstration

The
[backend monitoring tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/test/java/com/diseaseprediction/monitoring)
check legal and forbidden transitions and incorrect outcomes. The
[backend guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/docs)
own the test command and log configuration. Successful checks log at DEBUG; violations log at WARN.
Domain guards still enforce the operation rules. A monitor does not replace authorization or
persistence checks.

## Recorded AI use

The report records OpenAI Codex for tracing the workflows and implementing the two handwritten
monitors. See the [consolidated disclosure](../ai-use.md).
