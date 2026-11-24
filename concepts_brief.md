# LUnit-BDD
* **Author:** Niko Naredi-Rainer
* **Date:** 2026-11-24

## Overview

LUnit-BDD is an open-source (MIT), Windows-only VIPM package. QA team members write Gherkin `.feature` files, and LabVIEW developers implement the steps as registered step VIs. Each feature file runs as one ordinary Astemes LUnit 2.x test: a `Run Feature.vi` method, created once from a template, runs every scenario in the file. There is no binding generator and no Sync in v1. The official Cucumber .NET libraries do parsing, tag expressions and Cucumber Expressions. Step matching runs in the same C# shim but is project-written code, because no official standalone .NET matcher exists (unverified). All of it sits behind one G interface with plain LabVIEW types, so a pure-G engine can replace it later. A generated step catalog lets QA find and reuse existing steps without opening LabVIEW. Development happens in LabVIEW 2026, the pilot runs on LabVIEW 2026 64-bit, and the public package keeps a LabVIEW 2020 SP1 minimum through Save for Previous Version. One developer steers, and Claude with labview-mcp does much of the implementation. v1 succeeds when one real company project runs its acceptance tests on it.

The problem is that LabVIEW has no usable acceptance or integration test framework. The closest package, SAS Approval Tests (`sas_lib_approval_tests`), does snapshot and approval testing, not behavior specification.

The source design document (`LUnit-BDD Design Document.md`) predates every decision in "Resolved". It describes a pure-G parser, NI Linux Real-Time support, one generated method per scenario with a generator and Sync, a hand-written Cucumber Expressions subset compiled to PCRE, and a 5 to 6 person-week estimate based on all of these. It does not mention QA as an audience or the step catalog. Where the two conflict, this brief follows the decisions.

## Analysis

### Reviewer status (round 2)

| Lens | Role | Status |
| --- | --- | --- |
| `egm-design` | Skeptical Architect Brainstormer | completed |
| `egm-codebase-details` | Technical Accuracy & Reuse Brainstormer | completed |
| `egm-zoom-out` | Simplicity & Scope Brainstormer | completed |
| `egm-comprehension` | Naive Reader Brainstormer | completed |
| `egm-implementation-readiness` | Implementation Readiness Brainstormer | completed |
| `egm-structural` | Document Structure Brainstormer | completed |
| `egm-inventive-catalyst` | Inventive Catalyst Brainstormer | completed |

The repository still contains only the design document and this brief. No lens could check claims against code. Every claim about the internals of LUnit, LabVIEW 2026, VIPM, labview-mcp or the Cucumber .NET packages is unverified.

### Round-1 findings: status

| Round-1 finding | Status after the new decisions |
| --- | --- |
| Failure detection cannot work as written (Blocker) | **Still valid, and worse under option A.** A plain LUnit assertion that fails in scenario 7 now fails the whole feature row and cannot be traced to a scenario. Still open as decision 2. |
| Hand-written `{string}` regex subset is wrong (Blocker) | **Resolved** by decision 9 (official Cucumber Expressions library). Residues: the raw-regex dialect and argument locale (below). |
| Outline pickles cannot be selected by name (Blocker) | **Resolved for v1:** `Run Feature.vi` runs every pickle. It returns with tag or `path:line` focus and with option C, so the engine output keeps the AST node id per pickle. |
| QA cannot finish their own loop (Blocker) | **Resolved for scenario edits** by decision 11. **Changed:** a new feature file still needs a developer to create its method, and a feature file with no method silently never runs. Undefined steps need a developer by nature. |
| Step catalog has no design (Blocker) | **Still valid, changed.** The generator-owned registration VI from round 1 is no longer available, because there is no generator. The inheritance-visibility problem now depends on how a feature maps to its step class. |
| Source document describes a different project (Major) | **Still valid and larger.** See "Stale material" below. |
| Load-bearing LUnit and LabVIEW claims unverified (Major) | **Still valid, list changed.** Dropped: discovery two levels deep in `Scenarios/`, run-arrow single-scenario runs, name sanitizing, registry cache invalidation (moves into .NET as engine state). Kept: discovery rule, connector pane, `0x8`, LabVIEWCLI exit codes, license, message length. New: see S2. |
| labview-mcp lossy regeneration (Major) | **Still valid, smaller.** No generator means little VI scripting. New risk: labview-mcp emitting constructs that 2020 does not have. |
| Step Context is a public schema (Major) | **Still valid, unchanged.** |
| .NET loading unverified (Major) | **Still valid and now on the whole runtime path.** "Object traversal" is resolved if the engine returns one serialized result per call. New: the 2026 hosted runtime, dependency closure, encoding, upgrade locks. |
| QA gets nothing actionable (Major) | **Still valid and more urgent.** Under option A the failure message text is the only scenario-level location in LUnit. |

### Critique first: defects in the current design

**Blocker: no scenario-level result reaches any machine-readable output** (all seven lenses). Under option A, the LUnit row and the JUnit test case are `<Feature class>.Run Feature`. When 1 of 20 scenarios fails, CI shows one red row named after a VI. Round 1 also proposed dropping the Cucumber JSON sidecar because "JUnit XML covers CI", which was true only with per-scenario methods. Together, the two choices leave:
- no carrier for `@REQ-123` tags, so requirement tracing is gone;
- no CI view that says which scenarios passed. Whether LUnit's JUnit output includes all assertion messages, only the first failure, or passing messages at all, is unverified;
- the success criterion "every failure showing step text, file and line" resting entirely on assertion text.

Reviewers agree that v1 must write its own per-scenario result. They disagree on the format; see open decision 5.

**Blocker: scenario isolation inside one feature is undefined** (design, implementation-readiness, comprehension, codebase-details, zoom-out). `Setup.vi` now runs once per feature, so every scenario in the file shares its resources. The by-value World copy resets private data, not what sits behind references (instrument sessions, DVRs, queues) or the physical state of a device. Nothing yet defines:
- whether the error wire is cleared between scenarios;
- what happens when `Setup.vi`, `Before Scenario.vi` or `After Scenario.vi` fails;
- whether `After Scenario.vi` receives the outcome;
- what `Run Feature.vi` returns on `error out`, and whether LUnit treats a test's error as "error" rather than "failed" (unverified);
- what happens when a step hangs. One hung step now blocks every remaining scenario, and any LUnit per-test timeout (unverified) covers the whole feature;
- what a feature whose scenarios are all filtered out reports. A zero-assertion test may pass, fail or warn in LUnit (unverified), and a green row that ran nothing misleads.

**Blocker: the feature-to-method binding has no owner** (design, implementation-readiness, comprehension, structural, zoom-out). "Created once from a template" does not say:
- which class `Run Feature.vi` lives on (one Test Case class per feature, or one class holding many `Run <Feature>.vi` methods);
- how it learns its feature path (a constant, the class name, a folder glob);
- which step registry applies to the feature, which the catalog's "features that can see this step" needs;
- how Check reads that mapping without VI scripting;
- what happens to a `.feature` file that no method claims. It never runs and nobody notices.

The class layout also decides concurrency: if LUnit's parallel runner gives each class its own thread (unverified), one class per feature runs hardware features concurrently, and one class per project runs them serially.

**Blocker: the engine interface is undefined, and as listed it is chatty and stateful** (design, codebase-details, zoom-out, implementation-readiness, inventive-catalyst, structural). Open decision 4's candidates include "compile registry, handle out" and "match step" per step.
- A handle is .NET state crossing the interface under another name, which conflicts with decision 9's "no refnums". A G port would have to reproduce a stateful object model, and the handle's lifetime under parallel runners and across IDE runs is undefined.
- Matching depends only on step text and the registry. Compiled pickles already have placeholders substituted and Backgrounds prepended, so every step text is known before the first step runs. A per-step call buys nothing. Per-call overhead is probably small next to hardware steps (unverified). The real cost is the handle and the chatty shape.
- The brief contradicts itself: Suggested patterns says "no abstract parser class (YAGNI)", and open decision 4 says "an abstract class is now justified".

**Blocker (carried): the failure-detection mechanism is still undesigned** (all lenses). Option A makes the answer narrower, not optional. If helpers call LUnit, a plain assertion failure in one scenario fails the feature row while every scenario record says passed. Reviewers now agree on the error wire only, with `Run Feature.vi` as the only LUnit reporter (decision 2).

**Major: the brief contradicts its own resolved decisions** (structural, comprehension, implementation-readiness, zoom-out). Before this rewrite, the Overview described generated per-scenario methods and `Run Scenario.vi`. The Merits listed "one LUnit test per scenario". The Check hub listed binding drift. The Ideal Final Result listed bindings as generated artifacts. Open decision 1 talked about "before any generated VI exists". This rewrite fixes them. The draft must not carry them forward.

**Major: the raw-regex expression kind has silently changed dialect** (structural, codebase-details, implementation-readiness, inventive-catalyst, design, zoom-out). The source design had "Expression kind: Cucumber Expression, Regex", compiled to PCRE. With matching in .NET, user regexes are .NET Regex. A pure-G engine would use PCRE, and lookbehind, named groups, `\p{}` classes and options differ. The golden suite cannot cover user-written regexes. Adding the kind later is backward compatible; removing it is not.

**Major: argument conversion and locale move into .NET** (implementation-readiness, codebase-details, design). The official library turns `{int}` and `{float}` into typed values. Whether the .NET port uses the current culture is unverified. On a German locale "3.3" could become 33 before G sees it, which brings back the trap the source design avoided.

**Major: text encoding across the .NET boundary is unaddressed** (codebase-details, inventive-catalyst). Feature files are UTF-8, .NET strings are UTF-16, and LabVIEW strings are ANSI-codepage bytes. Matching inside .NET is safe, but step text and arguments returned to G can turn characters outside the codepage into `?`. An argument such as "5 Ω" would reach the step VI wrong, and reports and the catalog would be corrupted silently.

**Major: the .NET dependency closure is the likeliest S1 failure** (codebase-details, design, implementation-readiness). The Gherkin, Cucumber.Messages, Cucumber.CucumberExpressions and Cucumber.TagExpressions packages probably target netstandard2.0 (unverified). If one pulls in `System.Text.Json`, .NET Framework also needs `System.Memory`, `System.Buffers`, `System.Runtime.CompilerServices.Unsafe` and others, which is the classic binding-redirect failure set. LabVIEW has no per-VI app.config, and a package must not edit `LabVIEW.exe.config`. Merging with ILRepack across netstandard dependencies is known to be fiddly. The exact package versions and their dependency trees are not recorded.

**Major: the 2026 hosted .NET runtime may differ from 2020's** (all lenses that addressed it). LabVIEW 2020 SP1 hosts CLR 4 only. Whether LabVIEW 2026 can host modern .NET (8+), and which runtime a .NET node uses by default, is unverified. A shim built or tested against a modern runtime would load in 2026 and fail in 2020.

**Major: the CLI fallback no longer covers the engine** (structural). The bundled `gherkin` CLI parses. It does not match Cucumber Expressions or evaluate tag expressions. If the merged shim will not load, there is no fallback for matching, so S1 now gates the whole runtime.

**Major: the 2020 floor can drift without anyone noticing** (cost of decision 10; all lenses). Every unverified point in open decision 11 compounds with each day of 2026-only development. New items this round:
- LUnit 2.x's own minimum LabVIEW version is unverified. If it is above 2020 SP1, the floor is moot.
- labview-mcp may emit nodes newer than 2020, and nothing checks it.
- 2026 source cannot be opened by contributors on 2020 to 2025, which is a barrier for a public MIT project.
- VIPM sets a package's minimum from the LabVIEW that builds it (unverified for VIPM 2026), so a 2020-minimum package built in 2026 either does not build or claims untested compatibility.
- If 2020 incompatibility turns up at release, it lands on VIs already frozen and cleaned up.

**Major: locked .NET assemblies make upgrades unsafe** (implementation-readiness, inventive-catalyst, codebase-details). LabVIEW keeps a loaded assembly locked until it exits. A VIPM upgrade while LabVIEW is open can leave new VIs next to the old DLL. A wrong-version load is invisible, and error 1172 does not say which assembly failed.

**Major: persisted public artifacts have no versioning policy** (implementation-readiness, structural). These get copied into or linked from user repositories: `Run Feature.vi` copies, the step VI connector pane, Step Context, the Add helper inputs, the World base class, error codes, ini keys, the catalog and report formats. Template changes never reach existing copies. If the template diagram holds more than one call, every user copy goes stale when the library changes.

**Major: moving from option A to option C changes test identities** (implementation-readiness). When per-scenario methods arrive, JUnit test names change, which breaks CI history and any requirement tool keyed on test names, unless the names are chosen now.

**Major: "official Cucumber .NET libraries" for matching is an overclaim** (comprehension). Gherkin, Cucumber Expressions and tag expressions have official .NET ports. Step matching (candidate list, ambiguity, near-miss suggestions, keyword hints) is project-written C# and needs its own test suite, which the official test data does not cover.

**Major: running one scenario is unspecified and has traps** (comprehension, design, implementation-readiness). "`@focus` in config" does not say whether `@focus` is a tag in the file or a tag expression in config. A committed `@focus` or a committed narrowing ini quietly makes CI run one scenario and stay green. LabVIEW reads environment variables at launch (unverified), so an environment variable is a poor IDE route, and an ini file is a poor CI route.

**Major: long assertion lists bury the failure** (comprehension, zoom-out, design). 20 scenarios with 8 steps give 160 assertion messages in one row. Whether the LUnit UI and JUnit XML handle about 300 assertions per test is unverified.

**Major: a hang or crash cannot be attributed** (codebase-details). If a feature test hangs or LabVIEW crashes, LUnit shows one unfinished row and nothing says which scenario or step was running.

**Major (carried): Step Context is a public schema that v2 will break** (implementation-readiness). Unchanged. Pilot step VIs will pin it.

**Major (carried): labview-mcp's lossy regeneration**, now smaller in scope (design, implementation-readiness, inventive-catalyst, structural). Still affected: LVOOP overrides, .NET nodes, templates, typedefs, and whether VI tags survive regeneration (S0). `Run Feature.vi`'s core will be the largest G diagram, and each regeneration resends it whole.

**Major (carried): QA gets nothing actionable from undefined steps and failures** (comprehension, all others in part). The undefined-step snippet is a developer stub, there are no near-miss suggestions, and error text is written for developers. The glossary gap has grown: pickle, World, binding, sidecar, AST node id, golden test, VI scope, run arrow, project overlays, Check, option A/C, Tier 0/1, S0 to S4, labview-mcp, AIXML, g-cli, Steps.vi.

**Nit: numbering collides** (structural). "Resolved decision 9" and "open decision 9" are different items. Adopt the D#, Q#, S#, G#, NG# scheme in the draft. Resolved decision 3 is superseded in scope by resolved decision 9 and should be folded into it in the draft's decision log.

**Nit: CI needs a licensed LabVIEW 2026 64-bit runner** for Check and the catalog (comprehension, zoom-out). QA's catalog freshness depends on it. Confirm it exists.

**Nit: the package should say what it was tested on** (comprehension). Until the 2020 gate passes, the package description and release notes should say "verified on LabVIEW 2026 64-bit only".

### Stale material in the source document (for the rewrite)

Rewrite rather than patch (structural, comprehension, zoom-out, implementation-readiness):
- **Summary** (both paragraphs); **Goals** bullets "Pure G at runtime", "One LUnit test per scenario" and "Only adding, removing or renaming scenarios needs regeneration"; the Target line.
- **Concept mapping rows:** Feature (generated class), Scenario (generated method), Outline (one generated method), Pickle ("produced by the G compiler"), Background, `parsers.parse` and `parsers.re` ("compiled to PCRE"), Tags ("evaluated by Run Scenario.vi"), generate and `--generate-missing`.
- **Architecture:** "design-time tools only create the binding" and `Run Scenario.vi` as hub.
- **Gherkin parser and pickle compiler:** the whole section, including Pipeline, Caching and Conformance. The Data model table moves into the engine interface contract.
- **Scenario binding:** the whole section (class layout, generated test method, VI name sanitizing, binding key in VI tags, outline handling, regeneration table). Keep a short "future option C" note.
- **Matching** step 3 (PCRE) and the **Cucumber Expressions (v1 subset)** table.
- **Runtime:** the opening sentence and Lifecycle steps 2 and 3. **The World:** "per-test resources" now means per feature.
- **Tooling:** Generate and sync bindings; VI-scripted step snippets; the Check bullets for missing or orphaned methods and duplicate scenario names.
- **Real-Time** section; **Risks** rows 2, 3, 4 and 6; **Spike** items 2 and 3; **Roadmap** items 2 to 4; the 5 to 6 week estimate.
- The open-questions block (old name, checkbox format), to be replaced by the decision log.
- The three spellings of the name (LVBDD, Lunit-BDD, LUnit-BDD), and the `LVBDD` prefix in tags, environment variables, the ini file and `LVBDD.lvlib`.

### Merits

- One LUnit test per feature keeps the LUnit UI, project overlays and JUnit XML usable with no generation at all.
- Interpreting Gherkin at run time removes regeneration from v1 entirely.
- Explicit registration with static references keeps step VIs in the build dependency tree, and the registry array sent to the engine is also the catalog's input.
- Moving text logic into C# puts most of the hard code where Claude writes and tests it cheaply with real diffs.
- Locale-independent number conversion avoids a real trap with German and Swiss locales, provided it stays in G (see above).
- The official `cucumber/gherkin`, `cucumber-expressions` and tag-expressions test data make a golden suite at the interface cheap.

### Inventive contradictions and proposed resolutions

| Contradiction | Accepted today as | Resolution proposed by reviewers | Cost |
| --- | --- | --- | --- |
| One LUnit row per feature vs. per-scenario reporting and requirement tracing | One JUnit test case per feature; "move to option C" | **Segmentation of the report channel.** `Run Feature.vi` writes its own per-scenario result: one `testcase` per pickle, the Examples row in the name, tags as properties, step text and `file:line` in the failure text. CI merges it with LUnit's file (most CI tools accept several JUnit files by glob; unverified for the pilot's CI). Test case names match what option C would generate, so an upgrade changes nothing in CI. Option C is then needed only for run-arrow single-scenario runs. | A second result source that must agree with the LUnit row; file I/O in the runner; a report folder to configure and clean. |
| Per-step .NET calls vs. speed and a small G port | "Measure per-step overhead in the spike" | **Preliminary action: one stateless plan call per feature.** Inputs: feature path, registry as plain arrays, tag expression, options. Output: a Feature Plan typedef with every pickle and every step already resolved (definition index and raw arguments, or undefined or ambiguous with candidates and nearest expressions). Execution then runs in pure G. Check is the same call without execution, so runtime and Check cannot disagree. A plan is serializable, which is also the future built-application path. | All steps of all pickles are matched up front, including filtered ones; definition indices are valid only for the registry that produced them. |
| Swappable engine vs. .NET doing everything | Four candidate operations, one returning a handle | **Segmentation plus intermediary.** The seam is a few pure functions on plain data, no handle. Wire format: the shim returns one JSON document shaped like the G typedefs, decoded with Unflatten From JSON. The G typedefs are the contract; the JSON stays private to the .NET child. Optionally a Fake child returning canned plans lets `Run Feature.vi` be tested without .NET (inventive-catalyst). The golden suite runs both in `dotnet test` and at the G interface. | The typedef becomes a versioned internal contract; Unflatten From JSON behaviour on enums, empty arrays and non-ASCII text is unverified. |
| Develop in 2026 vs. ship for 2020 SP1 | Save-back assumed, checked before public release | **One mechanism keeps the floor honest: the release is built and tested in a 2020 SP1 VM**, from source saved back from 2026, and the framework's own suite must pass there. Early warnings: a Save for Previous attempt on the S0 skeleton (needs no 2020 install; the dialog lists what it cannot convert), and optionally a text lint on AIXML that rejects node types newer than 2020 (unverified that AIXML exposes node classes clearly). Shim targets CLR 4. | A 2020 VM and licence; a save-back step per release. |
| QA adds feature files vs. each feature needing a developer-made method | Not addressed | **Separation by condition, moved to file level.** Either a dynamic-dispatch `Features.vi` on the BDD Test Case that returns a folder glob (design), or one `Run Unclaimed Features.vi` that runs every `.feature` no method claims (zoom-out, inventive-catalyst). A new feature file then runs on the next CI run with no LabVIEW change. Check fails on files claimed twice or by nobody. | One large LUnit row until bound (the per-scenario result covers CI granularity); claim-list correctness must be checked. |
| Fresh state per scenario vs. Setup once per feature | Before/After Scenario hooks; World is the Test Case copied by value | **Cheap dispensables: the World is a separate class**, not a Test Case. `Run Feature.vi` creates a fresh World per pickle (from the state after Before Feature, or through a `Create World.vi` override). Feature-lifetime resources (instrument sessions) come from Before Feature or Setup as a fixture. Step VIs stop being Test Case methods, so they can be public and LUnit never runs them as tests (unverified that discovery ignores non-Test-Case classes). Plain LUnit assertions are out of reach inside steps. | One more class and two lifetimes (per-feature fixture, per-scenario World) for users to learn. |
| Plain LUnit assertions in steps vs. one LUnit test spanning many scenarios | D1 open | **Inversion: error wire only.** Helpers never call LUnit; `Run Feature.vi` is the only reporter. With a separate World class, assertions are mostly out of reach anyway. | Developers lose a familiar API in steps; a step that clears its error hides the failure. |
| .NET doing matching vs. developers debugging why a step did not match | Not addressed | **Blessing in disguise: the plan always carries diagnostics** (nearest three expressions, all ambiguous matches, keyword-mismatch hints), and a plain-text `Explain Plan.vi` renders them for developers and QA alike. | A little C# and plan size. |
| Assembly file locks vs. VIPM upgrades | Listed as risk | **Cheap dispensables: versioned install path or DLL name** (`LUnitBDD\Engine\1.0.0\` or `LUnitBDD.Engine.v1.dll`); an engine-info call reports implementation, versions and load path, and Open compares interface versions. | Old folders accumulate until LabVIEW restarts; path updated per release (script it). |
| Shared steps by inheritance vs. a flat QA catalog | Open decision 6 | **One shared World or step class per project in v1**, documented as the rule. The flat catalog is then correct by construction. | Large projects lose per-area scoping until v2. |
| UTF-8 feature files vs. ANSI LabVIEW strings vs. UTF-16 .NET | Not addressed | **Extraction: the shim reads feature files itself by path** and returns UTF-8 bytes (U8 array) that G passes on unconverted; reports and the catalog are written as bytes. Check warns on characters outside the system codepage. | Some text may display wrongly in the LUnit UI. |

Round-1 contradictions: the error-wire row stands and is now forced. The catch-all row is resolved by option A for scenarios and deferred as option C. The tag-driven registration row is changed: it needs a generator, which v1 no longer has, so reviewers now recommend against it. The catalog-from-Check row stands. The data-format seam row is changed: the seam is now a resolved plan, not just pickles, and the wire is typedef-shaped JSON, not Cucumber Messages NDJSON decoded in G. The labview-mcp segmentation row is strengthened by decision 9. The keyword-matching row is still open but cheaper, since Cucumber Expressions matching is keyword-agnostic by nature.

### Suggested patterns

- **Error cluster as the only failure channel.** Pending already uses it, and LabVIEW developers already understand it.
- **One stateless plan call per feature behind G typedefs.** No .NET object outlives a call; any cache inside the shim is keyed by content and invisible to callers.
- **Raw strings across the boundary.** The engine returns captured arguments as text plus parameter-type name; conversion stays in G, locale-independent.
- **The headless Check as hub.** It handles:
  - parse errors and expression errors
  - undefined and ambiguous steps, with the three nearest expressions and keyword-mismatch hints
  - feature files claimed by no method or by more than one
  - a committed `@focus` or a committed config that narrows the run
  - plain LUnit assertions inside step VI hierarchies (warning; see decision 2)
  - the catalog
  - an undefined-step backlog grouped across features, as the developer work queue
  - `@wip` scenarios reported as warnings, not failures
- **Step Context as a by-value class with accessors**, so new fields never change the connector pane.
- **Thin template copies.** `Run Feature.vi` is one call into a vi.lib VI plus at most a path constant, so behaviour ships through vi.lib and never needs edits to user copies.
- **A decision log with IDs** (G#, NG#, D#, Q#, S#), so each decision lives in one place.

### Secondary trade-offs

- **Error-wire failures:** a developer who clears errors inside a step hides the failure. Document it.
- **Per-scenario result file:** reintroduces a sidecar, simpler than Cucumber JSON, and two result views that must agree.
- **Batch planning:** wasted matching of filtered pickles; no dynamic registry changes mid-run (already forbidden).
- **Separate World class:** one more class and hook plumbing to reach per-feature resources.
- **One step class per project:** flat catalog and serial execution, at the cost of per-area scoping.
- **More .NET:** removes hand-written G and the `{string}` bug, but adds load risk, makes a future G port implement Cucumber Expressions and tag expressions too, and puts the whole runtime behind S1.
- **No raw regex in v1:** some steps need awkward Cucumber Expressions until a portable regex kind returns.
- **Committed catalog:** diff noise on every registry change.
- **Agnostic matching:** more ambiguous matches, contained by Check.
- **Option A:** no single-scenario run from the run arrow; long assertion lists per row.
- **Skip-after-cleanup-failure:** safer for hardware rigs, but one bad `After Scenario.vi` hides the results of the rest of the feature.

### Ideal Final Result

- **QA:** writes or adds a `.feature` file in VS Code, checks phrasing against a committed `steps.md`, and pushes. It runs on the next CI run with no LabVIEW change and shows up in CI as one row per scenario and Examples row, tagged with requirement IDs. A failure reads as plain text: feature, scenario, row, step text and line, expected versus actual, or the nearest existing steps.
- **Developer:** writes one step VI and one Add line with a description and an example. The plan, Check, the catalog and the report all derive from that.
- **Framework:** LabVIEW does only what only LabVIEW can do: hold the registry, call step VIs and talk to hardware. Everything that is text in and text out runs in one stateless .NET call per feature, behind a typedef contract that a G engine can satisfy by passing the same golden tests. Failures travel on the error wire. The 2020 floor is true because the release is built and tested there. labview-mcp writes only VIs that nobody lays out by hand.

## Goals vs. Non-Goals

### In-Scope Goals

- **Run Gherkin as LUnit tests:** QA-authored standard Gherkin runs as Astemes LUnit 2.x tests, one test per feature file, in the IDE and from CI through the LUnit CLI and JUnit XML.
- **Steps as LabVIEW VIs:** developers implement steps as registered step VIs with a fixed contract.
- **Engine behind one G interface:** parsing, tag expressions, Cucumber Expressions and matching in a .NET shim behind plain LabVIEW types, verified by golden tests from the official test data plus a project-owned suite for matching.
- **Per-scenario results:** a machine-readable per-scenario result (with tags) that CI can display, in addition to the LUnit feature row.
- **Scenario isolation:** a failing scenario does not stop the others, with stated rules for hook failures.
- **Step catalog:** generated from the registry and readable by QA without LabVIEW, kept fresh by CI.
- **Actionable messages for QA:** undefined-step and failure messages QA can act on, including near-miss suggestions and a QA-facing failure view.
- **A failure-detection design** in which the per-scenario result and the LUnit result never disagree.
- **Measurable success bar.** Proposed criteria, to be adjusted to the pilot:
  - Gate 1 (pilot): installed from the built VIPM package on LabVIEW 2026 64-bit
  - at least 5 features and 20 scenarios, at least half written by QA
  - at least 3 QA scenarios implemented by reusing catalog steps
  - Check, LUnit CLI and the result files running in CI on every merge for 4 weeks
  - the catalog regenerated on every merge
  - every failure showing feature, scenario, Examples row, step text, file and line
  - no hotfix that forces users to resave step VIs
  - Gate 2 (public release): the 2020 SP1 check in open decision 11 passes, or the package states its tested minimum

### Out-of-Scope Non-Goals

- **NI Linux Real-Time**, and any other non-Windows target (decided).
- **A pure-G engine in v1.** It is deferred behind the interface (decided).
- **A binding generator and Sync in v1** (decided, option A).
- **Replacing LUnit or unit tests, or modifying LUnit internals** (source document).
- **A Gherkin editor inside LabVIEW** (source document).
- **pytest-style dependency injection** (source document).
- **Running scenarios inside built applications** (proposed by all lenses that addressed it).
- **Step timeouts in v1.** Proposed by reviewers: document that a hung step blocks the feature and that the CI job timeout is the only guard.
- **Proposed by reviewers unless the pilot needs them:**
  - `@exclusive` and `@resource:` semaphores, and parallel-runner guarantees (serial by class layout instead)
  - `Before Step` and `After Step` hooks
  - the non-strict pending mode
  - VI-scripted Create Step Definition and snippets (Check prints a text snippet)
  - the raw-regex expression kind
  - the registry and feature caches
  - the step-count warning
  - the legacy Cucumber JSON sidecar (replaced by the per-scenario result)
  - testing on LabVIEW versions other than 2026 64-bit before Gate 2

## Alternatives Weighed

- **NI Linux Real-Time support.** Rejected by author: Windows only. This removes the reason for "Pure G at runtime" and the RT spike items.
- **Pure-G Gherkin parser for v1.** Rejected by author: deferred behind a swap seam in favor of the official .NET Gherkin parser. A hand-written scanner, parser and compiler was the largest work item in the source roadmap.
- **Walking the .NET Gherkin object graph from G with property nodes.** Proposed by reviewers to reject, and dominated by a shim that returns one serialized result per call. Property-node traversal is slow, verbose, leaks references, handles generics poorly, and is hard for labview-mcp to generate.
- **Hand-written Cucumber Expressions subset compiled to PCRE in G** (source design). Proposed by reviewers to replace with the official `Cucumber.CucumberExpressions` .NET library (codebase-details, design, inventive-catalyst). The subset already contains the `{string}` grouping bug. The counter-position (implementation-readiness, zoom-out) keeps a corrected, table-driven G translator, so .NET stays at load time and matching stays in one regex dialect. Resolved by author: use the official .NET library behind the swappable engine interface; the hand-written G subset is rejected for v1.
- **Official .NET tag-expressions library vs. a G tag evaluator vs. plain include/exclude tags.** Settled by resolved decision 9: the official .NET library.
- **Bundled `gherkin` CLI, reading NDJSON from stdout.** Proposed in round 1 (zoom-out) as the fallback if the assembly will not load. Round 2 (structural): it covers parsing only, not matching or tag expressions, so it is no longer a full fallback. Keep it only as a parse-only fallback, with matching then needing G.
- **One method per feature (`Run Feature.vi`, no generator; zoom-out Tier 0).** Chosen by author for v1. It removes all binding drift, and v1 doesn't need the generator or Sync. The cost is per-scenario JUnit rows and running a single scenario from the run arrow.
- **One generated method per scenario (source design).** Rejected by author for v1: a new or renamed scenario doesn't run until a developer runs the generator in LabVIEW, and renamed scenarios leave orphaned VIs. It also needs the most VI scripting, which is the part hardest to build with labview-mcp.
- **Per-scenario generation, create-only (zoom-out Tier 1).** Rejected by author for v1, for the same reason as the source design, minus the delete and rename dialogs.
- **Catch-all `Unbound Scenarios.vi` plus headless Sync (option C).** Deferred by author: the upgrade path from option A if the pilot needs per-scenario CI rows. A's `Run Feature.vi` is the catch-all, so the upgrade only adds VIs.
- **LUnit parameterized or dynamic tests instead of generated methods.** Proposed by reviewers (inventive-catalyst) as a one-hour spike check. Now relevant only to option C.
- **Per-step match calls vs. one plan call per feature.** Proposed by reviewers (design, codebase-details, zoom-out, implementation-readiness, inventive-catalyst) to plan per feature. Per-step matching only pays off if a step could change later step text, which Gherkin does not allow. Structural keeps per-step Match with a batch call in reserve if S1 shows high overhead; comprehension keeps a per-step Match with a registry handle and a documented lifetime.
- **Abstract engine class vs. a set of facade VIs.** Class: structural, inventive-catalyst (with a Fake child for testing), implementation-readiness, codebase-details, comprehension. VI set: zoom-out and design, because the swap is a replacement, not runtime selection, the operations are stateless, and LVOOP is the riskiest thing for labview-mcp to generate. Wrapping a VI set in a class later breaks no callers.
- **Typedef-shaped JSON vs. Cucumber Messages NDJSON as the shim's wire format.** Proposed by reviewers to use JSON shaped like the G typedefs and decoded with Unflatten From JSON, avoiding an NDJSON message decoder in G. Codebase-details adds: pass it as UTF-8 bytes.
- **Per-scenario JUnit XML written by the runner vs. Cucumber Messages NDJSON plus official formatters vs. no per-scenario output.** Chosen by author: per-scenario JUnit XML (resolved decision 12). Reviewer positions: JUnit XML: design, implementation-readiness, inventive-catalyst, comprehension, zoom-out (if tracing is needed). NDJSON event stream, flushed before each step, turned into scenario-level JUnit XML and an HTML report by the official formatters: codebase-details (needs Node or a formatter host; .NET ports unverified). No per-scenario output: viable only if the pilot needs neither tracing nor scenario rows.
- **Feature binding: path constant in `Run Feature.vi` vs. naming convention vs. `Features.vi` returning a glob vs. a project-level catch-all for unclaimed features.** See open decision 5.
- **Step VI tags as the source of truth, with a generator-owned registration VI.** Proposed in round 1 (inventive-catalyst, codebase-details). Round 2: all lenses that addressed it recommend against it for v1, because there is no generator to keep the VI tags in sync and S0 may show that labview-mcp drops them. The alternative is `Description` and `Example` inputs on the `Add *.vi` helpers.
- **World and steps in a class that does not inherit LUnit Test Case.** Proposed by reviewers (zoom-out in round 1; all lenses that addressed it in round 2). It removes the protected-scope rule, the public-step check, the protected Call By Reference question, and LUnit assertions within reach inside steps. Under option A, Setup already runs per feature, so the separation costs little. The cost is Before and After Feature hooks to reach World resources.
- **Step Context as a by-value class with accessors instead of a cluster.** Proposed by reviewers (implementation-readiness) to keep the public step contract stable across v2 field additions.
- **Raw regex step definitions in v1.** Proposed by reviewers to cut (structural, codebase-details, implementation-readiness, inventive-catalyst, design, zoom-out), or to declare as ".NET Regex, not portable". Cutting it keeps the swap contract testable.
- **Per-row generated methods for Scenario Outlines.** Rejected in the source document: rows change more often than scenarios, so per-row methods would force regeneration on every table edit.
- **Step registration by naming convention or by scanning VI descriptions.** Rejected in the source document in favor of visible registration code and static references.
- **Upstream LUnit "failed so far" query as the primary failure mechanism.** Proposed by reviewers to make non-blocking: request it in parallel and do not depend on it.
- **Embedding feature text as string constants in built applications.** Proposed by reviewers to defer. If it returns, embed the serialized Feature Plan, which needs neither .NET nor a matcher at run time. Embedding pickles alone no longer removes .NET, because matching runs in .NET.

## Key Decisions & Staging for Next Steps

### Resolved

1. **Name:** LUnit-BDD. One identifier prefix still has to be frozen; see open decision 1.
2. **Platform:** Windows only. NI Linux RT is a non-goal.
3. **Parser:** the official Cucumber .NET Gherkin parser behind a pickle-level seam. A pure-G parser may replace it later.
4. **Audience:** QA authors `.feature` files, and LabVIEW developers implement steps.
5. **Step catalog:** a QA-readable catalog is a v1 must-have.
6. **Distribution:** public, MIT, VIPM.
7. **Success:** one real company project runs its acceptance tests on it.
8. **Delivery:** one person steering, with Claude and labview-mcp doing much of the implementation.
9. **.NET scope (closes open decision 4's scope options):** .NET does everything it can: Gherkin parsing, Cucumber Expressions, tag expressions, and step matching. All of it sits behind one G interface whose inputs and outputs are plain LabVIEW types (no .NET refnums), so a pure-G implementation can replace it later. The interface's exact operations are still open (see open decision 4).
10. **LabVIEW versions:** development happens in LabVIEW 2026, the only version on the build laptop. The pilot project uses LabVIEW 2026 64-bit, so v1 success depends only on 2026 64-bit. The public package keeps LabVIEW 2020 SP1 as its minimum version, reached by Save for Previous Version. **Assumption (unverified, noted by author):** saving back from 2026 to 2020 works. See open decision 11 for what would break this assumption.
11. **Binding model (option A):** one LUnit test method per feature file (`Run Feature.vi`, created once from a template), which runs every scenario in the file. There's no binding generator and no Sync in v1, so QA can add, rename or delete scenarios without any LabVIEW change. The cost: LUnit and JUnit show one row per feature, not per scenario. The method is built so that option C (per-scenario methods plus a catch-all for unbound scenarios) can be added later without changing feature files or step VIs. See open decision 5 for the consequences.
12. **Per-scenario result: JUnit XML.** The runner writes its own JUnit XML next to LUnit's report: one file per feature (`lunitbdd-<feature>.xml`), one `testcase` per pickle, classname = feature, name = scenario plus Examples row, tags (including `@REQ-…`) as properties. The file is rewritten after each scenario, so it stays valid if a run is aborted. Test case names equal what option C would generate, so CI history carries over if option C comes later. Every common CI test view reads it without new tools. Cost: CI shows two JUnit reports per run (LUnit's one row per feature, and this file's one row per scenario). The Cucumber Messages NDJSON stream and the Cucumber JSON sidecar are not in v1; either can be added later as a second writer over the same result data.
13. **Reviewer splits settled by author (accepted as proposed):**
   - *Versioning (open 1):* a `LUnitBDD.TemplateVersion` VI tag on each `Run Feature.vi` copy, plus `schemaVersion` in every emitted JSON, plus an engine interface version checked at open.
   - *Assertion granularity (open 2):* one LUnit assertion per step, preceded by a summary assertion ("3 of 20 scenarios failed: …").
   - *Static check for plain LUnit assertions in step VIs (open 2):* warning, not failure.
   - *Engine interface (open 4):* abstract LabVIEW class with a .NET child and a Fake child for tests.
   - *After Scenario failure (open 5):* skip the remaining scenarios of the feature and report them as "not run: previous cleanup failed".
   - *Class layout (open 5):* one Test Case class per feature file. Check fails on feature files claimed by no class or by more than one, and on classes whose feature file is missing. A new feature file needs a developer to add its class; the README states this.
   - *Focus and configuration (open 5 and 10):* `lunitbdd.ini` is the configuration source, with one stated exception: the environment variable `LUNITBDD_TAGS` overrides the tag expression for CI. Default tag expression: `not @skip and not @wip`. Check fails on a committed `@focus` tag or a committed narrowing filter.
   - *Catalog (open 6):* `steps.md` only; no `steps.json` in v1.
   - *Keyword matching (open 7):* keyword-agnostic, with a Check warning on keyword mismatch; no strict mode in v1. Strict mode can be added later as an opt-in without breaking features.
   - *AIXML (open 12):* committed for Tier A and Tier B VIs; for Tier C (frozen public API) the VI is the source.

The points where reviewers agreed in open decisions 1 to 12 are accepted together with these. What stays open before or during `/egm-draft`: the pilot's CI system and its view on one LUnit row per feature, whether an HTML report is wanted, the error-code block number check, and the spike results S0 to S4.

Note for the draft: resolved decision 3 is widened by resolved decision 9 (the seam now covers the whole engine, not only the parser). The draft's decision log should record 3 as superseded in scope by 9.

### Open decisions to make before /egm-draft

Status: the reviewer splits below are settled by resolved decision 13, and the points where reviewers agreed are accepted. The list is kept as the reasoning record for the draft.

1. **Identifier prefix and version markers.** *Reviewers agree:* display name "LUnit-BDD"; identifier `LUnitBDD` (no hyphen, because environment variables and .NET namespaces reject it) for `LUnitBDD.lvlib`, `vi.lib\LUnitBDD\`, VI tags `LUnitBDD.*`, environment variables `LUNITBDD_*`, `lunitbdd.ini`, the .NET namespace `LUnitBDD.Engine`, and the error-code block. Keep Gherkin-facing built-in tags unprefixed (`@skip`, `@wip`, `@focus`). Freeze before the pilot creates its first feature class. Ask Astemes once whether "LUnit" in a third-party name is acceptable (unverified).
   - *Disagreement on versioning:* most lenses replace "binding format version" with a template version tag on each `Run Feature.vi` copy (`LUnitBDD.TemplateVersion`), plus `schemaVersion` in every emitted JSON and an engine interface version checked at open. Zoom-out drops all binding versioning until option C introduces generated VIs. Design puts one contract version constant on the BDD Test Case.
2. **D1, failure detection.** *Reviewers agree:* the error wire is the only failure channel. Helpers never call LUnit; they set `error out` with a reserved code and put expected, actual and the helper name in the message. `Run Feature.vi` (through its library core) is the only component that reports to LUnit. Invariants: the per-scenario result and the LUnit row never disagree; the row fails if and only if at least one scenario failed; a failing scenario never stops later scenarios. Request the upstream "failed so far" query, but do not depend on it. With error-wire helpers, S4 drops to nice-to-have.
   - *Assertion granularity, disagreement:* one LUnit assertion per step (design, implementation-readiness, codebase-details, which adds a per-pickle summary) vs. one per pickle with the failing step in the message (zoom-out), with a summary assertion first ("3 of 20 scenarios failed: ...") in either case (comprehension).
   - *Static check for plain LUnit assertions in step hierarchies, disagreement:* warn (most lenses), fail (inventive-catalyst), or cut from v1 and document the rule (zoom-out, because it needs VI-hierarchy scripting). With a separate World class it matters less.
   - *Proposed error-code block* (implementation-readiness; the 5000 to 9999 range is shared, so pick a block and document it): 5400 assertion failed, 5401 pending, 5402 undefined step, 5403 ambiguous step, 5404 parse error, 5405 feature file not found, 5406 engine load failed, 5407 engine version mismatch, 5408 hook failed, 5409 config invalid.
3. **Step VI contract.** *Reviewers agree:* Step Context is a by-value class with read accessors (step text, keyword, keyword type, args as strings, arg type names, data table, doc string, media type, feature URI, line, scenario name, Examples row index); new fields are new accessors. *Reviewers agree (comprehension leaning):* the World is a separate user class inheriting a `LUnitBDD World.lvclass` base, not the Test Case. `Steps.vi` lives on the World. Hooks on the World as dynamic-dispatch methods with no-op defaults: Before and After Feature (taking over from Setup and Teardown for World resources), Before and After Scenario, with After Scenario receiving the outcome read-only. Proposed step VI pane (implementation-readiness): World in and out at the top, Step Context in middle left, error in and out at the bottom. Reentrancy is settled by S3. Freeze before the pilot writes its first step VI. If the author keeps the World as the Test Case, S3 stays a blocker.
4. **Engine interface shape.** Scope is decided (resolved decision 9). *Reviewers agree on:*
   - one stateless plan call per feature (design, codebase-details, zoom-out, implementation-readiness, inventive-catalyst; structural keeps it in reserve; comprehension prefers per-step Match). Inputs: feature path, registry as arrays (keyword, expression, definition index; description and example for the catalog), tag expression, options. Output: a Feature Plan typedef with feature name, URI, tags; parse errors (line, column, message); registry errors (definition index, message); pickles (id, AST node id, scenario name, Examples row index, tags, line, selected flag, steps); each step with keyword text and type, text, line, argument kind, data table, doc string, match status (matched, undefined, ambiguous), definition index, raw argument strings, parameter type names, candidate indices, near-miss suggestions and keyword-mismatch hint;
   - no handle and no .NET object outliving a call; any cache keyed by content and invisible to callers; a thread-safety statement for parallel runners;
   - wire: one JSON document (as UTF-8 bytes) shaped like the typedefs, decoded with Unflatten From JSON; the G typedefs are the contract;
   - the shim reads feature files itself, by path, as UTF-8;
   - raw captured strings out, conversion in G; any conversion inside the shim uses InvariantCulture; one golden test on a de-DE locale;
   - no raw-regex expression kind in v1, Cucumber Expressions only;
   - golden suites: official `cucumber/gherkin` pickles, `cucumber-expressions` and tag-expressions test data in `dotnet test` and at the G interface, plus a project-owned suite for matching and suggestions;
   - an engine-info operation (implementation name, interface and shim versions, load path), logged at run start with LabVIEW version, bitness and the active tag expression.
   - *Optional operations* named by some lenses: `Plan Text` (feature text in, for tests and Check), `Describe Steps` or `Validate Definitions` (parameters per definition, for the catalog), `Generate Snippet` (using the official expression generator if the .NET port has it; unverified).
   - *Disagreement:* abstract class with a .NET child (structural, inventive-catalyst with a Fake child, implementation-readiness, codebase-details, comprehension) vs. a set of facade VIs (zoom-out, design). Design also splits the call in two (Compile Feature, then Plan Feature), both called once per feature.
5. **Consequences of the one-method-per-feature binding** (resolved decision 11). The round-1 list still holds: Setup and Teardown run once per feature; Before and After Scenario are required; a failing scenario does not stop the rest; messages name feature, scenario, Examples row, step text and line; single-scenario runs go through a tag filter. Reviewers add:
   - **Template:** the `Run Feature.vi` copy is exactly one call into a vi.lib core VI, with at most a feature-path constant. The core already takes a scenario selector that v1 leaves empty, so option C later passes "all unbound" (*agreed*).
   - **Lifecycle** (implementation-readiness, *agreed in outline*): open engine; load config; get registry from the World; plan the feature (parse or registry errors fail the feature and stop); Before Feature (on failure, report every scenario as not run with the reason, run After Feature, stop); per selected pickle: copy the World as Before Feature left it, Before Scenario (on error, skip that scenario's steps), steps in order stopping at the first non-passing one, After Scenario always with the outcome, clear the error wire; After Feature always; write the per-scenario result; return only framework errors on `error out`, so LUnit's "error" and "fail" stay distinct (check in S2).
   - **After Scenario failure, disagreement:** skip the remaining scenarios with "previous cleanup failed" (design, zoom-out, codebase-details: unknown hardware state is the worst case on a test rig) vs. fail that scenario, report, clear and continue (implementation-readiness). Codebase-details adds an opt-in "stop on first failed scenario" setting.
   - **Zero selected scenarios:** emit one passing assertion "0 of N scenarios selected by tag expression X"; never a bare pass (*agreed*).
   - **Timeouts:** none in v1, documented (*agreed*).
   - **Hang attribution:** flush a log or event line naming feature, pickle, row, step and line before each step VI call (codebase-details).
   - **Per-scenario result:** resolved by author (resolved decision 12): per-scenario JUnit XML. Open details: the README must say which JUnit file CI should read for scenario results, because LUnit's own report sits next to it with one row per feature.
   - **Class layout and binding, disagreement:** one Test Case class per feature, named after the file, with a path constant relative to the class (implementation-readiness, codebase-details); one class per project holding many `Run <Feature>.vi` methods, which also makes execution serial and removes semaphores (zoom-out); a `Features.vi` override returning a folder glob, so new feature files need no LabVIEW change (design); plus, optionally, a `Run Unclaimed Features.vi` catch-all at file level (zoom-out, inventive-catalyst). Whatever is chosen, Check fails on feature files claimed by no method or by more than one, and on methods whose file is missing. If no glob or catch-all is adopted, state plainly that a new feature file needs a developer.
   - **Single-scenario runs, disagreement on source:** a tag expression or `focus=` and `name=` keys in the ini (zoom-out, implementation-readiness, inventive-catalyst, codebase-details) vs. environment variable or an uncommitted per-user file only, because a committed ini leaks into CI (design) vs. ini in the IDE with a CI override and `path:line` selection (comprehension). All agree Check warns or fails on a committed `@focus` or narrowing config. Default tag expression: `not @skip and not @wip`.
   - **Concurrency:** state the intended default. Serial for hardware features; semaphores return only if the pilot uses the parallel runner.
   - **Pilot input before the draft, not in it:** whether one CI row per feature plus a per-scenario file is acceptable for tracing.
6. **Registration and catalog source.** *Reviewers agree:* `Description` and `Example` inputs on the `Add Given/When/Then/Step.vi` helpers; no VI-tag registration and no generator in v1. Check produces the catalog from the same registry array it sends to the engine. Commit `steps.md` (readable in the Git web UI) and have CI fail on a diff; keep usage counts out of the committed copy. Recommend one shared World or step class per project in v1, which makes the flat catalog correct.
   - *Disagreement:* `steps.json` committed alongside (structural, comprehension, codebase-details), as a CI artifact only (implementation-readiness), or not at all until a consumer exists (zoom-out). Who renders the Markdown: G in Check (most) or the shim (inventive-catalyst). Implementation-readiness proposes declaring the World class in `lunitbdd.ini` (`world=<path>`), loaded by path, at the cost of step VIs leaving the static dependency tree.
7. **Keyword matching.** *Reviewers agree:* keyword-agnostic by default (Cucumber and VS Code behaviour, and natural for Cucumber Expressions); keyword kept as catalog metadata; Check warns on a mismatch. *Disagreement:* strict mode as an ini option (comprehension, structural, codebase-details) vs. no strict mode in v1 (zoom-out, inventive-catalyst, implementation-readiness, design). Implementation-readiness notes that adding strict mode later as opt-in breaks nothing; design notes that switching the default later does. Decide before the pilot writes features.
8. **Built applications.** *Reviewers agree:* out of scope for v1. Record "embed the serialized Feature Plan" as the future path; pickle embedding alone does not remove .NET.
9. **QA workflow and failure view.** *Reviewers agree* on a numbered walkthrough with no Sync step: QA edits the feature in VS Code with `steps.md` open; pushes; CI runs Check then LUnit; Check lists undefined steps per scenario with the three nearest expressions (token edit distance, computed in C#) and a ready-made Add line for the developer; `@wip` scenarios with undefined steps produce warnings, not failures; the developer takes the backlog; QA reads failures in the per-scenario result in the CI test view. Zoom-out: do near-miss suggestions only if they cost well under a day. Sample messages (comprehension), for QA review:
   - `Undefined step at features/power_supply.feature:14: 'Given the supply limit is 2 A'. Closest existing steps: 'Given a supply with limit {float} A'. Use an existing step, or tag the scenario @wip and ask a developer to add the step.`
   - `Scenario 'Overcurrent trips output' [row 2: load=1.2] failed at line 18, 'Then the output is off': expected off, got on.`
   - Proposed assertion format (zoom-out): `<feature file>:<line> Scenario "<name>" [row n: k=v] FAILED at step "<keyword> <text>" (line L): <expected vs actual>`.
   Still open: the pilot's CI system, and whether an HTML report (codebase-details) is wanted.
10. **v1 scope cut list and estimate.** *Reviewers agree to cut:* generator, Sync, rename dialog, binding tags, name sanitizing, duplicate-name checks; Before and After Step hooks; non-strict pending (pending always fails); VI-scripted snippets (Check prints a text snippet); raw regex; the step-count warning; the legacy Cucumber JSON sidecar; `@exclusive` and `@resource:` unless the pilot runs in parallel. Zoom-out also cuts the registry and feature caches and JSON catalog output.
   - *Configuration, disagreement:* ini only, with CI writing the ini (zoom-out, inventive-catalyst); ini plus one CI override such as `LUNITBDD_TAGS` (comprehension, implementation-readiness), stated as the exception to "one configuration source"; environment variables plus an optional ini for the tag expression (design); ini without environment variables (codebase-details). Implementation-readiness proposes finding the ini by searching upward from the feature file.
   - *Estimate* (implementation-readiness, unverified, one person with Claude, working days): spikes 4 to 6; C# shim with plan call and C# golden tests 4 to 6; G typedefs, engine and JSON decoding 3 to 4; World, Step Context, registry and Add helpers 3 to 4; Run Feature core, lifecycle, assertion helpers, error file and messages 5 to 7; per-scenario JUnit writer 1 to 2; Check and catalog 4 to 6; config 1; example project and documentation 4 to 5; labview-mcp cleanup and icon pass 2 to 3; VIPM package for 2026 1 to 2. Pilot-ready total about 32 to 46 days (6.5 to 9 weeks). The 2020 gate adds 3 to 8 days with high variance, off the pilot's critical path. Other lenses decline to give a number before S0 and S1. The source document's 5 to 6 weeks cannot be carried over.
11. **Down-conversion to 2020 SP1.** The pilot is on 2026 64-bit, and the author assumes saving back to 2020 works (resolved decision 10). The assumption rests on these unverified points, which should be checked before the public release, not before the pilot:
   - whether 2026 can Save for Previous Version as far back as 2020 SP1 in one step;
   - newer nodes or features used in 2026 that do not exist in the target version;
   - which .NET runtime LabVIEW 2026 hosts compared with the .NET Framework 4.x that older versions host. A shim that works in 2026 may not load in 2020.
   - building the VIPM package for the minimum version normally needs that LabVIEW version installed (a VM or CI runner).
   - 32-bit: the pilot is 64-bit only, so 32-bit is untested until someone tests it.
   - *Added in round 2:* LUnit 2.x's own minimum LabVIEW version (check first; if it is above 2020 SP1, the floor is moot); whether labview-mcp's AIXML is tied to a LabVIEW version; whether the pinned Cucumber package versions still target netstandard2.0.

   *Reviewers agree on these guards, none of which re-opens decision 10:*
   - the shim targets CLR 4 (net48, or netstandard2.0 loaded under CLR 4), AnyCPU, dependencies merged and internalized, strong-named, no binding redirects; tested in 2026 in .NET Framework mode, never on a modern .NET runtime; .NET Framework 4.8 documented as a prerequisite;
   - one Save for Previous attempt to 2020 on the S0 skeleton (minutes; no 2020 install needed);
   - a "2020-safe constructs" rule for labview-mcp output; implementation-readiness adds a weekly or per-merge save-back job, inventive-catalyst an AIXML deny-list lint;
   - a release gate: the 2020-minimum package is not published until a 2020 SP1 machine or VM (32-bit and 64-bit) has installed it, loaded the shim and run the example project and the engine golden tests. Inventive-catalyst: that VM also builds the VIPM package;
   - a rollback: if the gate fails or has not run, publish with the oldest version actually tested as the minimum and lower it later. Lowering a minimum is safe for users; raising it is not.
12. **labview-mcp rules.** *Reviewers agree* on three tiers:
   - Tier A, regenerate freely: internal subVIs with no user-facing type.
   - Tier B, generated once, cleaned up by hand, then frozen and extended only with new subVIs: the framework core (Run Feature core, engine wrapper). Keep the core a thin loop over small subVIs (Run Pickle, Report Step, Write Result).
   - Tier C, frozen at pilot start, hand-finished, changed only in a major version: the public API (World base class, Step Context, step VI template, Run Feature template, Add and assertion helpers, public typedefs, error file) and the example project.
   - All text logic goes to C#. labview-mcp output uses only 2020-safe constructs. A release step runs a scripted icon and cleanup pass. Shipped end-user tooling (Check, templates) is ordinary LabVIEW code with no labview-mcp dependency. Write a semver policy for Tier C artifacts.
   - *Disagreement on AIXML:* commit it as the reviewable source for Tier A and B (implementation-readiness, zoom-out, codebase-details); commit it while a VI is changing and treat the VI as the source once frozen (design); commit only if it is what labview-mcp actually reads (comprehension).

### Spike before any production VI (revised)

- **S0, labview-mcp capability.** Generate one VI per required construct (LVOOP override with Call Parent Method, strict static reference and Call By Reference, .NET node, typedef, VI tag), then regenerate one and record what survives: VI tags, typedef links, connector pane, class mutation history. *New:* Save for Previous each construct VI to 2020 and record the warnings.
- **S1, .NET engine.** Record the exact NuGet versions and dependency trees, then build the merged CLR 4 shim. Load it from a vi.lib-style folder in LabVIEW 2026 64-bit without config edits, and confirm which runtime the .NET node uses. Run one plan call on a 50-scenario feature with a Background, an Outline, a data table and a doc string, and measure time and memory (replaces the per-step overhead measurement). Check Unflatten From JSON against the Feature Plan typedef (enums, empty arrays, nested arrays). Check UTF-8 round-trip of Ω, µ and umlauts. Check argument capture on a de-DE locale. Check two parallel LUnit runners calling the shim. Go/no-go: S1 now gates the whole runtime, since the CLI fallback covers parsing only.
- **S2, LUnit behaviour under option A.** Check:
  - the rule LUnit uses to identify tests, and the connector pane, for `Run Feature.vi`
  - whether LUnit discovers a public test method inherited from a vi.lib base class
  - whether discovery ignores classes that do not inherit Test Case
  - how LUnit reports a test's `error out` compared with a failed assertion
  - zero-assertion tests and about 300 assertions in one test, in the UI and in JUnit XML
  - whether JUnit XML carries every assertion message, including passing ones
  - 200-character messages in the UI and in JUnit XML
  - per-test timeout and a "skipped" result, if either exists
  - whether methods of one class run sequentially, and per-class parallelism
  - whether a test method may write files
  - LUnit's minimum LabVIEW version
  - whether LUnit supports parameterized tests (only for option C)
- **S3, Call By Reference.** Strict Call By Reference to step VIs under the default runner, the step VI reentrancy setting, and the actual use of `0x8`. Much smaller if the World is a separate class.
- **S4, assertion state.** Where LUnit stores assertion state and whether assertions on a copied Test Case reach the result. Downgraded to nice-to-have if helpers never call LUnit.

### Still missing before a formal draft

- **Pilot facts** (deciding inputs): CI system and test view; whether it accepts several JUnit files and can run a formatter host; whether requirements must be traced and to which tool; whether QA has LabVIEW; feature and scenario counts; shared hardware and whether the parallel runner is used; whether a licensed LabVIEW 2026 CI runner exists.
- **The binding mechanism** under option A (open decision 5): class layout, feature-path rule, new-feature workflow, Check rules.
- **Typedefs:** Feature Plan, Pickle, Plan Step, Parse Error, Registry Entry, Scenario Result, Step Result, Config, with field names, types and enum values.
- **VI signatures:** Run Feature template and core, World hooks, step VI template, Add helpers, assertion helpers, argument conversion helpers, engine operations.
- **The lifecycle pseudo-code** with a failure rule at every point, and the per-scenario result format.
- **The error-code table**, how the error file is installed, and the message formats (LUnit assertion text, per-scenario result, Check output lines and exit codes, catalog entry).
- **File layout:** vi.lib tree and DLL location, user project layout (features folder, classes, World, ini), report folder.
- **The ini key list** with defaults, search rule and override precedence.
- **Encoding policy** at the engine boundary and for reports.
- **Versioning policy:** semver for Tier C, template and interface versions, supported LUnit version range.
- **The release pipeline:** VIPM build for 2026, the 2020 gate and its rollback, the .NET 4.8 prerequisite, the shim build (C# project, `dotnet test` with official data, merge step, versioned install folder).
- **A glossary**, checked by one QA reader.
- **A re-estimate** after S0 and S1.

### Proposed outline for the draft (revised, structural)

1. Problem and state of the art
2. Audience and roles (QA, step developer, framework maintainer)
3. Goals and non-goals, with IDs (G#, NG#)
4. Success criteria, as two gates: Gate 1, the pilot on 2026 64-bit; Gate 2, the public VIPM release with the 2020 SP1 check
5. Constraints: Windows only, .NET in the runtime, labview-mcp limits, development version vs. minimum version, licensed CI runner
6. Workflows, as numbered walkthroughs
   - 6.1 QA: author, check against the catalog, CI result, failure view, hand-off
   - 6.2 Developer: add a feature binding, write and register a step VI
   - 6.3 CI: Check, LUnit CLI, result files, catalog diff
7. Architecture overview: G runtime, engine interface, .NET child, LUnit, with one diagram
8. Components
   - 8.1 Engine interface: operations, typedefs, statelessness, threading, error codes, encoding, argument rules (contract only)
   - 8.2 .NET engine: shim packaging, target framework, dependency merge, versioned load path
   - 8.3 Feature binding (option A): Run Feature template, core with selector, class layout, feature-path rule
   - 8.4 Step contract: Step Context class, World class, scope rules
   - 8.5 Registry and step metadata: Add helpers with Description and Example
   - 8.6 Runtime: lifecycle per feature and per scenario, hooks, isolation, step outcomes
   - 8.7 Failure detection: error-wire helpers, the invariants
   - 8.8 Tag filtering: `@focus`, `@wip`, `@skip`, default expression
   - 8.9 Reporting: LUnit messages, per-scenario result, run-start header
   - 8.10 Step catalog: producer, format, freshness rule
   - 8.11 Check: the full list of checks
   - 8.12 Configuration: source and precedence
   - 8.13 Distribution and packaging
9. Dependencies on LUnit, .NET and LabVIEW, each with a regression test
10. Conformance and golden tests at the engine interface
11. Decision log (D#), including superseded decisions
12. Alternatives, with option C as the documented upgrade path
13. Risks
14. Open questions (Q#), each with deciding input and deadline
15. Spike plan (S0 to S4)
16. Delivery plan and re-estimate
17. Future work: option C, pure-G engine, built applications, Cucumber Messages output

Appendices: A, glossary of BDD and LabVIEW terms (pickle, World, engine, feature class, catalog, VI scope, AST node id, AIXML, labview-mcp); B, interface data model tables, moved from the source document's "Data model"; C, Call By Reference options; D, error-code range. The source document's Cucumber Expressions regex table and name-sanitizing notes do not carry over.
