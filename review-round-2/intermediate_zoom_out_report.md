# Round 2, Stage 8: Intermediate Zoom Out Review (remedy audit)

**Target:** `docs/designs/lunit_bdd.md` (lines 1–1951), together with the round-2 reports from Stages 5–7 and the round-1 consolidated report (E1–E7)
**Reviewer:** `egm-zoom-out` (standard `zoom-out-standard`): completed. Result: 1 Blocker, 3 Major, 3 Nit.

The reviewer had no web access, so every GitHub behavior this review relies on is unverified and is assigned to spike S5.

## R1. Commit-back cluster (Z2-M1, I2-1, K2-1, K2-2, C2-6): a minimal fix exists inside E2 (Blocker)

Five real problems:

1. The bot commit gets no checks, and re-running the workflow does not fix that.
2. Concurrent pull requests conflict on the matrix.
3. Line numbers make the matrix change on almost every edit.
4. Overlapping runs and newer pushes race each other.
5. `main` can drift from the regenerated matrix.

Verdict on each proposed remedy:

| Remedy | Verdict | Reason |
| --- | --- | --- |
| `merge=ours` in `.gitattributes` | Reject | Not a built-in merge driver. GitHub ignores repository-defined drivers, so it would not stop the conflict that blocks the run. |
| Fetch, regenerate, retry the push | Reject | Regenerating needs LabVIEW, and the container has already exited. It would also commit a matrix for a head that was never tested. |
| Commit-back on push to `main` | Reject | The author rejected this (C9). It adds a second writer, and a protected `main` usually refuses the token. |
| Copy all statuses with a diff assertion | Simplify | One status is enough, and a fast-forward push from the tested SHA makes the assertion unnecessary. |
| Re-publish the results on the bot SHA | Keep, smaller | The checks tab shows only head-commit checks. |
| Empty commit, or close and reopen | Fallback only | About 20 minutes and a manual action each time. |
| `concurrency` with `cancel-in-progress` | Optional | Saves minutes; correctness does not depend on it. |
| Skip the push on non-fast-forward, with a notice | Keep | The newer push already started a run that regenerates the matrix. |
| Drop `Line` from the committed matrix | Keep | A format detail, not an E decision. It removes most churn and most conflicts. |
| Require branches to be up to date | Author's option | A repository setting. It guarantees `main` is current, at the cost of extra runs. |

**Minimal fix inside E2:**

1. Check out `pull_request.head.sha` from the head repository. Push fast-forward only with `HEAD:refs/heads/<head_ref>`; if the push is rejected, report a notice instead of failing. This also fixes forks (Z2-M2).
2. Commit back only when the whole job passed.
3. Publish "Scenarios" and "Features" after the push, with `commit:` set to the final head. Post one commit status, whose context is the required check's name, on the bot SHA (`statuses: write`). Branch protection then requires that single name.
4. Drop the `Line` column from `traceability.md`.
5. On a conflict, QA accept either side in GitHub's web editor. The next run regenerates the file.
6. The `push` run on `main` adds `git diff --exit-code traceability.md` as a reported check, with no commit. **Author's choice:** restate G9 as "current on `main`, or flagged and corrected by the next pull request", or enable "require branches to be up to date".

Also update CUJ 1, Component 11, the risk row and the QA guide. Add "pull before pushing again".

**Escalation trigger:** if S5 shows that branch protection does not accept a `GITHUB_TOKEN` status under the required name, there is no fix inside E2. E2 then goes back to the author with these options:

- (A) CI-only matrix (C8);
- (B) an app token or PAT, at the cost of a second run of about 20 minutes per change (C9);
- (C) an empty-commit re-trigger, about 20 minutes plus a manual action;
- (D) commit-back on `main` (C9), which needs a protection bypass.

## R2. Adopter template cluster (Z2-M3, K2-4, C2-5, C2-4): one reusable workflow, not a copied template (Major)

A copied template would duplicate every host-side step, and every fix from R1 would have to land twice.

- **Use one `workflow_call` workflow** with these inputs:
  - `project-dir`: the folder containing `lunitbdd.ini`. This also defines "project root" (C2-4).
  - `engine`: `lvpm` or `artifact`.
- **Framework `labview.yml`:** the engine job, then a call with `project-dir: examples/PowerSupply` and `engine: artifact`, so the shared path is tested on every framework pull request.
- **Adopter workflow:** about ten lines that call the reusable workflow `@v<major>` with `engine: lvpm`. M6 and Gate 1 exercise the LVPM path.
- **Fallback if headless LVPM install fails:** one sentence ("derived image with the packages preinstalled, if S7 fails"), not a design.
- **Security statement:** the engine loads only from the versioned engine folder (vi.lib when installed, `source/Engine/` in framework CI).

## R3. Feature-level error cluster (K2-3, C2-1, Z2-N6, C2-2, ST-7, ST-8): reuse the existing `featureError` input (Major)

- **Parse and registry errors are plan data only** (`ok: true`). The runner raises 5404 from the plan, and 5404 is never an envelope error.
- **Step 6 ("none selected")** applies only when the plan has no errors.
- **Errors after configuration** (Create World, `Steps.vi`, parse, registry, Before Feature, After Feature) produce:
  - one failing assertion;
  - `featureError` set, rendered as a failing test case `<feature file> [feature error]` under "Scenarios";
  - every existing selected scenario marked failed.

  After a Create World or `Steps.vi` error, the run stops without planning.
- **5409, 5406 and 5407** produce no result file. They appear only in the LUnit row, the run log and Check's exit 2, and G7's exception list names all three. The later "feature without a result file" error is a correct second report. The run log falls back to the default `report_dir`.
- **After Feature** is called only in step 10, and only if Before Feature ran.
- **F81** adds a "parse error, zero pickles must fail" case.

## R4. Remedies that conflict with each other (Major)

| Conflict | Resolution |
| --- | --- |
| Z2-N7 vs C2-8 (Check `--tags`) | Drop `--tags`. Check uses exactly the runner's precedence. |
| Z2-N8 vs K2-7 | Compatible: call `Create World.vi` for each feature class and compare the World class names (error if they differ), and call `Steps.vi` only once. |
| Z2-N9 vs I2-3 (XSD) | Keep testcase properties unconditionally. Drop F54, or keep it as a non-gating guard. The golden files (F48) already lock the format. Reject the extended XSD and the consumer test. |
| K2-5 (class name collision) | Inside E1: Check turns a load failure of a feature class into an error with a collision hint. Putting feature classes in a library is the author's call. |

## Nits

- **R5:** reject I2-2 (stall watchdog). It reopens NG8. Use K2-11 instead: `timeout-minutes` on the container step.
- **R6:** defer I2-4 (background pull). Take Z2-N10 instead (drop `engine.yml`), which also settles K2-12.
- **R7:** accept as proposed:
  - Z2-M4: the engine reports encoding fallback; delete `Check Code Page.vi`.
  - Z2-N4: one LUnit assertion per scenario.
  - Z2-N2 and C2-17: one version compare.
  - C2-10: move F77 to M2.

## Author decisions this stage surfaces

1. **G9 wording vs a repository setting** (R1 step 6): restate "current on `main`", or require up-to-date branches.
2. **Possible E2 escalation** if S5 rejects the status approach (R1 trigger).
3. **Feature classes in a project library** for namespacing (R4, K2-5), which would change E1's pairing rule.
