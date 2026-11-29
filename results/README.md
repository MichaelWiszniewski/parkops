# Evidence

Every file here is unedited command output from my own machine, with the date, environment and command.
Replay and live runs are kept separate and labelled; a plain-Java check run is not a JUnit run.

| File | What it is | How it was produced |
|---|---|---|
| d1.txt | D1 evidence (compile, check, scripted, JUnit) | by hand for D1, 9 Oct 2026 |
| d2-check.txt | Supplied public checks (plain Java, not JUnit) | `bash capture-results.sh` |
| d2-junit.txt | Full JUnit Jupiter 6.0.3 run (supplied tests and mine) | `bash capture-results.sh` |
| d2-scripted.txt | D2 workflow with the ReplayProvider and a scripted operator. REPLAY, not a live model | `bash capture-results.sh` |
| d2-periodic.txt | Periodic trace: ticks 0, 59, 60, a backwards tick, 119, 120 | `bash capture-results.sh` |
| d3-check.txt | D3: supplied public checks (plain Java, not JUnit) | `bash capture-results.sh` |
| d3-junit.txt | D3: full JUnit Jupiter 6.0.3 run, including every D1 and D2 test | `bash capture-results.sh` |
| d3-scripted.txt | D3 policy-version-2 demonstration. REPLAY model and scripted operator, not a live model | `bash capture-results.sh` |
| d3-d2-scripted.txt, d3-periodic.txt | The D2 demonstrations re-run on the D3 code (regression) | `bash capture-results.sh` |
| d3-lint-src.txt, d3-lint-tests.txt | `-Xlint:all` over src/, and over test/plain and test/junit (D3.3) | `bash capture-results.sh` |
| d3-refactor-before.txt, d3-refactor-after.txt | `bash run.sh test` just before and just after the VersionStamp refactoring (D3.2) | by hand, as recorded in each file |
| live-run-*.txt | LIVE Gemini runs (gemini-3.5-flash-lite) with a human operator decision; no key included | `bash run.sh run live` |

There is no live run under policy version 2; the D3 model behaviour is shown with replay only.

Live runs kept (none deleted or edited), all on 2026-11-06, and 2026-11-08 Toronto time:
11:50:45 approve (COMMITTED, then DUPLICATE); 11:57:54 defer (left PENDING); 11:58:27 and 11:58:49 reject (NOT_APPROVED, booking unchanged). 2026-11-08: 14:11:43 and 14:12:22 approve (COMMITTED, then DUPLICATE); 14:11:56 and 14:12:31 reject (NOT_APPROVED); 14:12:12 defer (left PENDING); 14:12:39 PROVIDER_ERROR on call 3 (no proposal, nothing committed; cause not recorded).
