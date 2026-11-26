# Round 2 · Stage 5: Initial Zoom Out Review

**Target:** `docs/designs/lunit_bdd.md` (lines 1–1951, revised after round 1)
**GoldfishContext:** `concepts_brief.md`, `LUnit-BDD Design Document.md`, `consolidated_review_report.md` (round 1). All URLs were left out.

| Reviewer | Status | Result |
| --- | --- | --- |
| `egm-zoom-out` (standard `zoom-out-standard`) | completed | 0 Blocker, 4 Major, 9 Nit |
| `egm-inventive-catalyst` (Mode: REVIEW) | completed | 1 Major, 3 Nit |

## Round-1 items: status (zoom-out)

| Round-1 item | Status |
| --- | --- |
| Z1/E2 traceability | Implemented as the author chose; it introduces new problems (Z2-M1, I2-1) |
| Z2/E3 renderer split | Done; side effect on the G-engine rationale (Z2-N1) |
| Z3/E1 per-feature classes | Kept by the author; the promised Check errors were added; one gap (Z2-N6) |
| Z4/E4 option C hooks | Resolved |
| Z5/E5 versioning | Mostly resolved; some redundancy left (Z2-N2) |
| Z6/Z7 hierarchy scan, parse cache | Resolved (NG11) |
| Z8 single result write | Not adopted; the reason is not stated (Z2-N5) |
| Z9, Z10, Z11, Z12 | Resolved |

## Part A: Zoom Out

### Z2-M1. Committed `traceability.md` gets merge conflicts QA cannot resolve, and `main` can go stale — Major
- **Scope:** G4; G9 Gate 1; CUJ 1; Component 11; Component 14 step 6; DEC-12; C9.
- **Problem:** the matrix carries line numbers, so concurrent QA pull requests conflict on it. GitHub does not run `pull_request` workflows on a pull request with merge conflicts, so neither CI nor QA can regenerate the file. Even a clean text merge can leave `main` different from a regenerated matrix, and pushes to `main` never commit the file back, so G9's "current on `main`" condition cannot be restored.
- **Options to choose from:**
  - (a) Also commit back on push to `main`, and tell QA to take `main`'s version on a conflict.
  - (b) Require branches to be up to date before merging.
  - (c) Drop line numbers from the matrix.
  - Otherwise, revisit CI-only output.
- *This escalates the consequences of E2.*

### Z2-M2. The CI workflow breaks on fork pull requests — Major
- **Scope:** F91; Component 14; NG12.
- **Problem:** `ref: ${{ github.head_ref }}` cannot be checked out from a fork. Fork tokens are read-only, so `checks: write` fails and the JUnit publish steps fail with it. As written, fork pull requests get no CI result at all, which contradicts NG12.
- **Recommendation:** check out the head SHA from the head repository. For forks, skip publishing check runs and write to the job summary only, or split with `workflow_run`.

### Z2-M3. No CI template for adopters, so the Gate 1 path is unspecified — Major
- **Scope:** F91; F78; Component 14; G9.
- **Problem:** `labview.yml` builds the engine from source and copies the DLL into `source/Engine/<version>/`. An adopter has neither folder, has to install LUnit-BDD from LVPM, and keeps its project somewhere other than the repository root.
- **Recommendation:** add a separate adopter template, for example `templates/labview-adopter.yml`, with the project root as a parameter. Use it for the example project in framework CI so it stays tested.

### Z2-M4. The code-page loss check is a fragile G heuristic in the wrong layer — Major
- **Scope:** Component 1 encoding; Component 12 table; F73 `Check Code Page.vi`.
- **Problem:** G cannot decode UTF-8 to compare characters, and legitimate `?` characters make the comparison ambiguous.
- **Recommendation:** the engine knows exactly when an encoding fallback happens. Return a lossy-text warning per line in the Feature Plan, and delete `Check Code Page.vi`.

### Nits
| # | Finding | Recommendation |
| --- | --- | --- |
| Z2-N1 | After the renderer split, a G engine alone no longer removes .NET | State in G8 that leaving .NET needs a G engine and a G renderer |
| Z2-N2 | The version compare happens twice (core and DotNet `Engine Info.vi`); `loadedFrom` repeats `Engine Path.vi` | Keep one runtime compare, in the core |
| Z2-N3 | Plan Feature fields are listed in both Component 1 and the wire-contract table | Describe the plan at a high level in Component 1 and refer to the table |
| Z2-N4 | One LUnit assertion per step causes the long-assertion-list risk | Use one assertion per scenario, which removes the risk row and narrows S2 |
| Z2-N5 | The per-scenario JUnit rewrite is kept next to the run log without a stated reason | Write once, or give the reason in one sentence |
| Z2-N6 | A configuration error also triggers "feature without a result file" | Write a minimal suite-level error file, or have Check Results read the run log first; consider a `--results` mode instead of a second VI |
| Z2-N7 | Check has its own `--tags`, so Check and the runner can disagree; `LUNITBDD_TAGS` has no CUJ; there are still two ini lookup rules | Check uses the runner's precedence; drop `--tags`; one lookup rule |
| Z2-N8 | Check loads every feature class to read one project-wide registry | Build the registry once, from the first paired class |
| Z2-N9 | The JUnit format depends on whether one XSD allows testcase properties | Validate against the real consumer; use the XSD only as a guard, or drop F54 |
| Z2-N10 | `engine.yml` duplicates the `engine` job in `labview.yml` | Drop it, or limit it to pushes outside pull requests |

## Part B: Inventive Catalyst

No false compromise in the core architecture. The reviewer did not reopen E1–E7 or DEC-1–DEC-24.

### I2-1. Commit-back turns a rare gap into a re-run on nearly every QA pull request — Major
- **Scope:** G4; CUJ 1; Component 11; Component 14 steps 6–7 and the cost estimate; the `traceability.md` format; the bot-commit risk row.
- **Problem:**
  - Line numbers mean almost every feature edit changes the matrix. Each bot commit forces a manual full re-run of about 21 minutes when checks are required, and this is missing from the cost estimate.
  - Each bot commit makes QA's local branch diverge.
  - A non-fast-forward `git push` turns a passing run red under `always()`.
  - Two overlapping runs both try to commit back.
- **Resolution (each part optional):**
  1. Drop `Line` from the committed matrix. Keep line numbers in the JUnit attributes and the job-summary copy.
  2. Assert that the bot commit's diff is exactly `traceability.md`, then copy the required check statuses onto the bot commit through the API (`statuses: write`). No second run. S5 verifies that branch protection accepts these statuses.
  3. `concurrency: lunitbdd-${{ github.head_ref }}` with `cancel-in-progress`; on a non-fast-forward rejection, skip the push with a notice instead of failing.
- **Cost:**
  - a less precise committed matrix;
  - the status copy is a trust claim that is only valid while the diff check holds;
  - cancelled runs lose partial results;
  - the matrix can be one push stale.
- *This is a new argument relative to round 1: under commit-back, line numbers set how often the gap occurs.*

### I2-2. A hung step costs the full 90-minute timeout — Nit
`run-in-container.ps1` watches the modification time of `lunitbdd-run.log`. After `LUNITBDD_STALL_MINUTES` (default 15) with no new line, it kills LabVIEW, writes the last log line to the job summary, and exits non-zero. Costs: false kills of long steps, and container state after the kill.

### I2-3. The XSD choice can downgrade the G4 extension point — Nit
Keep testcase properties unconditionally. Vendor a locally extended XSD, and add a consumer test that publishes the golden JUnit file through `mikepenz/action-junit-report`.

### I2-4. The engine build runs before the 16-minute pull — Nit
Start `docker pull` in the background, then build the DLL on the same host, or drop the `needs:` gate. This affects the framework repository only.

## Overlaps

- **Z2-M1 and I2-1** both concern the E2 commit-back. Both suggest dropping line numbers (Z2-M1 option c, I2-1 part 1). Z2-M1 adds a commit-back on `main`. I2-1 adds status copying and concurrency.
- **Z2-N9 and I2-3** agree that the real consumer, not one XSD, defines the JUnit format.
- **Z2-N10 and I2-4** both touch the CI job layout.
