# Round 2, Stage 9: Implementation Readiness Test

**Target:** `docs/designs/lunit_bdd.md`, DetailedRange (lines 1301–1951)
**GoldfishContext:** `concepts_brief.md`, `LUnit-BDD Design Document.md`, `consolidated_review_report.md`
**Mode:** uninterrupted, single pass. The reviewers had no web access, so every external-technology claim below is unverified until the named spike confirms it.

| Reviewer | Standard | Status | Result |
| --- | --- | --- | --- |
| `egm-implementation-readiness` | `implementation-readiness-standard` | completed | Not ready, but close: 1 Blocker, 11 Major, 12 Nit |
| `egm-codebase-details` | `implementation-readiness-standard` | completed | Not ready: 13 Major, 9 Nit |
| `egm-style` | none | completed | 8 Major, 9 Nit |

Prefixes: P2 = implementation readiness, T2 = codebase details, S2 = style.

## Round-1 Stage 9 status

| Round-1 | Status |
| --- | --- |
| P-B1 / T-M1–M4: wire contract | **Resolved.** Leftovers: whether parse errors go in the envelope or in the plan data (P2-M3), and decoding of nulls (T2-M3) |
| P-B2 / T-B1: DLL loading | **Resolved in design, partly reopened:** side-by-side loading without a strong name does not work with `LoadFrom` (T2-M1) |
| P-B3 / T-B2: public API, strict references | **Resolved.** Leftovers: message number formats (P2-M8), and tests cannot create a Step Context (P2-M4) |
| P-M10 / T-M15: milestones | Each file appears once and each milestone has an exit check, but the dependency order is wrong (Blocker P2-B1) |
| T-M14: forks | Partly open (T2-M9) |
| P-M1–P-M14, T-M5–T-M13 | Mostly resolved. Remaining gaps are in the findings below |

## Blocker

### P2-B1 / T2-M7 / S2-2. M2 and M3 cannot be built or checked in the order given
- **Problem:**
  - M2's `Step VI Ref.ctl`, `Registry Entry.ctl` and `Registry.ctl` (F57) need the World class (F68) and the Step Context class (F69), which are built in M3.
  - M2's DotNet engine (F61) calls `Registry To Wire.vi`, which is part of F67 in M3.
  - The exit checks of M2 and M3 use F77, which is built in M5.
- **Recommendation:** move F68, F69, `Registry To Wire.vi` and F77 into M2, then re-check every milestone against the file IDs it depends on.

## Major

| # | Finding | Recommendation |
| --- | --- | --- |
| **T2-M1** | **`LoadFrom` identifies an assembly without a strong name by its simple name only, so a second version usually returns the already-loaded first one.** The in-session upgrade (DEC-23) fails as written, and the claim in F17 is wrong | Use `Assembly.LoadFile`, which loads each path as its own assembly (fine here because all dependencies are merged), or strong-name the DLL. S1 tests the chosen API. Record the fallback "close and reopen the project" (unverified) |
| T2-M2 / S2-6 | F50 can load the unmerged DLL already referenced by the test project, and then passes without testing the shipped file | Use the same API as LabVIEW. Assert `Location` equals the merged path and `GetExportedTypes()` returns only `EngineApi`, or run in a separate AppDomain or process. Calibrate the claim |
| T2-M3 / P2-M6 | Nulls: Unflatten From JSON errors on null unless `default null elements?` is TRUE; `strict validation?` is unset; C# strings may be null. The .NET node sequence for `object[]` in and `byte[]` out of `MethodInfo.Invoke` is unspecified | Set both Unflatten options, or remove nulls (`error` = `{code:0,message:""}`). Never send null strings. Specify the node sequence and whether the assembly is cached. Add null and extra-field cases to S1 |
| T2-M4 / P2-M11 | `Encoding.Default` uses best-fit fallback (ā → a), not `?`, and depends on the machine's code page. Ω is not in cp1252. The G heuristic in `Check Code Page.vi` cannot work | Use `Encoding.GetEncoding(cp, ReplacementFallback, ReplacementFallback)` with an injectable code page for tests. Pin cp1252 and cp1253 in F47. Detect lossy text in C# (a `lossyText` wire field) and delete the G heuristic (same as Stage 5 Z2-M4) |
| T2-M5 | ILRepack setup not executable: no `ILRepack.targets`; the default merge is in place; the EngineApi exclusion is unnecessary; the transitive dependency set (System.Text.Json and others) is unknown | Add `ILRepack.targets` (F-new) with target name, `AfterTargets`, inputs and `OutputFile`. Drop the exclusion. S1 records the full dependency list |
| P2-M4 / T2-M6 | Helper tests cannot create a Step Context, because `Run Step.vi` is the only friend and the inputs of `Create.vi` are undefined | Define the `Create.vi` inputs. Add `Helper Tests.lvclass` as a second friend, or test the helpers through the runner with Fake fixtures |
| **T2-M12** | **LUnit may only run Test Case methods whose names start with "test" (unverified), and its CLI may be a g-cli tool, not LabVIEWCLI.** If so, `Run Feature.vi` is never discovered | Name the template method `test Run Feature.vi` so any prefix rule passes. S5 records the exact LUnit CLI and its installer. Add g-cli to F78 if needed |
| T2-M8 | Fixture projects use the same class names, so F77 over `tests/` reports false breaks and F83 cannot load the second fixture in the same session | Exclude `tests/fixtures/` from F77. Use unique class names per fixture. Run each fixture's Check in its own LabVIEWCLI process |
| P2-M1 / T2-M9 / T2-M11 | CI paths and forks: `head_ref` checkout fails for forks; forks have a read-only token; the paths assume the repository root (`examples/PowerSupply/steps.md`); `git diff` ignores untracked files | Check out `head.sha` from `head.repo.full_name`. On forks, write results to the job summary only. Add a `PROJECT_DIR` variable. Use `git ls-files --error-unmatch` plus `git diff --exit-code -- <dir>/steps.md`. Run the commit step only if `git diff --quiet` shows a change. (Same as Stage 8 R1 and R2) |
| T2-M10 | Commit-back: re-running a `pull_request` run reuses the original commit, the non-fast-forward case is undefined, and `always()` also runs on cancel | Covered by Stage 8 R1. Use `!cancelled()` |
| P2-M3 | Lifecycle: a feature that fails to parse passes; there is no output for failures before planning; 5404 is defined both in the envelope and in the plan data | Covered by Stage 8 R3. Add a table: failure point → LUnit text → result file → log |
| P2-M2 | Test support files not listed: per-test feature classes, a failing World, pass/fail/pend/clear step VIs, fixtures for every F81 case, the contents of F87; mechanisms for 5410, the German locale and CI detection | List each file, or a template per fixture folder. Specify the three mechanisms (for example `GITHUB_ACTIONS` passed into `docker run`; test the `%.;` format string instead of switching the locale) |
| P2-M5 / S2-9 | The suggestion algorithm contradicts CUJ 2, which F46 tests; the threshold rounding is unstated | Fix the CUJ order, or change the algorithm. Threshold `max(2, floor(n/2))`. Put the expected distances in F46 |
| P2-M8 | Message and number formats are missing for frozen texts (`<e>`, `<a>`, Boolean text, helper error texts, `skipped` reasons, `tagSource` values) | Add one message-template table with number formats |
| P2-M9 | Example project is listed by name only (step expressions, Supply interface, feature texts); linking between `source/` and vi.lib is unspecified | Add a step registration table, the interface methods and the feature texts. State the linking rule |
| P2-M10 | Config and Check details: `Config.ctl` fields, validation rules, missing ini, `--tags`, `requirements.txt` format, rule IDs and messages, unknown keys, `Check Results.vi` arguments | Add a config key table and a Check rule table (rule ID → detector → message). Drop `--tags` (Stage 8 R4) |
| T2-M13 / S2-13 | The JUnit XSD is still conditional, and the fallback contradicts the Xray extension point | Fix testcase `properties`, `file` and `line` now. Use a project-owned extended XSD, or a non-gating one (Stage 8 R4) |
| S2-1 | "Every file ID appears in exactly one milestone" is contradicted by F7 and F76 | Reword it with the exceptions |
| S2-3 / P2-N6 | The M6 exit check describes work, not a condition; the icon and pruning step has no owner | Make it a condition (non-default icon on every Tier C VI, no VI outside the dependency tree) and give it a file |
| S2-4 | "Single source of truth" is contradicted by the copy in `Expected Version.vi` | Reword it: two copies, kept equal by a test |
| S2-5 | The analyzers do not guarantee culture independence | Calibrate the claim. F47 tests the rest |
| S2-8 | "Golden subset", "G subset at the interface" and the timing-test thresholds are undefined | Keep a named case list in `tests/Contract/cases.txt`; name the target the timing test fails against |

## Nits

| # | Finding |
| --- | --- |
| T2-N1 | How `Directory.Build.props` reads `version.txt`; NU1901–NU1904 audit warnings become errors |
| T2-N2 | `Cucumber.Messages` in the test project must match Gherkin's dependency version (NU1605) |
| T2-N3 | The culture API of Cucumber Expressions and the `Cucumber.TagExpressions` package name are unverified; S1 records them |
| T2-N4 | Test that every generated snippet matches its own step (`e` vs `E` exponent) |
| T2-N5 | `Arg to DBL.vi` trailing characters; `Arg to I32.vi` overflow |
| T2-N6 / S2 | JUnit example shows `tests="2"` with one testcase |
| T2-N7 | Rebuilding while LabVIEW holds the DLL; document closing LabVIEW first, or use a prerelease suffix |
| T2-N8 | `File.Replace` on a container bind mount; add to S5 |
| T2-N9 | Version folder step in CI; pin action versions; VI Server enabled in the container (S5) |
| P2-N1 | `source/Engine/` holds both classes and the ignored DLL folders; separate them |
| P2-N2 | Does the pickle ID generator restart for each call |
| P2-N3 | `Pickle.line` for outline rows |
| P2-N4 | List the official expression cases excluded for custom parameter types |
| P2-N5 | Name the golden-subset files |
| P2-N7 | No task for the error-code collision check |
| P2-N8 | No tool for the Gate 1 "no VI changed" check |
| P2-N9 | The S4 branch changes `Run Pickle.vi`; list it |
| P2-N10 | Fate of `concepts_brief.md`; move LICENSE to M0, before vendoring MIT data |
| P2-N11 | CUJ 1 uses `power_supply.feature`, but the example has `output_enable.feature` |
| P2-N12 | Release tag pattern, which must equal `version.txt` |
| S2-7, S2-10–S2-17 | Calibration and wording: strong-naming rationale, sentence fragments, "Appends one entry with the VI's name", contradictory AIXML location, conditional text to relocate after S1, "two last sections", broken-VI folder list, F12/F13 paths, F84 and M7 wording |

## Verified as accurate (codebase details, from the reviewer's own knowledge)

- Strict references need an exact connector-pane match; the parent-terminal plus cast design works.
- `read raw string?` = TRUE in the Config File VIs.
- The `%.;` prefix in Scan From String.
- The LabVIEW error-file XML format, its location and the restart requirement; 5400–5419 are in the user range.
- `GITHUB_TOKEN` pushes start no workflow.
- Job-level `container:` is Linux-only.
- Passing artifacts between jobs with `needs:` in the same run.
- `check_name` in mikepenz.
- Newtonsoft's enum and non-ASCII defaults.
- The CA rule settings on net48.
- The `.gitattributes` ordering.
