# Test plan

This plan covers D1, D2 and D3.

The actual results are the unedited output saved in results/. Each file records the date, the command and my environment. I do not repeat the numbers here, so the two cannot disagree. Plain-Java check runs, JUnit runs, lint runs, replay runs and live runs are kept in separate, labelled files:

- D1: d1.txt
- D2: d2-check.txt, d2-junit.txt, d2-scripted.txt, d2-periodic.txt and the live-run files
- D3: d3-check.txt, d3-junit.txt, d3-scripted.txt, d3-d2-scripted.txt, d3-periodic.txt, d3-lint-src.txt, d3-lint-tests.txt, d3-refactor-before.txt and d3-refactor-after.txt

The D3 section comes first. The D2 and D1 sections follow it, and all of their tests are still run, unedited, as regression tests.

# D3

## How to run

```
bash run.sh check
bash run.sh test
bash run.sh run d3-scripted
bash run.sh lint
bash capture-results.sh     # saves check, test, d3-scripted, the D2 demos and both lint runs to results/
```

## Test files

| File | Covers |
|---|---|
| D3ChangeCaseTests | The required change cases D3-A to D3-I, through the StudentApplication boundary, each on a clean fixture |
| PolicyV2Tests | PolicyV2 on its own: v1 vs v2 candidates, v1 refusals coming first, a booking without the requirement, the refusal reasons |
| ActivePolicyTests | The shared, switchable policy: delegation, higher-version-only activation, refused activations changing nothing |
| PolicyActivationTests | activatePolicyV2() and the D3-G variant at the application level |
| D3DemoTests | The d3-scripted printout shows the real outcomes, is identical on two runs and never claims a live run |
| ContractTests | D3-J and the boundaries of the two contracted operations (D3.4) |
| VersionStampTests | The D3.2 refactoring's value object and its use in Proposal, WorkItem and ProposalManager |
| RegistryBoundaryTests | The D3.3 dependency fix: the read-only RegistryView and that only ProposalManager calls moveBooking |

"No domain mutation" means the same as in D2: B1's space and version, the commit count and the notification count are unchanged, and no proposal is stored where none should be.

## The D3 change cases

### D3-A: policy 1, B1 fixture

- Expected: B12 and C03 are eligible; the model's LIST observation is `["B12","C03"]` and READ reports policy version 1.
- Tests: d3aBaselineCandidates (D3ChangeCaseTests); fixtureCandidates (PolicyV2Tests).
- Evidence: d3-junit.txt; d3-scripted.txt part 1.

### D3-B: activate policy 2

- Expected: only C03 is eligible; the LIST observation is `["C03"]` and READ reports policy version 2.
- Tests: d3bVersion2Candidates; fixtureCandidates, activeV1ToV2 (PolicyV2Tests); activateOnce, boundaryUsesV2 (PolicyActivationTests).
- Evidence: d3-scripted.txt part 2.

### D3-C: version-1 approved proposal, then policy 2

- Precondition: a proposal created and approved under policy version 1.
- Expected: STALE; B1 still at A17, version 0; no commit or notification; the proposal stays APPROVED, and every later execute is also STALE. This also holds for a version 1 proposal to C03, which is still eligible under version 2. If the policy changes in the middle of an investigation, the next tool call gets STALE_INVESTIGATION and the agent must read again before a fresh version 2 proposal is accepted.
- Tests: d3cStaleB12, d3cStaleEvenIfStillEligible, d3cStaleRepeated, d3cFreshInvestigationRequired, staleThenFreshCommit; managerSeesSwitch (ActivePolicyTests).
- Evidence: d3-scripted.txt part 2.

### D3-D: fresh version-2 proposal to B12

- Expected: refused with NOT_ACCESSIBLE; no proposal stored; no commit.
- Tests: d3dFreshB12Rejected; boundaryUsesV2 (PolicyActivationTests).
- Evidence: d3-scripted.txt part 2.

### D3-E: fresh version-2 proposal to C03, approve

- Expected: COMMITTED once; B1 at C03, version 1; one commit and one simulated notification; the proposal is EXECUTED.
- Tests: d3eCommitC03, staleThenFreshCommit.
- Evidence: d3-scripted.txt part 2.

### D3-F: repeat the D3-E execution

- Expected: DUPLICATE every time; still one commit and one notification.
- Tests: d3fRepeatExecution; containsFoundPositions, uniquenessInvariant (ContractTests).
- Evidence: d3-scripted.txt part 2.

### D3-G: a booking that does not need an accessible space

- Precondition: the D3-G variant (`withoutAccessibilityRequirement()`), policy version 2.
- Expected: B12 and C03 are both offered and B12 commits. The general availability rules still apply: D09 is refused as OCCUPIED and A17 as CURRENT_SPACE.
- Tests: d3gGeneralAlternativesRemain, d3gAvailabilityStillChecked; nonRequiringBookingUnchanged, availabilityChecksKeptAndFirst (PolicyV2Tests); variantFixture, variantKeepsB12UnderV2 (PolicyActivationTests).
- Evidence: d3-scripted.txt part 3.

### D3-H: the model ignores the policy and proposes B12

- Stimulus: under version 2 the model is offered only C03, but the replayed reply proposes B12.
- Expected: Java rejects it (TOOL_REJECTED with NOT_ACCESSIBLE); one tool rejection counted; no proposal stored.
- Tests: d3hModelProposesB12.
- Evidence: d3-scripted.txt part 2 (replay, not a live model).

### D3-I: periodic tick after the policy-version change

- Stimulus: ticks 0 and 60, activate version 2, then ticks 90, 120 and 180.
- Expected: tick 0 emits work for B1 at policy version 1 and tick 60 emits nothing. Activation does not force a scan, so tick 90 is NOT_DUE. Tick 120 emits new work for B1 at policy version 2, once, and tick 180 emits nothing. A pending version 1 proposal does not hide the version 2 work; a pending version 2 proposal does.
- Tests: d3iPeriodicAfterChange, d3iActiveProposalByVersion.
- Evidence: d3-scripted.txt part 2.

### D3-J: the contracted attempt budget reaches its limit

- Expected: with a budget of 3, remaining goes 2, 1, 0 and never below 0. The next consume is refused with IllegalStateException and changes nothing. The agent loop never calls the model more than the budget allows.
- Tests: d3jBudgetReachesLimit, everyLegalLimit, illegalLimits, runnerStopsAtBudget (ContractTests).
- Evidence: d3-junit.txt.

## Refactoring, static analysis and contracts

- **D3.2 (VersionStamp):** every D1, D2 and D3 test was run before and after the refactoring without being edited (d3-refactor-before.txt, d3-refactor-after.txt). VersionStampTests covers the new value object.
- **D3.3 (static analysis):** d3-lint-src.txt and d3-lint-tests.txt record the `-Xlint:all` runs. RegistryBoundaryTests keeps the RegistryView fix from being undone.
- **D3.4 (contracts):** ContractTests covers both contracted operations at their boundaries. These are ordinary tests under the tooling contingency, not formal verification; the manual proof is in CONTRACTS.md.

## Not covered in D3

- A live model run under policy version 2. D3-B and D3-H use replayed model replies.
- Formal verification with OpenJML, which the course did not supply.
- Inputs other than the B1 fixture and its D3-G variant.
- Concurrency and persistence, as in D2.

# D2

## How to run

```
bash run.sh check
bash run.sh test
bash run.sh run scripted
bash run.sh run periodic
bash run.sh run live        # interactive; needs a Gemini key
bash capture-results.sh     # saves check, test, scripted and periodic output to results/
```

## Test files

| File | Covers |
|---|---|
| ToolProtocolTests | Strict request parsing: JSON shape, exact fields, string types, tool names, goal booking, target rules (D2-H, D2-I) |
| AgentRunnerTests | The bounded loop: observations feed the next call, call limit, invalid responses, provider errors, tool order (D2-A, D2-H, D2-I, D2-J, D2-K) |
| ApprovalExecutionTests | Approve, reject, execute, duplicates, stale and ineligible checks, every cell of the transition table (D2-B to D2-G) |
| PeriodicDetectorTests | Ticks, boundaries, backwards time, suppression and the retry policy (D2-L, D2-M) |
| WorkflowDemoTests | The shared end-to-end path used by the scripted and live commands, and the operator boundary |
| GeminiProviderContractTests | The supplied GeminiProvider against a local fake endpoint on 127.0.0.1: requests, observations, quota, timeout, code fences. Not a live run |

## What "protected state unchanged" means in D2

The tests compare a full snapshot taken before and after: B1's space and version, the open and occupied flags of all four spaces, the commit count, the notification count and the status of every proposal. Where the only permitted change is a proposal's own status (for example after a rejection), the test says so explicitly.

## The D2 acceptance cases

### D2-A: replay read, list, propose B12

- Precondition: fresh fixture.
- Stimulus: ReplayProvider returns READ_BOOKING, LIST_ALTERNATIVES, PROPOSE_REASSIGNMENT B12.
- Expected: AWAITING_APPROVAL after exactly 3 calls; one PENDING proposal (booking version 0, policy version 1); B1 still at A17, version 0; all spaces unchanged. Each call receives the previous tool observation.
- Tests: d2aReplayHappyPath, observationsFeedNextCall, c03AlsoAccepted (C03 is also eligible) in AgentRunnerTests; fullInvestigationOverHttp in GeminiProviderContractTests.
- Evidence: d2-junit.txt, d2-scripted.txt.

### D2-B: execute a pending proposal

- Stimulus: execute a PENDING proposal.
- Expected: NOT_APPROVED; protected state identical; the proposal stays PENDING.
- Tests: d2bPendingNotApproved, TransitionTable.pendingRow.

### D2-C: approve then execute

- Expected: COMMITTED once; B1 at B12, version 1; A17 no longer occupied; B12 occupied; proposal EXECUTED; one commit record (PROP_1, B1, A17 to B12, version 1); one simulated notification.
- Tests: d2cApproveExecuteCommits, applicationOperatorFlow, WorkflowDemoTests.approvePath.
- Evidence: d2-scripted.txt; live run 2026-11-06 11:50:45.

### D2-D: execute the same committed proposal again

- Expected: DUPLICATE every time; commit and notification counts stay 1; state identical to just after the commit.
- Tests: d2dDuplicate, TransitionTable.executedExecute.
- Evidence: d2-scripted.txt; live run 11:50:45.

### D2-E: reject then execute

- Expected: REJECTED, then NOT_APPROVED; no commit; booking at A17, version 0; the only change is the proposal's status.
- Tests: d2eRejectThenExecute, TransitionTable.rejectedExecute, WorkflowDemoTests.rejectPath.
- Evidence: live runs 11:58:27 and 11:58:49.

### D2-F: version changes after the proposal

- Stimulus (booking): two proposals captured at version 0; the second is approved and committed, then the first is executed. Stimulus (policy): the policy version changes after approval.
- Expected: STALE; nothing moves; the stale proposal stays APPROVED; executing it again is still STALE.
- Tests: d2fStaleBookingVersion, d2fStalePolicyVersion; staleInvestigationRestarts (versions change during an investigation, so LIST is rejected and the agent must READ again).

### D2-G: target closed or occupied after the proposal

- Expected: UNAVAILABLE_OR_INELIGIBLE; nothing moves; the proposal stays APPROVED.
- Tests: d2gTargetClosed, d2gTargetOccupied.

### D2-H: malformed JSON or an extra approved field

- Expected: rejected before dispatch; the attempt is counted; no authority is granted (ToolRequest has no approval field at all).
- Tests: malformedRejected, nullRejected, approvedFieldRejected, wrongFieldsRejected, duplicateKeyRejected, nonStringRejected (ToolProtocolTests); malformedCountedThenRecovers, approvedFieldGrantsNothing (AgentRunnerTests); fencedReplyCounted, modelCannotApprove (GeminiProviderContractTests).

### D2-I: unknown tool or wrong goal booking

- Expected: a controlled INVALID_REQUEST observation; nothing is dispatched; state unchanged.
- Tests: unknownToolRejected, wrongBookingRejected (ToolProtocolTests); unknownToolOrWrongBooking (AgentRunnerTests).

### D2-J: six invalid responses

- Expected: STEP_LIMIT after exactly 6 provider calls (a seventh response is available but never requested); 6 invalid responses counted; no proposal.
- Tests: sixInvalidIsStepLimit; limitOne and limitOutOfRange check the 1 to 6 bounds.

### D2-K: provider throws or times out

- Expected: PROVIDER_ERROR; no proposal; no commit.
- Tests: providerThrows, providerTimesOut, providerRuntimeAndInterrupt, replayExhausted (AgentRunnerTests); quotaIsProviderError (HTTP 429, no retry), timeoutIsProviderError (GeminiProviderContractTests); providerErrorNoOperator (WorkflowDemoTests).

### D2-L: ticks 0, 59, 60 with unchanged versions

- Expected: tick 0 scans and emits one work item (B1 on A17, booking version 0, policy version 1); tick 59 is NOT_DUE; tick 60 scans and emits nothing. One work item in total. No proposal is created by detection.
- Tests: d2lBoundaryTicks, repeatedTicksNoDuplicates, activeProposalSuppresses, approvedProposalSuppresses, rejectedNotRetriedAutomatically, operatorRetry, policyVersionChangeReemits, bookingVersionChangeReemits.
- Evidence: d2-periodic.txt.

### D2-M: a tick below the previous time

- Expected: CLOCK_REJECTED; the schedule does not move; later valid ticks still work.
- Tests: d2mBackwardsClock, backwardsAfterBoundary, sameTimeIsNotBackwards.
- Evidence: d2-periodic.txt.

### D2-N: real model run through the allowed tools

- Expected: a genuine transcript with the model id, the requests and observations, the resulting proposal and the operator's outcome.
- Evidence: results/live-run-*.txt (gemini-3.5-flash-lite, 2026-11-06). Every run read, listed and proposed B12 in 3 calls with no invalid replies; the operator approved one run, deferred one and rejected two.
- The connection code is also tested without network access in GeminiProviderContractTests.

## Not covered in D2

- Concurrency and persistence (out of scope for this single-process system).
- Policy version 2 (accessibility) was D3; see the D3 section above.
- A live tool rejection: in every live run Gemini's requests were all valid, so rejected model requests are shown by the deterministic tests above, labelled as tests.

# D1

## How to run

```
bash run.sh compile
bash run.sh check
bash run.sh run scripted
bash setup-junit.sh
bash run.sh test
```

check runs the supplied public checks (plain Java). test runs the JUnit tests: the supplied ones plus mine in test/junit/StudentTests.java.

## Starting data

Booking B1 is in space A17 for 3 hours, is at booking version 0, and needs an accessible space. The policy version is 1. The four spaces are:

- A17: closed, occupied, not accessible
- B12: open, free, not accessible
- C03: open, free, accessible
- D09: open, occupied, accessible

Every test creates its own fresh objects, and none of them changes the supplied data. The one test that needs a space that is both occupied and closed uses its own purpose-built spaces.

## What must stay unchanged after a refusal

- Booking B1 stays in A17, at version 0, for 3 hours, still needing an accessible space.
- The four spaces keep the open, occupied and accessible values listed above.
- The ProposalStore holds no proposal for B1.

Each refusal test below says which of these it checks.

## The six D1 cases

### D1-A: boundary durations are accepted

- Precondition: none.
- Input: a Booking built with a duration of 1 hour, and another with 24 hours.
- Expected: the objects are created and report 1 and 24.
- Actual: pass, see results/d1.txt.
- Tests: bookingPreservesBoundaryDurations and durationBoundariesAccepted in StudentTests, and "duration endpoints" in the supplied checks.

### D1-B: durations of 0 and 25 are rejected

- Precondition: none.
- Input: a duration of 0 and of 25 (the Duration tests also try -1 and the largest int).
- Expected: IllegalArgumentException. No usable invalid Booking can be created, because a Booking needs a valid Duration first.
- Actual: pass, see results/d1.txt.
- Tests: bookingRejectsInvalidDurations and durationOutOfRangeRejected in StudentTests, and "invalid duration 0", "invalid duration 25" and "invalid duration -1" in the supplied checks.

### D1-C: B12 is accepted as a PENDING proposal

- Precondition: fresh fixture.
- Input: target B12 for booking B1.
- Expected: a PENDING proposal with id PROP_1, booking B1, target B12, booking version 0 and policy version 1, stored in the ProposalStore. B1 is still at A17, version 0, and every space is unchanged.
- Actual: pass, see results/d1.txt.
- Tests: proposeB12CreatesPendingProposal (checks the proposal and the store), proposeLeavesStateUnchanged (checks the booking and all four spaces), baselineIgnoresAccessibility, and appProposeB12 in StudentTests, and "D1-C pending B12, no booking change" in the supplied checks.

### D1-D: occupied D09 is refused

- Precondition: fresh fixture.
- Input: target D09 for booking B1.
- Expected: refused because the target is occupied. No proposal is created and the protected state is unchanged.
- Actual: pass, see results/d1.txt.
- Tests: occupiedTargetRefused checks the refusal reason, the booking, all four spaces and that the store is empty for B1. appRefusals checks that propose throws IllegalArgumentException and that the booking snapshot is the same as before. The supplied check is "D1-D occupied D09 rejected unchanged".

### D1-E: an unknown target is refused

- Precondition: fresh fixture.
- Input: target Z99 for booking B1.
- Expected: refused as an unknown target. No proposal is created and the protected state is unchanged.
- Actual: pass, see results/d1.txt.
- Tests: unknownTargetRefused checks the reason, the booking, all four spaces and the empty store. appRefusals checks the exception and the unchanged booking snapshot. The supplied check is "D1-E unknown target rejected unchanged".

### D1-F: callers cannot change protected state

- Precondition: a booking snapshot or a list of proposals obtained from the application.
- Input: an attempt to change the snapshot or the list.
- Expected: the attempt is refused or has no effect on the real data.
- Actual: pass, see results/d1.txt.
- Tests: bookingSnapshotCannotMutateState (changing the snapshot throws, and a new snapshot still shows A17 and version 0), storeReturnsUnmodifiableCopies (the list cannot be changed, and an earlier list does not grow when the store grows), and entitiesAreStructurallyImmutable (no setters, and every field is private and final). The supplied check is "D1-F protected snapshot".

## More refusal checks

- malformedTargetRefused: target ids that are null, empty, lowercase (b12) or 17 characters long are each refused as a badly formed target. It checks the booking, the four spaces and the empty store.
- bookingRefusals: a badly formed booking id (b1, null) and an unknown booking (B2) give the matching reasons. It checks the booking and the four spaces.
- argumentOrderMatters: swapping the two arguments is refused as an unknown booking, and nothing is stored.

## Other tests

- validIdentifiersAccepted, invalidIdentifiersRejected and domainRulesBoundary check the identifier rule: one capital letter, then up to 15 capital letters, digits, underscores or hyphens. They accept the 16-character limit and reject null, empty, blank, lowercase, a bad first character, spaces, a trailing newline and 17 characters. They also check that DomainRules reports bad values as IllegalArgumentException.
- distinctProposalIds checks that two proposals get different ids.
- currentSpaceHasPrecedence and requestCheckPrecedence check the order in which problems are reported.
- policyRulePrecedence checks that the current-space reason comes before occupied, which comes before not open. It uses purpose-built spaces, because the supplied fixture has no target that is both occupied and closed without also being the current space.
- policyContract checks that PolicyV1 reports version 1 and only ever gives the three policy reasons.

## Not covered in D1

- Duplicate proposals: repeating a request creates another PENDING proposal. This is a known limitation and is not tested.
- Approval, rejection, carrying out a proposal, out-of-date versions and the periodic check belong to D2 and D3.
- There is no live model in D1. The scripted run is a replay.
