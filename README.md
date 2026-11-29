# ParkOps: D3 (controlled evolution and contracts)

EECS 3311 B, Fall 2026. Individual project.
Student: Michael Wiszniewski
Student Number: 220 179 131

## What the system does

ParkOps is a supervised agent for one parking problem: booking B1 is on space A17, which has closed, and it needs a new space. The workflow is the one from D2:

1. **Detect.** `tick(time)` finds bookings on closed spaces (B1 on A17) and emits a work item. It only detects.
2. **Investigate.** `run()` asks the model for one tool request at a time. Java validates each request, runs the tool and sends the result back to the model as the next message. At most 6 model calls.
3. **Stop at PENDING.** A valid proposal is stored as PENDING. Nothing moves.
4. **Operator decision.** A separate human action approves, rejects or defers the proposal. The model can never approve.
5. **Execute with fresh checks.** Execution rechecks the proposal, the booking and policy versions and the target, then commits once. Repeating it is a DUPLICATE.

All data is synthetic. Notifications are simulated records; nothing is sent.

## What D3 adds

- **Policy version 2.** When a booking needs an accessible space, the target must also be accessible, on top of being open, free and not the current space. For B1 that leaves only C03; B12 is refused as NOT_ACCESSIBLE. `PolicyV2` runs all of `PolicyV1`'s checks first, so the availability rules stay in one place.
- **Switching policies at runtime.** One shared `ActivePolicy` is used by proposing, executing, investigating and detecting. `activatePolicyV2()` switches all of them at once and only allows a higher version. A proposal made under version 1 is STALE under version 2 and never executes; a fresh investigation and proposal are needed.
- **Refactoring (D3.2).** The booking/policy version pair is now one `VersionStamp` value instead of two loose ints compared in four places.
- **Static analysis (D3.3).** `-Xlint:all` over src/ and both test folders gives no warnings. A manual review found that the model-driven `InvestigationSession` and `PeriodicDetector` held the full mutable registry; they now get a read-only `RegistryView`.
- **Contracts (D3.4).** JML contracts on `AttemptBudget.consume()` and `CommitLog.contains()`, with a class invariant and a loop invariant and variant. No OpenJML environment was supplied, so CONTRACTS.md has the manual proof and test/junit/ContractTests.java has the boundary tests. No verifier was run.

## What you need

- JDK 21. I developed and ran this with OpenJDK 21.0.12.1 on macOS (Apple silicon).
- Bash (macOS, Linux, or Git Bash on Windows). The starter also provides run.ps1 and setup-junit.ps1 for PowerShell.
- Internet access once, for setup-junit.sh, which downloads the pinned JUnit 6.0.3 jar and checks its checksum.
- For live mode only: your own Gemini API key from Google AI Studio (free tier). No paid account is needed.

## How to run it

From the project root (the folder that contains run.sh):

```
bash run.sh compile
bash run.sh check
bash setup-junit.sh          # once
bash run.sh test
bash run.sh run d3-scripted  # D3 policy-version-2 demonstration
bash run.sh run scripted     # D2 replay workflow
bash run.sh run periodic     # periodic detection trace
bash run.sh run live         # live Gemini workflow (interactive, policy version 1)
bash run.sh lint             # compile src/ with -Xlint:all
```

| Command | What it does |
|---|---|
| `run.sh check` | The course's supplied public checks. Plain Java, not JUnit. |
| `run.sh test` | All JUnit tests: the supplied ones and mine in test/junit/. |
| `run.sh run d3-scripted` | The prepared D3 demonstration in three parts, each on a clean fixture: the version 1 candidates; switching to version 2, with the old approved proposal going STALE, the periodic check emitting new work for version 2, the model being offered only C03 and having B12 refused, and a fresh proposal committing once; and a booking that doesn't need accessibility still moving to B12. Model replies come from the ReplayProvider and operator decisions are scripted, so it is labelled REPLAY and is not a live model. |
| `run.sh run scripted` | The D2 demonstration with the ReplayProvider, labelled REPLAY. The operator decision is scripted (APPROVE). |
| `run.sh run periodic` | Ticks 0, 59, 60, a backwards tick, 119 and 120 with controlled time. No waiting and no model call. |
| `run.sh run live` | The D2 workflow with Gemini. See below. |
| `run.sh run agent-scripted` | The replay agent loop only, stopping at the pending proposal. |
| `run.sh run d1-scripted` | The original D1 demonstration. |
| `run.sh run` | Prints the raw fixture data. |
| `run.sh lint` | Compiles src/ with `-Xlint:all` and prints any warnings. |

To capture all the non-interactive D3 evidence into results/ at once: `bash capture-results.sh`. It also lints the JUnit tests, which `run.sh test` compiles without `-Xlint`.

### Live mode

Run `bash run.sh run live` directly in a terminal. Do not pipe or redirect it, because the supplied helper reads the key at a hidden prompt.

- Paste your Gemini API key at the prompt. If `GEMINI_API_KEY` is set in the environment, that value is used instead. The key is never printed or saved.
- The model defaults to `gemini-3.5-flash-lite`. `GEMINI_MODEL` overrides it.
- If the model's investigation ends with a pending proposal, the terminal asks the operator: `a` (approve), `r` (reject) or `d` (defer). Live mode never commits without this separate answer.
- The transcript, including the model id, date and environment, is saved to `results/live-run-<date>-<time>.txt`.
- Live mode starts under policy version 1, as in D2. There is no live run under version 2; D3's version 2 behaviour is shown with replay and tests.

## Outcome names

The brief lets me choose Java names; this is the mapping.

| Brief | My Java name | Where |
|---|---|---|
| NOT_APPROVED, STALE, UNAVAILABLE_OR_INELIGIBLE, COMMITTED, DUPLICATE | the same names | `ExecutionOutcome`, returned by `execute(id)` |
| (proposal identity check) | UNKNOWN_PROPOSAL | `ExecutionOutcome` and `DecisionOutcome` |
| approval / rejection | APPROVED, REJECTED; refused as NOT_PENDING | `DecisionOutcome`, returned by `approve(id)` / `reject(id)` |
| AWAITING_APPROVAL, NO_ACTION, STEP_LIMIT, PROVIDER_ERROR | the same names | `RunStatus` in `RunResult`, returned by `runAgent(...)` |
| request rejected (malformed, extra field, unknown tool, wrong booking) | INVALID_REQUEST observation with a `ProtocolError` | `ToolRequestParser` |
| controlled tool rejection (order, stale, ineligible target) | TOOL_REJECTED observation | `InvestigationSession` |
| clock rejection | CLOCK_REJECTED | `TickResult.Status`, returned by `tick(time)` |
| accessible-space rule (D3) | NOT_ACCESSIBLE | `RefusalReason`, given by `PolicyV2` |

Proposal statuses are exactly PENDING, APPROVED, REJECTED and EXECUTED (`ProposalStatus`).

## Supported scenarios

- **The supplied fixture:** booking B1 at closed space A17 (3 hours, version 0, needs an accessible space) and spaces A17, B12, C03 and D09.
  - Policy version 1: the target must differ from the current space and be open and not occupied. B12 and C03 are both eligible.
  - Policy version 2: the same rules plus accessibility. Only C03 is eligible for B1.
- **The D3-G variant:** the same fixture, but B1 does not need an accessible space (`StudentApplication.withoutAccessibilityRequirement()`). Under version 2, B12 and C03 are both still eligible. The supplied fixture data itself is never changed.

## Known limitations

- Single process, sequential and in memory. Nothing is saved between runs, and the checks are not safe under concurrent use.
- Everything is in Java's default package, so access modifiers cannot hide `ProposalStore.replace` or `ParkingRegistry.moveBooking`. Protection comes from which classes hold which references (`InvestigationSession` and `PeriodicDetector` only get the read-only `RegistryView`) and from tests. A cast back to `ParkingRegistry` would still compile; RegistryBoundaryTests would catch it.
- `InvestigationSession` still holds the full `ProposalManager`, whose `approve()` and `execute()` are public. The model cannot request them (there is no approval tool), and the tests show the session only ever proposes, but the compiler does not prevent the class from calling them.
- No live model run under policy version 2. The version 2 model behaviour (D3-B, D3-H) is shown with replay only.
- The contracts were not checked by a verifier. OpenJML was not supplied, so they are argued by hand in CONTRACTS.md and exercised by boundary tests.
- Responses wrapped in markdown code fences are rejected rather than cleaned up, so a model that adds fences uses up an attempt.
- After a failed or rejected attempt, the periodic check does not retry the same booking and policy versions automatically. An operator retry or a version change is needed.
- A STALE proposal can never succeed later, because booking and policy versions only increase. An UNAVAILABLE_OR_INELIGIBLE one may succeed if the target becomes available again.
- Calling `propose` directly (the D1 path) twice still creates two PENDING proposals. The periodic check avoids emitting duplicate automatic work.
- The live run depends on Google's service and free-tier quota. A failure there is reported as PROVIDER_ERROR and commits nothing.

## Starter and supplied files I reused

Unchanged:

- In src/: ChatMessage, Fixture, MiniJson, ModelProvider, OllamaProvider (kept but unused; the live route uses Gemini), ProposalView, ReplayProvider.
- From the D2 Gemini Connection Pack (supplied EECS 3311 infrastructure): src/GeminiProvider.java and src/GeminiCredentials.java, unchanged.
- Scripts: run.sh, run.ps1, setup-junit.sh, setup-junit.ps1.
- Supplied tests: test/plain/InfrastructureChecks.java, test/plain/PublicChecks.java, test/junit/InfrastructureTest.java, test/junit/SuppliedChecksTest.java.
- Data and notes: data/scenario.json, data/replay.jsonl, START_HERE.md, STARTER_PROVENANCE.md.

Changed: DomainRules (D1), StudentApplication, Main, and test/junit/StudentTests.java (D1).

Everything else in src/ and test/junit/ was written for D1, D2 or D3; CHANGELOG.md lists it. DESIGN.pdf explains the design, TEST_PLAN.md maps every acceptance case to its tests, CONTRACTS.md has the D3.4 specifications and manual proof, and AI_USE.md lists the AI help I used.
