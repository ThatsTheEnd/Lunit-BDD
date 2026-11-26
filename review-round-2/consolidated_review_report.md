# Consolidated Goldfish Review Report, Round 2

**Target:** `docs/designs/lunit_bdd.md` (revised after round 1, uncommitted; FeatureRange 1–1300, DetailedRange 1301–1951)
**Mode:** uninterrupted, Stages 5 to 9; the document was not edited between stages.
**GoldfishContext:** `concepts_brief.md`, `LUnit-BDD Design Document.md`, `consolidated_review_report.md` (round 1). URLs were excluded by the author.
**Caveat:** no reviewer had web access. Every GitHub, LabVIEW, .NET, LUnit and LVPM behavior below is the reviewers' own knowledge and is unverified until a spike confirms it.

## Reviewer status

| Stage | Reviewer | Status | Report |
| --- | --- | --- | --- |
| 5 | `egm-zoom-out`, `egm-inventive-catalyst` | completed | [zoom_out_report.md](zoom_out_report.md) |
| 6 | `egm-comprehension` | completed | [comprehension_report.md](comprehension_report.md) |
| 7 | `egm-design`, `egm-structural`, `egm-style` | completed | [critic_report.md](critic_report.md) |
| 8 | `egm-zoom-out` (remedy audit) | completed | [intermediate_zoom_out_report.md](intermediate_zoom_out_report.md) |
| 9 | `egm-implementation-readiness`, `egm-codebase-details`, `egm-style` | completed | [implementation_readiness_report.md](implementation_readiness_report.md) |

## Verdict

**Not ready, but much closer than round 1.** All five round-1 Blockers are resolved in substance, and E1–E7 are applied consistently. The core architecture drew no structural objection: one stateless plan call, the error wire as the single failure channel, separate engine and renderer, per-scenario JUnit.

Round 2 leaves three Blockers:

- **U1:** the traceability commit-back has no working fix for missing checks on the bot commit.
- **U2:** milestones M2 and M3 depend on files built in later milestones.
- **U3:** the DLL loading call cannot load a second version side by side as the design claims.

There are 2 new technical risks that could stop the runtime outright (U4, U5) and about 30 Major findings, most of them precision and consistency fixes.

| Priority | Count after deduplication |
| --- | --- |
| 🔴 Blocker | 3 |
| 🟡 Major | 21 |
| 🟢 Nit | ~45 (grouped) |

---

## Author decisions needed (escalations)

| # | Decision | Options | Raw findings |
| --- | --- | --- | --- |
| A1 | **G9's "traceability.md current on `main` after every merge"** under E2 | (a) Restate it: "current on `main`, or flagged by the `main` run and corrected by the next PR". (b) Turn on "require branches to be up to date", which keeps G9 as written but costs an extra run whenever `main` moves | Z2-M1, K2-2, R1 |
| A2 | **E2 fallback, needed if S5 shows branch protection rejects a `GITHUB_TOKEN` status under the required check name** | (A) CI-only matrix (C8). (B) App token or PAT, with a second run of about 20 minutes per matrix change (C9). (C) An empty commit to re-trigger CI, about 20 minutes plus a human step. (D) Commit back on `main` after merge (C9), which needs a protection bypass | R1 |
| A3 | **Namespacing feature classes** (a feature class name can collide with a product class) | (a) Inside E1: Check turns a class load failure into an error with a collision hint. (b) Feature classes become members of a project library, which changes E1's pairing rule | K2-5, R4 |
| A4 | **The VIPM rejection rests on preference.** LVPM may not reach 2020 SP1 (Gate 2) | Name the concrete reason LVPM wins, or accept "the minimum may rise above 2020 SP1 to stay LVPM-only" | K2-8, ST-6 |

### Author decisions on A1–A4 (2026-11-26)

| # | Decision | Effect |
| --- | --- | --- |
| A1 | **Turn on "Require branches to be up to date before merging" on `main`.** G9 stays as written. | Every open PR re-runs (~20 min) whenever `main` moves. After the re-run, CI commits the regenerated matrix back and posts the status (U1). Document the repository setting in the developer guide and the adopter workflow. |
| A2 | **If S5 rejects the bot-commit status: commit back on `main` after merge (C9).** PRs then get no bot commit. | The bot needs a branch-protection bypass on `main`. Interacts with A1: each bot commit moves `main`, so every open PR updates and re-runs after every merge, which can mean two re-runs per merge. If that becomes a burden, revisit A1. Write this as the documented S5 fallback in Component 11, Component 14 and the risk row. |
| A3 | **No feature library. Check catches collisions:** a feature class that fails to load, or resolves to another file, is an error ("feature class name collides with another class; rename the feature file"). | E1 is unchanged. The QA guide recommends naming feature files after behavior, not after product components. Add a Check row and an F87 fixture. |
| A4 | **LVPM only, for a concrete reason:** the author is a core maintainer of LVPM. VIPM development is outside the author's control, while LVPM gaps (headless install, old-version support, dependencies) can be fixed at the source. | Alternative E1/D1's rationale states this. The design discloses the maintainer role as the reason. If LVPM still cannot target 2020 SP1 at Gate 2, the minimum becomes the oldest version LVPM supports (rule already in G9). |

---

## 🔴 Blockers

| # | Task | Raw findings |
| --- | --- | --- |
| U1 | **Commit-back minimal fix inside E2** (Stage 8 R1): <br>• check out `pull_request.head.sha` from the head repository; <br>• push fast-forward only, and on rejection post a notice instead of failing; <br>• commit back only when the job passed; <br>• publish "Scenarios" and "Features" after the push with `commit:` set to the final head; <br>• post one commit status named after the required check on the bot SHA (`statuses: write`); <br>• drop the `Line` column from the committed matrix; <br>• QA resolve a conflict by taking either side, then CI regenerates; <br>• the `main` run reports `git diff` on the matrix. <br>Rewrite CUJ 1, Component 11, the risk row and the QA guide. S5 verifies status acceptance. If it fails, see A2. Reject `merge=ours`, retry and regenerate, the `main` writer, and copying several statuses. | K2-1, K2-2, Z2-M1, I2-1, C2-6, T2-M10, ST risk rows, R1 |
| U2 | **Fix milestone order.** Move F68, F69, `Registry To Wire.vi` and F77 into M2, then check every milestone against the files it depends on. | P2-B1, T2-M7, C2-10, S2-2 |
| U3 | **Load the DLL with `Assembly.LoadFile`, not `LoadFrom`** (without a strong name, `LoadFrom` returns the already-loaded first version), or strong-name the DLL. Fix DEC-23, F17 and F60. S1 tests the chosen API and an in-session second version. Make F50 assert `Location` and the exported types, or run it in its own process. | T2-M1, T2-M2, K2-14, S2-6, S2-7 |

## 🟡 Major

### Can stop the runtime (verify in spikes)

| # | Task | Raw findings |
| --- | --- | --- |
| U4 | **LUnit discovery rule and CLI.** LUnit may only run methods whose names start with "test", and its CLI may be a g-cli tool. Rename the template method `test Run Feature.vi`. S5 records the exact LUnit CLI command and installer. Add g-cli to F78 if needed. | T2-M12, K2-15 |
| U5 | **JSON nulls and marshalling.** <br>• Set `default null elements?` TRUE and `strict validation?` FALSE, or remove nulls (`error` = `{code:0,message:""}`). <br>• Never send null strings. <br>• Specify the .NET node sequence for `object[]` and `byte[]`. <br>• Add null and extra-field cases to S1. | T2-M3, P2-M6 |

### Feature spec

| # | Task | Raw findings |
| --- | --- | --- |
| U6 | **Feature-level errors** (Stage 8 R3): <br>• parse and registry errors are plan data, and the runner raises 5404; <br>• step 6 applies only to an error-free plan; <br>• `featureError` is rendered as a failing test case `<feature file> [feature error]`; <br>• stop without planning after a Create World or `Steps.vi` error; <br>• 5409, 5406 and 5407 go into G7's exception list, with no result file; <br>• the run log falls back to the default `report_dir`; <br>• After Feature runs only in step 10, and only if Before Feature ran; <br>• the header is logged after Engine Info; <br>• add a failure-point table; <br>• F81 adds "parse error with zero pickles must fail". | K2-3, C2-1, C2-2, C2-3, ST-7, ST-8, K2-9, K2-10, P2-M3, Z2-N6 |
| U7 | **One reusable CI workflow** (`workflow_call`) with inputs `project-dir` (also the definition of "project root") and `engine` (`lvpm` or `artifact`). <br>• The framework calls it with `examples/PowerSupply`. <br>• Adopters use a 10-line caller. <br>• Fork handling: job summary only. <br>• `PROJECT_DIR` drives every path. <br>• `git ls-files` plus `git diff` for `steps.md`. <br>• One sentence for the derived-image fallback. <br>• Correct the security statement about where the DLL loads from. <br>• Drop `engine.yml`. | Z2-M2, Z2-M3, K2-4, C2-4, C2-5, P2-M1, T2-M9, T2-M11, Z2-N10, R2 |
| U8 | **Encoding.** <br>• Use `Encoding.GetEncoding(cp, ReplacementFallback, …)` with an injectable code page for tests. <br>• The engine reports lossy text in the plan (a new wire field). <br>• Delete `Check Code Page.vi`. <br>• Pin cp1252 and cp1253 in F47. <br>• Add the container code page to S5. <br>• Add an alternative entry for DEC-24. | Z2-M4, T2-M4, P2-M11, K2-16, K2-17 |
| U9 | **Step-call fallback.** Add an alternative for the step-call mechanism: command-pattern step class, or a weakly typed reference with Set Control Value. Name the S3 fallback in the risk row. Mark DEC-22 and DEC-23 "pending S3/S1". | K2-6, ST-12, S-M1 |
| U10 | **One World per project, enforced.** Check calls `Create World.vi` for each feature class and compares class names (error if they differ), then calls `Steps.vi` once. | K2-7, Z2-N8, R4 |
| U11 | **Tag configuration.** <br>• Drop Check's `--tags`, so Check uses the runner's precedence. <br>• Define empty vs unset for each source. <br>• State that Check reads `lunitbdd.local.ini`. <br>• Define the `requirements_file` format and base path. <br>• One ini lookup rule. <br>• Rename the suite-level JUnit property to `tagExpression`. | C2-7, C2-8, Z2-N7, ST-10, C2-13, P2-M10, R4 |
| U12 | **Suggestion example.** Say whether the keyword counts as a token. Threshold `max(2, floor(n/2))`. Recompute CUJ 2, or change the algorithm. Put the expected distances in F46. | C2-9, P2-M5, S2-9 |
| U13 | **Cross-references and IDs.** <br>• G8 → DEC-18; Component 1 → Component 15; A7 → DEC-15 vs A7 wording. <br>• Rename alternatives E1–E3 (to D1–D3), or write "round-1 E1" and link it. <br>• Explain T2 and T4 or link them. <br>• Say which step prints CUJ 3's "steps.md is out of date". | ST-1, ST-2, ST-3, ST-4, C2-14, C2-15, K2-18 |
| U14 | **Risks.** Add security rows (token scope, DLL load path) and rows for S5 and S2 failing (self-hosted runner, method rename). | ST-5 |
| U15 | **Calibrate the goals and claims.** <br>• G6: state is isolated, references are shared. <br>• G7: retitle, and list exceptions "where the two can differ". <br>• Derive the 20-minute loop and use one figure. <br>• Name the sources behind "no framework found", with a date. | S-M2, S-M3, S-M4, S-M5, SY-N4–N9 |

### Implementation plan

| # | Task | Raw findings |
| --- | --- | --- |
| U16 | **ILRepack.** Add `ILRepack.targets` (target, `AfterTargets`, inputs, `OutputFile`). No in-place merge. Drop the EngineApi exclusion. S1 records the transitive dependencies. Pin Messages to Gherkin's version. Read `version.txt` with a stated MSBuild expression. Handle NU190x audit warnings. | T2-M5, T2-N1, T2-N2 |
| U17 | **Test support.** <br>• Define `Create.vi` inputs, and make the helper tests a friend or run them through the runner. <br>• List the runner-test feature classes, the failing World, and the pass/fail/pend/clear step VIs. <br>• One fixture per F81 case. <br>• List the contents of F87. <br>• Unique class names per fixture; exclude `tests/fixtures/` from F77; one process per Check fixture. <br>• Mechanisms for 5410, locale (test the `%.;` format string) and CI detection (`GITHUB_ACTIONS` passed in). | P2-M2, P2-M4, T2-M6, T2-M8, C2-18 |
| U18 | **Message templates.** One table with number formats, Boolean text, helper error texts, `skipped` reasons and `tagSource` values. | P2-M8 |
| U19 | **Example project and Check rules.** <br>• Step registration table, Supply interface and feature texts. <br>• Linking rule from `source/` to vi.lib. <br>• Config key table. <br>• Check rule table (rule ID → detector → message), including unknown keys. <br>• Arguments of `Check Results.vi`. | P2-M9, P2-M10, ST-9 |
| U20 | **JUnit format.** Fixed now: testcase `properties`, `file`, `line`. Use a project-owned extended XSD, or a non-gating guard; the golden files lock the format. | T2-M13, Z2-N9, I2-3, S2-13, R4 |
| U21 | **Delivery-plan wording.** <br>• The "exactly one milestone" exceptions. <br>• The M6 exit as a condition, with an owner. <br>• "single source of truth". <br>• Analyzer claim calibrated. <br>• "Golden subset" list in `cases.txt`. <br>• Timing-test target. | S2-1, S2-3, S2-4, S2-5, S2-8, P2-N5, P2-N6 |

## 🟢 Nits (grouped)

| Group | Items |
| --- | --- |
| Simplifications to accept (Stage 8 R7) | One LUnit assertion per scenario (Z2-N4). One version compare, in the core (Z2-N2, C2-17). Plan fields described once (Z2-N3). Note that leaving .NET needs a G engine and a G renderer (Z2-N1). State the reason for the per-scenario rewrite, or write once (Z2-N5, K2-20) |
| Rejected or deferred (Stage 8) | Stall watchdog (I2-2), use `timeout-minutes` on the container step instead (K2-11). Background pull (I2-4) |
| CI details | Engine-job minutes in the estimate (K2-12). `!cancelled()`. Pin actions. VI Server in the container. `File.Replace` on a bind mount (T2-N8). Version folder step (T2-N9). Check invocation for the results check (K2-13) |
| Engine details | 5406 split from internal exceptions as 5412 (C2-11). Snippet-matches-step test (T2-N4). Arg trailing characters and overflow (T2-N5). Culture API of Cucumber Expressions (T2-N3). Pickle ID restart (P2-N2). `Pickle.line` for outline rows (P2-N3). Excluded expression cases (P2-N4). Rebuild while LabVIEW holds the DLL (T2-N7) |
| Plan housekeeping | Separate `source/Engine/` classes from the DLL folders (P2-N1). Collision-check task (P2-N7). Gate 1 "no VI changed" tool (P2-N8). S4's runner change (P2-N9). LICENSE in M0; what happens to `concepts_brief.md` (P2-N10, C2-16). CUJ 1 file name matches the example (P2-N11). Release tag equals `version.txt` (P2-N12). Commit the round-1 reports, or the links break (ST-15) |
| Structure | Glossary entries for M0–M7, Tier and Gate (ST-13). Decision log and Spike plan as H2; NFR next to Risks (ST-14). NG12 before the catch-all; list spacing; Q6 "Decided by" (ST-17). Diagram label (K2-19, ST-16). Alternative references and links (ST-11). Scenario outcome table (C2-12). Abridged JUnit sample (C2-18, T2-N6) |
| Style | Overstatements and wording across both ranges (SY-N1–N19, S2-10–S2-17) |

## Recommended order

1. Decide A1–A4. A2 only becomes relevant if S5 fails.
2. Apply U1–U3 and the spec Majors U6–U15. U1, U6, U7 and U11 follow Stage 8's remedy audit, so the fixes do not stack.
3. Apply the plan Majors U16–U21 and the Nits.
4. Consider whether a third full review round is worth it. The remaining risk sits mostly in spikes S1, S2, S3 and S5. A cheaper path is a Stage 9-only re-check after the fixes, then the M0 spikes, then a final Stage 9 on the spike-updated document.
