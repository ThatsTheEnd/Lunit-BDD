# Stage 9: Implementation Readiness Test

**Target:** `docs/designs/lunit_bdd.md`, DetailedRange (lines 1096–1596). FeatureRange (lines 1–1095) was read only for context.
**GoldfishContext:** none. **Mode:** uninterrupted, single pass. The repository has no code yet (greenfield), and no reviewer had web access, so every claim about external technology is from the reviewers' own knowledge.

| Reviewer | Standard | Status | Result |
| --- | --- | --- | --- |
| `egm-implementation-readiness` | `implementation-readiness-standard` | completed | Not ready: 3 Blocker, 14 Major, 6 Nit |
| `egm-codebase-details` | `implementation-readiness-standard` | completed | Fail: 2 Blocker, 15 Major, 7 Nit |
| `egm-style` | none | completed | 9 Major, 8 Nit |

Prefixes in this report: P = implementation readiness, T = codebase details (technical accuracy), S = style.

## Blockers

### P-B1 / T-M1–M4. The engine wire contract is undefined, and its assumptions about LabVIEW JSON are unverified
- **Lines:** files 4, 5, 23 and 25.
- **The contract is missing:**
  - About 14 contract types are named, but none has its fields defined.
  - The C# list (file 5) and the G list (file 23) disagree: Plan Request against Plan Options, and Error Result and Render requests appear only on the C# side.
  - The error envelope is undefined. Render methods return raw XML or Markdown, so nothing distinguishes an error object from a rendered file.
  - No serializer is named (Newtonsoft.Json or System.Text.Json). The choice decides `\uXXXX` escaping and which dependencies ILRepack has to merge.
- **Technical risks, all unverified:**
  - Flatten To JSON probably cannot serialize the VI refnum in a Registry Entry.
  - LabVIEW JSON probably writes and reads enums as numbers, not names.
  - Labels with spaces (`not run`) cannot be C# identifiers.
  - Unflatten matching is case-sensitive.
- **Recommendation:**
  - Add a wire-contract table per type: field, JSON type, G type, enum values, required or optional.
  - Use one envelope (`{schemaVersion, ok, error:{code,message}, payload}`) or `out` parameters.
  - Add a refnum-free "Registry Entry Wire" type, matched back by definition index.
  - Fix a naming rule and an enum encoding.
  - Pin the serializer and its settings (no escaping of non-ASCII).
  - In S1, test both JSON directions, enums and non-ASCII text.

### P-B2 / T-B1. A .NET node cannot be pointed at a DLL path at run time
- **Lines:** file 25; Component 2.
- **Discrepancy:**
  - .NET nodes bind their assembly at edit time, so `Engine Path.vi` cannot choose a versioned folder at run time.
  - If the assembly identity stays the same across releases, a second load in one LabVIEW session returns the assembly already loaded.
  - Changing `AssemblyVersion` every release may relink the nodes and dirty the frozen Tier B VIs (unverified).
  - The location of the development and CI copy of the DLL is not stated.
- **Recommendation:** choose one of two designs:
  - static binding by relative path to `Engine\<version>\`, dropping `Engine Path.vi`;
  - documented reflection loading (`Assembly.LoadFrom` and `MethodInfo.Invoke`).

  Set an `AssemblyVersion` policy, state where the DLL lives in development and CI, and make loading and in-session upgrade a pass/fail item in S1.

### P-B3 / T-B2. The frozen public API has no connector panes, and strict step VI references cannot take child-class terminals
- **Lines:** files 29–33. Related: Components 4 and 5.
- **Discrepancy:**
  - Assertion helpers: numeric types, float tolerance, range bounds and message templates are undefined.
  - Argument helpers: input types, `Arg to Enum` typing, `Table to Maps` output type, accepted number formats.
  - The `Add Step` keyword enum values, including whether an "Any" value exists.
  - Step Context accessor output types.
  - The strict refnum type in Registry Entry has to name `LUnitBDD World`, but step VIs carry `MyProject World` terminals. There is no covariance, so the wire into `Add Given.vi` breaks (high confidence, unverified). This is the same finding as Stage 7's K2.
- **Recommendation:**
  - Add a connector-pane table per public VI, with message templates.
  - Make the step template take `LUnitBDD World` terminals and cast with To More Specific Class.
  - Add the explicit check to S3, and record the outcome before M3.

## Major

| # | Finding | Lines | Recommendation |
| --- | --- | --- | --- |
| P-M1 | File boundary given as folders and globs; several needed files are missing: key file, `.gitattributes`, `.gitignore`, `global.json`, `nuget.config`, AIXML files, a `source/` lvproj, class member VIs, fixtures, the template placeholder base class, a spike-results record | throughout | List every file by path; keep globs only for vendored or generated data |
| P-M2 / T-M8 | Output formats not byte-exact: JUnit suite attributes, row-name format, classname path base, Markdown structure, sort order, output locations. The XSD source is unnamed, and common JUnit XSDs reject `testcase` `properties` | files 10–13, 19 | One literal example per output. Fix UTF-8 without BOM, LF, ordinal sort and path rules. Name the XSD (Jenkins schema). Consider `file` and `line` attributes on `testcase` |
| P-M3 | Suggestion algorithm underspecified: tokenizer, expression normalization, case handling, limit | file 8 | Specify all of these and add matcher tests |
| P-M4 / T-N5 | Snippet rules incomplete: number forms, escaping of special characters, keyword for And/But/`*` | file 9 | Specify the rules. Use the library's `CucumberExpressionGenerator` if the pinned version has it |
| P-M5 / T-M7 | Line endings and BOM not fixed, so `autocrlf` on Windows runners breaks byte-for-byte golden tests and the `git diff` gate | files 11, 12, 19, 41 | Add `.gitattributes` (`-text` or `eol=lf`); renderers emit LF, UTF-8 without BOM |
| P-M6 | Tag rules have no owner: built-in `@skip` and `@wip` enforcement, empty expression, empty `LUNITBDD_TAGS`, what counts as an invalid config value, requirement-ID dedup and prefix, `report_dir` base | files 6, 28 | Write the rules down, with error codes and tests |
| P-M7 / T-M13 | Check design open: narrowing rule, committed vs local ini, code-page warning owner, unassigned findings, assertion-scan method, g-cli vs LabVIEWCLI, argument and exit-code VIs | file 34 | Choose the launcher. Add a table mapping each finding to its detector and message |
| P-M8 / T-N1 | Error codes: default 5406 means two things; 5402–5404 and 5408 unused; 5409 has two paths; Call By Reference errors unmapped. The error file is LabVIEW's XML format, read only at startup | files 24, 28, 36 | Add an error table (code, raised by, reported where, template). State the XML format and that a restart is needed |
| P-M9 | Spike outcomes not fed back: LUnit assertion VI unnamed, no file for the LMock bridge, LVPM format, package versions | 1359–1360, 1453–1474 | Add an M0 exit criterion "update this plan with S1–S7 results". Add an LMock bridge file entry with both variants |
| P-M10 / S5 / T-M15 | Milestones not testable: all G tests sit in M5; file 37 split across M4 and M5; files 42 and 47–49 unassigned; `labview.yml` and `engine.yml` listed twice; no mass compile before M5 | 1555–1572 | Split file 37 by area into the milestone that adds the code it tests. Write an exit check per milestone. Every file appears exactly once |
| P-M11 | Versioning values and their source of truth missing | files 2, 24, 25 | Initial values, one source of truth, a check that both sides match |
| P-M12 / T-N6 / S3 | C# build open: conditional Cucumber.Messages, ILRepack tool and version, key handling, xUnit version, `InternalsVisibleTo`. "Warnings as errors" conflicts with file 2. Tests do not run against the merged DLL | files 2, 3, 14 | Pin every PackageReference. Specify ILRepack and key settings. Add a smoke test against the merged DLL. Align the Verification Plan |
| T-M6 | CA analyzers are off by default on net48; the rules need `EnableNETAnalyzers` and `.editorconfig` severities | file 2 | List the MSBuild properties. Add `engine/.editorconfig` |
| T-M5 / S1 | "No exception reaches LabVIEW as 1172" overclaims: load and type-init failures happen before any catch runs | file 4 | Narrow the claim. Map node errors to 5406 with the original text |
| P-M13 / T-M10 | Planner and matcher edge cases: ID generator (golden tests need the incrementing one), duplicate expressions, custom parameter types, keyword-mismatch rule, BOM, missing file. `{string}` capture group; culture-dependent `{float}` regex (unverified) | files 6, 7 | State each rule. Build the parameter registry with InvariantCulture. Define `{string}` without quotes. Add tests |
| T-M9 | Upstream expression and tag test data are YAML with typed expected values; Gherkin data is NDJSON messages | files 14, 16, 20 | Add YamlDotNet and Messages to the test project. Define how typed values compare to raw strings |
| T-M11 | The engine DLL handoff from `engine.yml` to `labview.yml` is not possible across workflow runs | files 40, 41 | Build in a first job of `labview.yml` (`needs:` plus artifacts), or call a reusable workflow |
| T-M12 | Windows containers on GitHub need explicit `docker run` (job `container:` is Linux-only); host and image OS builds must match; `windows-latest` is Server 2025; runner label not named | files 40, 41 | Pin runner labels. Write the `docker run` with mounts. Add the OS-build match to S5 |
| T-M14 | Mass compile does not fail its exit code on broken VIs, and it re-saves VIs | Verification Plan | Name the exact command and how failure is detected, or use a VI Server broken-state check |
| P-M14 | Fake engine fixtures, constructor and timing and locale pass rules unspecified | files 26, 37 | Define the layout and constructor. List the fixtures. Make timing report-only in CI or give a tolerance |
| S2 | "DLL loaded matches DLL tested" not established | file 2 | Calibrate the claim, or test the merged DLL |
| S4 / P-N6 | Mass-compile step missing from `labview.yml` | file 41 | Add the step |
| S6 | Typedef names differ between files 5 and 23 | files 5, 23 | One name per type; mark types that exist on one side only |
| S7 / P-N1 / T-M15 | File 47 says Create for the document under review; fate of `design_draft.md` and `concepts_brief.md` unstated | file 47 | Mark it Modify or drop it. State what happens to the root files |
| S8 | `egm-lite cycles` undefined | 1557 | Use plain wording, or define it |
| S9 | LVPM optional-dependency hedge has no fallback | file 39 | State both branches of the S7 outcome |

## Nits

| # | Finding |
| --- | --- |
| P-N2 | `EngineInfo()` takes no input |
| P-N3 | Friend declaration needed for community-scope `Create.vi` |
| P-N4 | Run log truncation, temp file name and cleanup, report dir creation |
| P-N5 | Rewrite "stale `steps.md` test" as "Check regenerates identical bytes" |
| T-N2 | Temp file name ending `.xml` may be ingested; consider `File.Replace` through .NET |
| T-N3 | Config Read Key needs `read raw string?` = TRUE for Windows paths |
| T-N4 | Name the period-decimal mechanism (`%.;` or `use system decimal point` = FALSE) |
| T-N7 | Test-name notation in file 10 differs from Component 8; `permissions: checks: write`; fork PRs; publish pattern double-counts LUnit and LUnit-BDD files |
| S10 | Conditional Cucumber.Messages reference (also P-M12) |
| S11–S17 | Subjective size words; "five-minute walkthrough"; vague fragments; redundant estimate caveat; "no culture" should be "invariant culture"; unexplained "option C"; "Plan Step status" should be "Step Status" |

## Spike additions requested

- **S1:**
  - JSON in both directions, enums, `\u` escapes and bytes above 0x7F;
  - refnum rejection by Flatten To JSON;
  - versioned-folder load and in-session upgrade;
  - the System.Text.Json or Messages dependency chain under ILRepack;
  - `{float}` culture behavior.
- **S3:** strict refnum with child-class terminals.
- **S5:** whether the NI 2026 Windows image exists, its base OS build, and matching to the host runner.
- **Other:** that `Cucumber.CucumberExpressions` and `Cucumber.TagExpressions` are current official NuGet packages.

## Gate

Uninterrupted mode, so there is no Stage 9 gate. Findings are consolidated in `consolidated_review_report.md`.
