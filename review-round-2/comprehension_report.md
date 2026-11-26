# Round 2, Stage 6: Comprehension Test

**Target:** `docs/designs/lunit_bdd.md` (FeatureRange: lines 1–1300; DetailedRange: lines 1301–1951)
**Reviewer:** `egm-comprehension` (no document standard, no GoldfishContext): completed. Result: no Blockers, 10 Major, 8 Nit.

## Paraphrase: FeatureRange

**What this proposes.** LUnit-BDD is a LabVIEW add-on, Windows only. It lets QA staff who never open LabVIEW write acceptance tests as Gherkin `.feature` files. Developers write one "step VI" per sentence and register it in code with a Cucumber Expression, a description and an example. Each feature file has a matching LabVIEW class with the same name next to it. That class runs as one LUnit test.

When the test runs, a core VI in vi.lib does the following:

- loads the `lunitbdd.ini` configuration;
- builds the World object and its step registry;
- makes one stateless call to an engine. The engine parses the file, compiles scenarios into "pickles", applies the tag filter and matches every step. It returns a plain-data Feature Plan.
- runs each selected pickle on a fresh copy of the World, calling hooks and step VIs by strict reference.

Failures travel only on the error wire. The core writes LUnit assertions and also a per-scenario JUnit file that carries the requirement IDs taken from `@REQ-` tags. The engine and the file renderer are separate abstract LabVIEW classes. Today both are implemented by one merged C# DLL (official Cucumber libraries) that LabVIEW loads by reflection from a versioned folder. JSON in the Windows code page crosses that boundary, and a G (LabVIEW-only) engine could replace the DLL later.

A headless Check VI validates feature/class pairing and step matching. It generates `steps.md`, which is committed and gated in CI, and `traceability.md`, which the CI bot commits back to same-repository pull requests. CI is GitHub Actions running NI's Windows LabVIEW container. Success is measured by a pilot gate (Gate 1, LabVIEW 2026 64-bit) and a public-release gate (Gate 2, LabVIEW 2020 SP1). Many key assumptions are still open and are assigned to spikes S0–S7.

**How the existing system works, per this document.** LUnit 2.x is a LabVIEW unit-test framework whose tests are block diagrams that non-LabVIEW staff cannot read. LMock provides mocks. No LabVIEW BDD framework exists. The adopter's CI already uses NI containers, and the image pull takes about 16 minutes. Requirements live in a document. An earlier pure-G design with per-scenario generation is superseded.

## Paraphrase: DetailedRange

The plan lists about 93 numbered files across 8 milestones. The work covers:

- repository docs and config: README, license, `.gitattributes`, `version.txt` as the single version source, and QA, developer and glossary guides;
- a .NET Framework 4.8 C# solution: one public `EngineApi` type with six byte-in/byte-out JSON methods, contract classes, planner, tag filter, matcher, suggestion and snippet generators, and four renderers using atomic file replace. Its tests are golden tests against the vendored official Cucumber test data, encoding and locale tests, envelope tests and a smoke test of the merged DLL.
- the LabVIEW library: typedefs that mirror the wire contract, the abstract Engine and Renderer classes, DotNet and Fake children, the Feature base class, `Run Feature Core.vi` and its subVIs, the World base class, Step Context, Add/assertion/argument helpers, the Check VI and a "Check Results" VI, templates, and an error file for codes 5400–5411;
- CI helpers (a broken-VI finder and a container script);
- LabVIEW framework tests: contract, runner, helpers, Check, LUnit regression and timing, plus fixtures;
- a PowerSupply example project with LMock mocks;
- an LVPM package definition and three workflows (`labview.yml`, `engine.yml`, `release.yml`).

The wire contract, the public connector panes, the output formats (`steps.md`, `traceability.md`, JUnit, check report) and the algorithms (tag filtering, requirement IDs, matching, word-level Levenshtein suggestions, snippets) are specified exactly. Milestones are M0 spikes, M1 engine, M2 G contract, M3 runtime, M4 Check, M5 example/CI/docs, M6 package/pilot and M7 Gate 2. The estimate to Gate 1 is 32–46 days.

## Findings

| # | Finding | Severity | Lines | Recommendation |
| --- | --- | --- | --- | --- |
| C2-1 | Parse and engine-error paths are unclear and a file can pass silently. "Every selected scenario failed" is empty when there are no pickles or no plan. Step 6 (no pickle selected, one passing assertion) can let a file with a parse error pass. When the DLL fails, nothing writes a result file. Parse errors are described both as plan data (`parseErrors`) and as an `ok:false` envelope error 5404. | Major | 128–139, 555–571, 804–811, 1358, 1602 | Decide whether parse and registry errors are plan data or envelope errors. Apply the step-8 rule before step 6. State the LUnit row and result-file content for "no plan" and for "plan with zero pickles because of parse errors". Make both cases fail. |
| C2-2 | Lifecycle order: step 2 logs engine info that step 3 fetches. After Feature is called in both step 8 and step 10, and it is unclear whether it runs when Before Feature never ran. | Major | 558–560, 567–571, 590 | Reorder steps 2 and 3. Call After Feature only in step 10, and only if Before Feature was called. |
| C2-3 | The run log path depends on `report_dir`, which comes from the configuration that just failed. | Major | 555–557, 640–641, 702–703 | Name a fallback log location. |
| C2-4 | "Project root" is undefined. CI paths assume the repository root, but the project under test is `examples/PowerSupply/`. | Major | 696–704, 732–737, 1356, 1868–1871, 1895–1900 | Define project root as the folder containing `lunitbdd.ini`. Make the workflow paths a parameter (`PROJECT_DIR`) and show the values for the example project. |
| C2-5 | The adopter CI workflow is unclear: `labview.yml` builds the engine from source and never installs LUnit-BDD from LVPM. | Major | 715–742, 1888–1902, 147–148 | Describe an adopter variant, or ship a separate template. |
| C2-6 | "Re-run checks" after the bot commit: re-running from the Actions UI runs against the original commit, not the bot's head commit. Step 6 behavior on pushes to `main` is unstated. | Major | 236–241, 655–660, 733–734, 916 | Give the exact reviewer action (empty commit, or close and reopen) and verify it in a spike. State the push-event behavior. |
| C2-7 | The `requirements_file` format and path base are undefined. | Major | 112–117, 652–654, 704, 1448–1453 | Specify the format (one ID per line, comments, blank lines, prefix, encoding) and the base folder. |
| C2-8 | The tag precedence list omits Check's `--tags`. Empty vs unset is ambiguous (`tags =`). It is unclear whether Check reads `lunitbdd.local.ini`. | Major | 667–669, 705–711, 1492–1495 | Complete the precedence list, define empty vs unset per source, and state which files Check reads. |
| C2-9 | The CUJ 2 suggestion order contradicts the algorithm: "a supply with limit {float} A" has a larger distance than the other two suggestions. It is unclear whether the keyword is a token. F46 tests this example. | Major | 250–255, 1510–1516, 1668 | State the keyword rule, then recompute the example or adjust the algorithm. |
| C2-10 | F77 (broken-VI finder) is used in the M2 and M3 exit checks but delivered in M5. | Major | 1804–1808, 1920–1923 | Move F77 to M2. |
| C2-11 | 5406 covers load failure, unexpected engine exceptions and "no implementation". | Nit | 459–461, 810, 1602–1603, 1714–1715 | Give internal exceptions their own code (5412). |
| C2-12 | Scenario outcome categories are undefined (no "Unselected" status). | Nit | 632–634, 1348 | Add a table: state, StepStatus value, JUnit element, reason. |
| C2-13 | Two JUnit properties are named `tags` (suite and testcase). | Nit | 707–708, 1461–1468 | Rename the suite-level one to `tagExpression`. |
| C2-14 | Wrong references: G8 cites DEC-17 instead of DEC-18; A7 cites DEC-15. DEC-22 and DEC-23 are marked "confirmed" before their spikes. | Nit | 144, 999–1000, 903–904 | Fix the references; mark DEC-22 and DEC-23 "pending S3/S1". |
| C2-15 | E1–E7 and "Blocker T2/T4" are not explained, and E1–E3 clash with alternatives E1–E3. Reqnroll, g-cli and "the adopter" are undefined. "Tier A/B" is used before it is defined. | Nit | 889–904, 443, 668, 96–97, 90 | Rename the review IDs (for example R1–R7) and add glossary entries. |
| C2-16 | The repository layout omits root files the plan touches (the earlier design, `design_draft.md`, the brief, review reports). | Nit | 1305–1316, 1267–1272, 1568–1571 | List them. |
| C2-17 | The version is compared twice (core step 3 and F61). | Nit | 560, 823–825, 1729 | Name one owner. |
| C2-18 | The JUnit sample says `tests="2"` but shows one testcase. The timing test's CI/local detection is unstated. | Nit | 1460–1474, 1243–1244, 1841–1842 | Mark the sample as abridged; name the `CI` environment variable as the detection mechanism. |
