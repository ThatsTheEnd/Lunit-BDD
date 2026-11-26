# Stage 6: Comprehension Test

**Target:** `docs/designs/lunit_bdd.md`. FeatureRange is lines 1–1095; DetailedRange is lines 1096–1596.
**Reviewer:** `egm-comprehension` (no document standard, no GoldfishContext): completed

## Paraphrase: FeatureRange

Today, LabVIEW teams test with LUnit 2.x, a unit-test framework by Astemes where every test is a LabVIEW block diagram. People who do not use LabVIEW, such as QA staff, cannot read or write these tests. The design proposes LUnit-BDD, a package that lets QA write plain-language Gherkin `.feature` files. LabVIEW developers implement each step sentence once, as a "step VI" registered with a Cucumber Expression. Those steps are methods on a project-wide "World" class, which holds the scenario state.

Each feature file pairs by name with a small LabVIEW class in the same folder. That class inherits a project base class (which creates the World), which inherits a framework class, which inherits LUnit's Test Case. LUnit therefore runs each feature file as one test. The class's single `Run Feature.vi` calls a core VI shipped with the framework. The core:

- gets the step registry from the World;
- makes one stateless call to an abstract "engine" interface, which parses the Gherkin, filters scenarios by tag, and matches every step to a registered VI;
- runs each selected scenario in order on its own copy of the World, with Before/After hooks;
- reports to LUnit (one summary assertion plus one assertion per step) and writes a JUnit XML file with one entry per scenario.

In v1 the engine is a C# DLL built on the official Cucumber .NET libraries. Only plain LabVIEW types cross the interface, so a pure-LabVIEW engine could replace it later and prove it matches by passing a golden test suite. The engine also renders every output file. Steps fail only through their error wire. The assertion helpers set error 5400 and never call LUnit.

A headless `Check.vi` makes the same engine calls without running anything. It reports pairing, parse and undefined-step problems, and writes `steps.md` (the step catalog) and `traceability.md` (requirement IDs mapped to scenarios). Both files are committed, and CI fails if they are stale. CI is a single GitHub Actions job in NI's Windows LabVIEW container: install with LVPM, run Check, check the diff, run LUnit, publish the JUnit results.

Scope: Windows only, sequential execution, no step timeouts, no per-scenario LUnit tests in v1 ("option C" comes later). Success means one real project passes the Gate 1 pilot criteria on LabVIEW 2026, then a Gate 2 release with LabVIEW 2020 SP1 as the minimum. Spikes S0 to S7 must settle the unknowns first: .NET loading, LUnit discovery, LMock reporting, container licensing and LVPM.

## Paraphrase: DetailedRange

The repository will have six areas:

- `engine/`: a C# solution with a .NET Framework 4.8 library merged into one DLL with ILRepack. Its one public static class has six byte-array JSON methods. It contains a planner, a matcher, suggestions, a snippet generator and four renderers, plus xUnit tests over vendored official Cucumber test data and golden output files.
- `source/`: the LabVIEW library, with typedefs that mirror the C# contracts field for field; the abstract engine class with .NET and Fake children; the Feature base class; the runtime core and its subVIs; the World base class; the Step Context class; registration, assertion and argument-conversion helpers; Check; templates; and an error-code file.
- `tests/`: an LUnit suite for the framework.
- `examples/`: a PowerSupply example project with LMock mocks, which also serves as the end-to-end test.
- Packaging and CI: an LVPM package definition (its format is fixed after spike S7) and three workflows (`engine.yml` without LabVIEW, `labview.yml` in the container, `release.yml`).
- Documentation: README, QA guide, developer guide and glossary.

Delivery runs in milestones M0 (spikes) to M7 (Gate 2), estimated at 32 to 46 working days to Gate 1. Verification covers builds, unit tests, golden tests, analyzers, Check exit 0, coverage of every lifecycle branch, and the G9 gates.

## Findings

| # | Finding | Severity | Lines |
| --- | --- | --- | --- |
| C1 | QA cannot regenerate `traceability.md`, yet CI fails when it is stale; no journey says how QA gets the correct file | Major | 200–204, 573–579, 631, 308–309 |
| C2 | "Pickle" (and "AST node id") is never defined | Major | 295, 335, 488, 551, 1175 |
| C3 | Brief decision IDs (R2–R13) and "reviewers' agreed points" are unreadable without the brief; D10, A5, B5 and C6 rest on them | Major | 740–756, 826–827, 897–898, 993–994 |
| C4 | G7's "the row fails if and only if a scenario failed" is violated by parse, registry and Before Feature failures, where every scenario is "not run" (JUnit `skipped`) but the row fails | Major | 102–105, 480–487, 523–526 |
| C5 | Nothing says where the engine object is created (the user template, the core, Check, test injection) | Major | 412–416, 1366–1367 |
| C6 | "Narrowing tag expression" and "committed ini" are undefined; Check cannot see git state; local `@focus` use (CUJ 6) breaks running Check locally (CUJ 3) | Major | 256–261, 598, 1413–1414 |
| C7 | labview-mcp and AIXML are not defined | Major | 71, 664–680, 710–713 |
| C8 | The registry holds VI references but is sent to .NET as JSON; what the engine receives is unstated | Major | 327–329, 346–347, 457–459, 1324–1327 |
| C9 | CI step order differs between Component 12 and `labview.yml` | Nit | 628–639, 1490–1495 |
| C10 | Delivery plan file ranges overlap (39–42) and miss files 47–49 | Nit | 1563–1569 |
| C11 | File 47 says to create the document under review | Nit | 1538–1542 |
| C12 | The run header logs the tag expression before configuration is loaded | Nit | 475–478 |
| C13 | G6 says "fresh World", but Component 6 copies the World after Before Feature and shares referenced resources | Nit | 99–100, 489–491 |
| C14 | The engine operation count does not add up (Engine Info counted as planning; a seventh `Interface Version.vi`; `EngineInfo()` takes no JSON) | Nit | 316–317, 1315–1319, 393 |
| C15 | Where errors 5402, 5403 and 5408 are raised is not stated | Nit | 497–499, 684–688 |
| C16 | CUJ 5's message has two line numbers that may mean different things, and both are 18 in the example | Nit | 248, 546 |
| C17 | The Check table misses undefined steps in `@skip` or other unselected scenarios; CUJ 2 shows one suggestion where G5 promises three | Nit | 592–603 |
| C18 | `lunitbdd.ini` lookup differs between the runner (search upward) and Check (project root) | Nit | 586–587, 612–613 |
| C19 | Forward reference to "file 28" in the architecture section | Nit | 549 |
| C20 | Minor undefined terms: Goldfish, EGM, `egm-lite`, g-cli, LMock as a mocking framework, Xray, and the purpose of `LUnitBDD.TemplateVersion` | Nit | 1068, 1557, 586, 1074, 1086, 693 |

### Recommendations, by finding

- **C1:** state the workflow: QA downloads the regenerated file from the CI artifact, CI commits it back, or the trace diff only warns on QA branches. Update CUJ 1.
- **C2:** define both terms inline at first use.
- **C3:** summarize R13 and D10 inline, or link the brief with an anchor.
- **C4:** count feature-level failures as scenario failures in JUnit, or restate G7 to cover them, and say what the LUnit row shows in each branch.
- **C5:** say where the engine is created, for example a default inside the core with an override for tests, and what the user template wires.
- **C6:** define the narrowing rule precisely. Consider an untracked override (`lunitbdd.local.ini`, or `LUNITBDD_TAGS` locally) and say whether a local Check run applies these errors.
- **C7:** add a one-sentence definition and a link for each term.
- **C8:** state that the engine receives a reduced registry (keyword, expression, description, example, VI name or path), and that results are matched back by definition index.
- **C9 to C20:** align or complete the text as each finding states.
