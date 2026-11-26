# Consolidated Goldfish Review Report

**Target:** `docs/designs/lunit_bdd.md` (commit `0f37a42`). FeatureRange is lines 1–1095; DetailedRange is lines 1096–1596.
**Mode:** uninterrupted full flow, Stages 5 to 9. The document was not edited between stages.
**GoldfishContext:** none. The repository has no code (greenfield), and no reviewer had web access. Every claim about LabVIEW, .NET, LVPM, LUnit, LMock or GitHub behavior below comes from the reviewers' own knowledge and is unverified unless the spike plan confirms it.

## Reviewer status

| Stage | Reviewer | Status | Report |
| --- | --- | --- | --- |
| 5 | `egm-zoom-out` | completed | [zoom_out_report.md](zoom_out_report.md) |
| 5 | `egm-inventive-catalyst` | completed | [zoom_out_report.md](zoom_out_report.md) |
| 6 | `egm-comprehension` | completed | [comprehension_report.md](comprehension_report.md) |
| 7 | `egm-design` | completed | [critic_report.md](critic_report.md) |
| 7 | `egm-structural` | completed | [critic_report.md](critic_report.md) |
| 7 | `egm-style` | completed | [critic_report.md](critic_report.md) |
| 8 | `egm-zoom-out` (remedy audit) | completed | [intermediate_zoom_out_report.md](intermediate_zoom_out_report.md) |
| 9 | `egm-implementation-readiness` | completed | [implementation_readiness_report.md](implementation_readiness_report.md) |
| 9 | `egm-codebase-details` | completed | [implementation_readiness_report.md](implementation_readiness_report.md) |
| 9 | `egm-style` | completed | [implementation_readiness_report.md](implementation_readiness_report.md) |

## Verdict

**Not ready for approval.** The feature spec has a sound overall shape: one stateless plan call, a single failure channel, per-scenario JUnit results, and a tight v1 scope. It has two design Blockers. The implementation plan is not yet decision-free and adds three more Blockers.

Totals after deduplication:

| Priority | Count |
| --- | --- |
| 🔴 Blocker | 5 |
| 🟡 Major | 24 |
| 🟢 Nit | 16 |

Seven of these need the author's decision first, because they would reopen decisions made during brainstorming or drafting (E1–E7).

---

## Author decisions needed first (escalations)

The reviewers recommend changing these decisions. They are the author's to make, so they are not marked as fixes.

| # | Decision reopened | Reviewer recommendation | Counter-position | Raw findings |
| --- | --- | --- | --- | --- |
| E1 | **D8/D16: one feature class per feature file, paired by name** | Drop per-feature classes. One run method on the project feature base class plans every feature under `features_dir`. This removes the pairing rules, the developer dependency for new or renamed features, class-name collisions, the "class missing from project never runs" hole, and one inheritance level. | I3: keep per-feature classes and add a catch-all for unpaired files (Stage 8 rejects this as a superset). K6: namespace the classes. Cost of E1: one LUnit row per project, and all features in one test. | Z3, I3, K6, C5, C18, R1 |
| E2 | **D12: `traceability.md` committed and gated** | Stop committing it. Render it into the job summary and `test-results/`. Keep `steps.md` committed and gated. | CI commit-back (needs a token, does not work on fork PRs); drop line numbers (does not fix the problem); the LabVIEW-free generator (largest scope). | Z1, C1, K1, R2 |
| E3 | **D17: render operations on the engine interface** | Move the four render operations to a separate renderer class, in the same DLL. Stage 7's format fixes would otherwise keep widening the engine contract. | The inventive catalyst judged D17's cost accepted (before Stage 7). | Z2, R3 |
| E4 | **Option C forward hooks (scenario selector, AST node id, "names match option C")** | Remove them from v1. Drop the compatibility claim, which K9 shows is false because of VI file-name limits. Name each test case by scenario name plus Examples block and row index. | Keeping them would need disambiguation machinery for something v1 does not ship. | Z4, K9, R11 |
| E5 | **Versioning picks accepted in brief R13** (template version tag, `schemaVersion`, interface version) | Keep semver and the versioned DLL folder only. Drop `Interface Version.vi`, error 5407, `schemaVersion` and the template tag. | P-M11 asks for values and a source of truth for these same mechanisms, which becomes moot if they are dropped. | Z5, C14, K25, C20, R9, P-M11 |
| E6 | **QA feedback loop (D14) and the S1 fallback** | Stage 8: do not build the console host or the process-engine child in v1. Add one sentence to A7 naming the console host as the first fallback if S1 fails. | I1 and I2: build the console host now for a fast lint job and an S1 fallback. | I1, I2, R7 |
| E7 | **Cleared error wire hides failures (known gap)** | Stage 8: keep the gap documented and calibrate G7's wording. | I4: a runner-owned failure record read after each step. | I4, R6, K16 |

---

### Author decisions on E1–E7 (2026-11-25)

| # | Decision | Effect on tasks |
| --- | --- | --- |
| E1 | **Keep per-feature classes** (D8/D16 unchanged). Check adds errors for duplicate feature file base names and for features that produced no per-scenario result file. | T12 applies. A new or renamed feature still needs a developer (CUJ 4). |
| E2 | **CI commits the regenerated `traceability.md` back to the PR branch with `GITHUB_TOKEN`.** No commit-back for fork PRs. The bot commit has no checks of its own, so required checks must be re-run before merge. `steps.md` stays committed and gated. | Resolves T1. Rewrite CUJ 1, G4, Component 9, Component 12 and D12; the workflow needs `contents: write`. |
| E3 | **Split into `LUnitBDD Engine.lvclass` (Engine Info, Plan Feature) and `LUnitBDD Renderer.lvclass` (four render operations).** Both are implemented by the same DLL, each with a .NET child and a Fake child. | D17 superseded; C7 updated; the golden suite splits into planning and rendering parts. |
| E4 | **Remove the option C hooks and the name-compatibility claim.** No scenario selector, no AST node id. JUnit name: `<scenario> [examples n, row m]` (plain scenarios: name only), with values in properties and `system-out`. Check warns on duplicate scenario names. | T10 is settled this way; B3 and Future Improvements note a one-time history rename. |
| E5 | **Semver, the versioned engine folder, and one start-up check.** The `version` from Engine Info is compared with the G constant, and error 5407 is redefined as "engine version mismatch". A build test keeps both in sync. `Interface Version.vi`, `schemaVersion` and the template tag are dropped. | P-M11 is reduced to one constant and its test. |
| E6 | **Neither the console host nor the fast lint job in v1.** A7 names the console host via System Exec as the first fallback if S1 fails. D14 and NG9 are unchanged. | No new files. |
| E7 | **Keep the documented gap.** G7 is restated: results agree by construction, except when a step VI clears its own error wire, and for LMock checks until S6/S4 resolve Q2. | Folded into T6. |

## 🔴 Blockers

| # | Task | Section | Raw findings |
| --- | --- | --- | --- |
| T1 | **Resolve how QA keeps traceability output valid without LabVIEW.** Depends on E2. Rewrite CUJ 1, G4, Component 9 and Component 12 step 4 to match. State that `steps.md` is safe because only the registry changes it. | Spec | Z1, C1, K1, R2 |
| T2 | **Decide the step VI reference type before Tier C freezes.** A strict refnum for `LUnitBDD World` cannot hold a step VI with `MyProject World` terminals. Make the step template take `LUnitBDD World` terminals and cast with To More Specific Class, and reject the generated registry type. Make S3 a go/no-go spike next to S1, with a Dependencies row. | Spec + plan | K2, R8, P-B3, T-B2 |
| T3 | **Define the engine wire contract.** <br>• A table per type (field, JSON type, G type, enum values, required or optional), with identical lists in files 5 and 23. <br>• One error envelope or `out` parameters. <br>• A refnum-free registry wire type, matched back by index. <br>• A naming rule. <br>• Enum encoding: numeric unless S1 proves names work. <br>• A pinned serializer that does not escape non-ASCII. <br>• S1 tests both JSON directions. | Plan | P-B1, T-M1, T-M2, T-M3, T-M4, C8, R14, S6 |
| T4 | **Specify how the DLL is bound and loaded.** .NET nodes bind their assembly at edit time. Choose static relative binding to `Engine\<version>\` (drop `Engine Path.vi`) or documented reflection loading. Set the AssemblyVersion policy. State where the DLL lives in development and CI. Add the in-session upgrade case to S1. | Plan | P-B2, T-B1, K20 |
| T5 | **Specify the frozen public API.** <br>• A connector-pane table per public VI: assertion, argument, Add, Step Context, World. <br>• Types, tolerance and bounds rules. <br>• Message templates. <br>• The keyword enum values. | Plan | P-B3 |

## 🟡 Major

### Feature spec

| # | Task | Raw findings |
| --- | --- | --- |
| T6 | Make G7 true on feature-level failure paths. Any error before the scenario loop (config, Create World, `Steps.vi`, parse, registry, Before Feature) marks every selected scenario failed with the reason. An After Feature error adds one failing assertion. Calibrate "never disagree" to name the known gap and the LMock exception. | C4, K3, K16, R5 |
| T7 | Complete the hook rules. Raise 5408 for hook errors or delete it. Say which World After Feature receives. Reword G6 to "its own copy of the World". | K4, C13, C15, R5 |
| T8 | Fix the encoding contract. Convert to the system code page at the G boundary, and have renderers decode back to UTF-8 for files. Warn on characters outside the code page. Verify in S1. | K5, R10 |
| T9 | Tag-selection safety: <br>• a gitignored `lunitbdd.local.ini`; <br>• log the effective tag expression and its source (header, JUnit properties, Check summary), loading config before the header; <br>• any `@focus` tag in a feature file is a Check error; <br>• drop the "narrowing" rule; <br>• one ini lookup rule for the runner and Check; <br>• state the owner of `@skip` and `@wip` enforcement and the empty-value rules. | K7, C6, C12, C18, R4, P-M6, P-M7 |
| T10 | JUnit test identity: scenario name plus Examples block and row index, with values in properties or `system-out`. Check warns on duplicate names. Map pending to failure. Write the exact name string once. | K9, K18, T-N7, R11 |
| T11 | Result-file writing: write once when the feature ends and once on the error path, and rely on the run log for hangs. This removes the rename window and the "file 28" reference. Set `timeout-minutes` in `labview.yml`. If the author keeps incremental writes, fix the temp name (`.xml.tmp`) and state the rule in Component 8. | Z8, Z9, I5, I6, K8, C19, R12, R13, T-N2 |
| T12 | If E1 keeps per-feature classes: add a Check error for duplicate feature base names, and a check that every feature produced a result file. | K6, R1 |
| T13 | CI cost and runner facts: <br>• a cost estimate per run and per month for Gate 1; <br>• disk space and host/image OS-build matching in S5; <br>• explicit `docker run` steps, because job `container:` is Linux-only; <br>• pinned runner labels instead of `windows-latest`; <br>• the self-hosted fallback with a trigger; <br>• one sourced pull-time figure. | K10, T-M12 |
| T14 | Alternatives Rule: give every rejection a concrete trade-off (D1, D2, C3, A5, B5, C6, A2) in one consistent form: status, trade-off, decision ID. | K11 |
| T15 | Define terms early: the binding options (or drop the letters), Sync, pickle, AST node id, labview-mcp, AIXML, LMock, Xray, g-cli, EGM. Replace D10 and the "brief R13" citations with their content, or link them. | C2, C3, C7, C20, K12, R11, S8 |
| T16 | Structure: <br>• promote `## Risks & Mitigations` to H2, adding the strict-refnum, traceability-loop and single-maintainer risks; <br>• make Additional Resources and Future Improvements H2; <br>• rename the decision IDs (DEC-n) or the alternative IDs (E1–E3); <br>• link all references. | K13, K14, K15, K21 (design) |
| T17 | Cut speculative surface: Check's hierarchy scan for LUnit assertions, and the parse cache. | Z6, Z7 |

### Implementation plan

| # | Task | Raw findings |
| --- | --- | --- |
| T18 | Exact file list: no folders or globs except vendored or generated data. Add the missing files: key file, `.gitattributes`, `.gitignore`, `global.json`, `nuget.config`, `engine/.editorconfig`, AIXML files, the `source/` lvproj, class member VIs, fixtures, the LMock bridge, and a spike-results record. | P-M1, T-M6, P-M9 |
| T19 | Byte-exact output specs: <br>• one literal example per file; <br>• UTF-8 without BOM, LF, ordinal sort, path rules, output locations; <br>• a named XSD (Jenkins JUnit schema, because the common XSDs reject `testcase` properties); <br>• `file` and `line` attributes on `testcase`; <br>• `.gitattributes` so `autocrlf` cannot break golden tests or the diff gate. | P-M2, T-M8, P-M5, T-M7 |
| T20 | Algorithms: <br>• suggestions: tokenizer, normalization, distance metric, limit, tie-break; <br>• snippets: number forms, escaping, keyword for And/But/`*`, using `CucumberExpressionGenerator` if available; <br>• `{string}` capture group and quotes; <br>• `{float}` culture behavior, with an InvariantCulture registry; <br>• planner edge cases: incrementing ID generator, duplicate expressions, no custom parameter types, BOM, missing file. | P-M3, P-M4, T-N5, T-M10, P-M13 |
| T21 | Check design: <br>• choose g-cli or LabVIEWCLI and name the argument and exit-code VIs; <br>• a table mapping each finding to its detector and message; <br>• rewrite the "stale `steps.md`" test as "Check regenerates identical bytes". | P-M7, T-M13, P-N5 |
| T22 | Error-code table: code, raised by, reported where, message template. Fix 5406's double meaning and 5409's two paths. Map LabVIEW Call By Reference errors. Use LabVIEW's XML error-file format and state that a restart is needed. Widen the reserved block. Add a collision check as a task. | P-M8, T-N1, K24 |
| T23 | Milestones: <br>• each file appears exactly once (files 39–42 and 47–49); <br>• split file 37 into the milestone that adds the code it tests; <br>• an exit check per milestone, including mass compile; <br>• an M0 exit criterion: "update this plan with the S1–S7 results". | P-M10, S5, T-M15, C10, P-M9 |
| T24 | C# build: <br>• pin every PackageReference (xUnit major version, YamlDotNet, Messages, ILRepack tool); <br>• ILRepack internalize and key settings; <br>• `InternalsVisibleTo`; <br>• a smoke test that loads the merged DLL; <br>• `EnableNETAnalyzers` and `.editorconfig` severities; <br>• make "warnings as errors" consistent; <br>• compare typed expected values from YAML test data against raw strings. | P-M12, T-M6, T-M9, T-N6, S2, S3, S10 |
| T25 | CI workflows: <br>• build the engine inside `labview.yml` (`needs:` plus artifacts) instead of passing it between workflows; <br>• add a mass-compile step with a real failure check (VI Server broken-state check or log parsing); <br>• `permissions: checks: write`, and fork-PR handling; <br>• a single publish pattern so LUnit and LUnit-BDD files are not double-counted. | T-M11, T-M14, S4, P-N6, T-N7 |
| T26 | Fake engine and fixtures: file layout, constructor, fixture paths. Timing tests report-only in CI, or with a tolerance. How the German locale is set in the container. | P-M14 |
| T27 | Calibrate overclaims: "no exception reaches LabVIEW as 1172" (map node errors to 5406), "DLL loaded matches the one tested", "five-minute walkthrough", the LUnit support range. | T-M5, S1, S2, S12, K33 |
| T28 | Resolve file 47, which says "Create" for the document under review, and state what happens to `design_draft.md` and `concepts_brief.md`. Give the LVPM optional-dependency decision both branches. | Z12, C11, S7, P-N1, S9 |
| T29 | Check whether Reqnroll's (BSD-3) matching and snippet code can be reused, during S1. | Z11 |

## 🟢 Nit

| # | Task | Raw findings |
| --- | --- | --- |
| T30 | Engine operation count: 1 info, 1 plan, 4 render. `EngineInfo()` takes no input. | C14, K25, S13 (Stage 7), P-N2 |
| T31 | Align the CI step order in Component 12 and `labview.yml`. | C9 |
| T32 | CUJ 5: say which line number is the scenario line and which the step line, and use different numbers. | C16 |
| T33 | Complete the Check table for unselected and `@skip` scenarios. CUJ 2 should show three suggestions. | C17, K17 |
| T34 | Check runs user code (`Create World.vi`, `Steps.vi`), so require it to be side-effect free. | K19 |
| T35 | Say whether the 500 ms target is cold or warm. Per-step overhead belongs to the G timing test, not S1. | K21, K29 |
| T36 | Gate 1 measurement methods: git authorship for "written by QA", a mass-compile or diff test for "no resave". | K22 |
| T37 | S2 also checks LUnit's naming rule for test methods. | K23 |
| T38 | Spike list in order, with S4 labelled conditional. | K26 |
| T39 | Re-wrap long lines; rename the heading to "Proposed Architecture"; use horizontal rules consistently. | K27, K28, K14 |
| T40 | Style: <br>• replace subjective cons in A6 and C7; <br>• remove repeated "QA never use LabVIEW" statements; <br>• drop `(unverified)` hedges that have no follow-up; <br>• remove vague phrasing and size words. | K30–K33, S11, S13, S14 |
| T41 | Low-level detail out of the architecture sections (`Arg to DBL.vi`, test character lists). | Z9 |
| T42 | G-side golden suite: a representative subset that covers every typedef field. | Z10 |
| T43 | A friend declaration for community-scope `Create.vi`. | P-N3 |
| T44 | Run log truncation, report dir creation, `read raw string?` for ini paths, the period-decimal mechanism. | P-N4, T-N3, T-N4 |
| T45 | Serializer wording: "invariant culture", not "no culture"; unconditional Messages reference; Step Status wording in the coverage rule. | S15–S17, S10 |

---

## Spike plan additions

| Spike | Add | Source |
| --- | --- | --- |
| S1 | JSON both directions (enums, `\u` escapes, bytes above 0x7F, refnum rejection); versioned-folder load and in-session upgrade; serializer dependency chain under ILRepack; `{float}` culture behavior; a step-VI string comparison with non-ASCII text; Reqnroll reuse check | T3, T4, T8, T20, T29 |
| S3 | **Go/no-go:** a static reference to a step VI with child-class terminals wired into a parent-typed strict refnum | T2 |
| S5 | Whether the NI LabVIEW 2026 Windows image exists, its base OS build, host-runner match, disk space, cost per run | T13 |
| S2 | LUnit's method naming rule for tests | T37 |
| M0 exit | Update the design with every spike outcome before M1 | T23 |

---

## Traceability matrix

| Raw finding | Stage | Task |
| --- | --- | --- |
| Z1 | 5 | E2, T1 |
| Z2 | 5 | E3 |
| Z3 | 5 | E1 |
| Z4 | 5 | E4 |
| Z5 | 5 | E5 |
| Z6, Z7 | 5 | T17 |
| Z8 | 5 | T11 |
| Z9 | 5 | T11, T41 |
| Z10 | 5 | T42 |
| Z11 | 5 | T29 |
| Z12 | 5 | T28 |
| I1, I2 | 5 | E6 |
| I3 | 5 | E1 |
| I4 | 5 | E7 |
| I5, I6 | 5 | T11 |
| C1 | 6 | E2, T1 |
| C2, C3, C7, C20 | 6 | T15 |
| C4 | 6 | T6 |
| C5 | 6 | E1, T3 |
| C6 | 6 | T9 |
| C8 | 6 | T3 |
| C9 | 6 | T31 |
| C10 | 6 | T23 |
| C11 | 6 | T28 |
| C12 | 6 | T9 |
| C13, C15 | 6 | T7 |
| C14 | 6 | E5, T30 |
| C16 | 6 | T32 |
| C17 | 6 | T33 |
| C18 | 6 | T9 |
| C19 | 6 | T11 |
| K1 | 7 | E2, T1 |
| K2 | 7 | T2 |
| K3 | 7 | T6 |
| K4 | 7 | T7 |
| K5 | 7 | T8 |
| K6 | 7 | E1, T12 |
| K7 | 7 | T9 |
| K8 | 7 | T11 |
| K9 | 7 | E4, T10 |
| K10 | 7 | T13 |
| K11 | 7 | T14 |
| K12 | 7 | T15 |
| K13, K14, K15 | 7 | T16 |
| K16 | 7 | T6, E7 |
| K17 | 7 | T33 |
| K18 | 7 | T10 |
| K19 | 7 | T34 |
| K20 | 7 | T4 |
| K21 | 7 | T35 |
| K22 | 7 | T36 |
| K23 | 7 | T37 |
| K24 | 7 | T22 |
| K25 | 7 | T30 |
| K26 | 7 | T38 |
| K27, K28 | 7 | T39 |
| K29 | 7 | T35 |
| K30–K33 | 7 | T40, T27 |
| R1 | 8 | E1, T12 |
| R2 | 8 | E2, T1 |
| R3 | 8 | E3 |
| R4 | 8 | T9 |
| R5 | 8 | T6, T7 |
| R6 | 8 | E7 |
| R7 | 8 | E6 |
| R8 | 8 | T2 |
| R9 | 8 | E5 |
| R10 | 8 | T8 |
| R11 | 8 | E4, T10 |
| R12, R13 | 8 | T11 |
| R14 | 8 | T3 |
| P-B1 | 9 | T3 |
| P-B2 | 9 | T4 |
| P-B3 | 9 | T2, T5 |
| P-M1 | 9 | T18 |
| P-M2 | 9 | T19 |
| P-M3, P-M4 | 9 | T20 |
| P-M5 | 9 | T19 |
| P-M6 | 9 | T9 |
| P-M7 | 9 | T9, T21 |
| P-M8 | 9 | T22 |
| P-M9 | 9 | T18, T23 |
| P-M10 | 9 | T23 |
| P-M11 | 9 | E5 |
| P-M12 | 9 | T24 |
| P-M13 | 9 | T20 |
| P-M14 | 9 | T26 |
| P-N1 | 9 | T28 |
| P-N2 | 9 | T30 |
| P-N3 | 9 | T43 |
| P-N4 | 9 | T44 |
| P-N5 | 9 | T21 |
| P-N6 | 9 | T25 |
| T-B1 | 9 | T4 |
| T-B2 | 9 | T2 |
| T-M1 to T-M4 | 9 | T3 |
| T-M5 | 9 | T27 |
| T-M6 | 9 | T18, T24 |
| T-M7, T-M8 | 9 | T19 |
| T-M9 | 9 | T24 |
| T-M10 | 9 | T20 |
| T-M11 | 9 | T25 |
| T-M12 | 9 | T13 |
| T-M13 | 9 | T21 |
| T-M14 | 9 | T25 |
| T-M15 | 9 | T23 |
| T-N1 | 9 | T22 |
| T-N2 | 9 | T11 |
| T-N3, T-N4 | 9 | T44 |
| T-N5 | 9 | T20 |
| T-N6 | 9 | T24 |
| T-N7 | 9 | T10, T25 |
| S1 | 9 | T27 |
| S2, S3 | 9 | T24, T27 |
| S4 | 9 | T25 |
| S5 | 9 | T23 |
| S6 | 9 | T3 |
| S7 | 9 | T28 |
| S8 | 9 | T15 |
| S9 | 9 | T28 |
| S10 | 9 | T24, T45 |
| S11–S17 | 9 | T40, T45, T27 |

## Recommended order

1. Decide E1–E7. E1 and E2 change the most text, and E1 decides whether T12 exists.
2. Fix the spec Blockers T1 and T2, then the spec Majors T6–T17.
3. Fix the plan Blockers T3–T5, then the plan Majors T18–T29. Several of them, notably T3, T4 and T20, can only be finished after spikes S1 and S3. The plan should say so through the M0 exit criterion (T23) instead of guessing.
4. Re-run the review on the revised document.
