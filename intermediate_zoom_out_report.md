# Stage 8: Intermediate Zoom Out Review (remedy audit)

**Target:** `docs/designs/lunit_bdd.md` (lines 1–1596), plus the reports from Stages 5, 6 and 7
**Reviewer:** `egm-zoom-out` (standard `zoom-out-standard`): completed

**Verdict:** revise before approval: 2 Blockers, 9 Major, 3 Nit. Stages 6 and 7 found real defects, but several of their fixes add a second mechanism next to the first. In most cases a Stage 5 simplification removes the defect at its source.

**Note from the coordinator:** R1 and R11 reopen decisions the author made while drafting (D8 and D16: one LUnit test per feature file, paired by name). They are listed as escalations, not as fixes to apply.

| # | Topic | Severity | Simplest remedy recommended |
| --- | --- | --- | --- |
| R1 | Feature binding (Z3, I3, K6, C5, C18) | Major | **Adopt Z3:** a single run method on the project feature base class plans every feature under `features_dir`, and per-feature classes go away. This removes the pairing rules, CUJ 4's developer dependency, the rename risk, K6's name collisions and missing-from-project holes, and one inheritance level. Costs: one LUnit row per project, a summary that names each feature, per-feature failure isolation, and assertion counts at project scale (Q6). Reject I3 as a superset of Z3. If per-feature classes stay, add only a Check error on duplicate feature base names. *Reopens D8/D16.* |
| R2 | `traceability.md` (Z1, C1, K1) | **Blocker** | **Stop committing it.** Check renders it into the job summary and `test-results/`. Keep the committed, gated `steps.md`. Rejected for v1: commit-back (needs a token, fails on fork PRs, triggers a second run), PR comments, branch-name policies, dropping line numbers (the gate still fails), and the LabVIEW-free generator. |
| R3 | Render operations (Z2 vs D17) | Major | Stage 7's fixes (K3, K5, K9, K17) all change rendered formats, and under D17 each change widens the engine contract. **Adopt Z2:** keep `Engine Info` and `Plan Feature` on the engine class and move the four render operations to a separate renderer class (same DLL). Only C7's rejection reasoning needs restating. *Reopens D17.* |
| R4 | Tag-selection safety (K7, C6, C12, C18) | Major | Keep a gitignored `lunitbdd.local.ini`. Log the effective tag expression and its source in the run header, the JUnit properties and the Check summary, loading config before the header. Make any `@focus` tag in a feature file a Check error. Drop the "narrowing" rule and the CI opt-in: the ini and the workflow YAML are reviewed in PRs. The runner and Check find the ini by one rule. |
| R5 | Feature-level failures (K3, K4, C4, C13, C15) | Major | **One rule:** any error before the scenario loop (config, Create World, `Steps.vi`, parse, registry, Before Feature) marks every selected scenario `failed` with the reason. An After Feature error adds one failing feature-level assertion. Raise 5408 for hook errors, or delete it. Reword G6 to "its own copy of the World". No synthetic test case. |
| R6 | Runner-owned failure store (I4) | Major | **Reject I4.** It adds hidden state to frozen helpers to guard against a rare wiring mistake, which is inconsistent with cutting the hierarchy scan (Z6). Keep the known gap and calibrate G7's wording (K16). |
| R7 | Console host and process engine (I1, I2) | Major | **Do not build in v1.** Add one sentence to A7: if S1 fails, the first fallback is a console host over `EngineApi` called with System Exec. Keep the fast lint job in Future Improvements. |
| R8 | Strict step VI references (K2) | **Blocker** | **Record the fallback now:** step VIs take `LUnitBDD World` terminals and the step template casts to the project World, which keeps static references. Make S3 a go/no-go spike next to S1, with a Dependencies row. Reject the generated-registry-type option, which would bring back the generator. |
| R9 | Version mechanisms (Z5, C14, K25, K24, C20) | Major | **Adopt Z5:** keep semver and the versioned DLL folder. Drop `Interface Version.vi`, error 5407, `schemaVersion` and the template tag. Widen the error block. |
| R10 | Encoding (K5) | Major | **Convert at the boundary:** the engine emits the system code page, unescaped, to G, and renderers decode back to UTF-8 for files. Keep the existing Check warning for characters outside the code page. State the contract in Component 1 and verify it in S1. No UTF-8 helper VIs. |
| R11 | JUnit identity and option C hooks (K9, Z4, K12) | Major | **Adopt Z4:** remove the scenario selector and the AST node id. Drop the option C compatibility claim. Name each test case by scenario name plus Examples block and row index, keeping values in properties or `system-out`. Check warns on duplicate scenario names. Drop the option letters. *Narrows the B3 deferral note.* |
| R12 | Result-file writing (Z8, I6, K8) | Nit | **Adopt Z8:** write the JUnit file once when the feature ends and once on the error path, and rely on the run log for hangs. This removes the rename window, the quadratic cost and the "file 28" reference. Reject I6 (`MoveFileExW`). |
| R13 | Hang guard (I5) | Nit | Set `timeout-minutes` in `labview.yml` and the adopter template. Reject the watchdog and `step_timeout`. |
| R14 | Engine creation and registry shape (C5, C8) | Nit | The core creates the .NET engine by default, and its engine input overrides it for tests (no factory). Accept C8: the engine receives a reduced registry without VI references, and results are matched back by definition index. |

## Urgency changes to Stage 5 findings

- **More urgent:**
  - Z1 (see R2), Z2 (R3), Z3 (R1), Z4 (R11), Z5 (R9);
  - Z8 and Z9 for the file 28 reference (R12);
  - Z10 shrinks further under R3;
  - Z12, confirmed by C11.
- **Narrowed:** Z9's Component 13 item. The encoding contract is architectural; only the list of test characters is low-level detail.
- **Unchanged:** Z6 (cut the hierarchy scan), Z7 (delete the cache), Z11 (check Reqnroll in S1).
- **New gating risk:** K2 makes S3 as gating as S1 (R8).

## Remedies accepted as documentation-only

- C2, C3, C7, C20 and K12: definitions and links.
- K10: a cost figure and disk checks in S5, the self-hosted fallback with a trigger, and one sourced pull-time figure.
- K11 and K13–K15: structure.
- K16: calibrate absolute claims.
- K17–K23: state the behavior.
- K24: widen the error block.
- K26–K33: ordering and style.
- C9, C10, C16 and C17: align the text.
