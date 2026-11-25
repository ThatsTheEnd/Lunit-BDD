# LUnit-BDD: Gherkin Acceptance Tests for LabVIEW on LUnit

*   **Author:** Niko Naredi-Rainer
*   **Status:** Proposed
*   **Date:** 2026-11-24

--------------------------------------------------------------------------------

## Overview

LUnit-BDD lets a team write acceptance tests for LabVIEW code as plain-language
Gherkin `.feature` files, and run them as ordinary tests of Astemes LUnit 2.x.
QA team members write the feature files. LabVIEW developers implement each
sentence ("step") once, as a small step VI, and register it. QA can then reuse
the step in any scenario without opening LabVIEW.

Each feature file runs as one LUnit test. That test hands the file to an engine,
which parses the Gherkin, filters scenarios by tag, and matches every step
sentence to a registered step VI. The engine is written in C# on top of the
official Cucumber .NET libraries and sits behind a LabVIEW interface that uses
only plain LabVIEW types, so a pure-G engine can replace it later. The runner
then calls the step VIs in order, scenario by scenario, and writes one JUnit
result per scenario next to LUnit's own report. Requirement IDs given as tags
travel with each scenario result.

For QA, who never use LabVIEW, the framework writes two files into the
repository on every CI run: a step catalog (`steps.md`) listing every sentence
the developers have implemented, and a trace matrix (`traceability.md`) mapping
requirement IDs to scenarios. QA read results in the GitHub Actions check
summary.

LUnit-BDD ships as a public, MIT-licensed LVPM (LabVIEW Package Manager) package for LabVIEW on Windows.
It is developed in LabVIEW 2026, piloted on LabVIEW 2026 64-bit, and published
with LabVIEW 2020 SP1 as its minimum version.

## The Problem

LabVIEW has no usable framework for acceptance or integration tests that people
outside the LabVIEW team can read or write.

*   **Unit test frameworks speak LabVIEW only.** LUnit, the framework this
    package builds on, runs test VIs. A test is a block diagram. QA engineers,
    systems engineers and customers cannot read it, review it, or write a new
    case without a LabVIEW developer translating for them.
*   **The closest existing package solves a different problem.** SAS Approval
    Tests (`sas_lib_approval_tests` on vipm.io) compares output against an
    approved snapshot. It checks that results did not change; it does not
    describe what the system should do in the language of the requirement.
*   **Requirements and tests drift apart.** Without a shared, readable test
    format, the link from a requirement in a document to the test that checks it
    lives in someone's head or in a spreadsheet that nobody updates.

Other ecosystems solved this with Behavior-Driven Development (BDD): behavior is
written as Given/When/Then scenarios in Gherkin, and developers bind each
sentence to code once. pytest-bdd shows how to do this without a separate test
runner: scenarios become ordinary tests of the host framework. LUnit-BDD applies
the same model to LabVIEW and LUnit.

The specific situation this design targets:

*   QA team members write `.feature` files and never open LabVIEW. They see only
    repository files and CI results.
*   LabVIEW developers implement the steps and own the test project.
*   CI is GitHub Actions running NI's Windows LabVIEW container. The container
    image is about 20 GB, so each CI run spends about 16 minutes pulling it
    before any test runs.
*   The first adopter's development suite uses no hardware. Dependencies are
    replaced with LMock mocks, and everything runs sequentially.
*   Requirements are kept in a document today, with Jira or Polarion possible
    later.
*   One developer builds the framework, with Claude and the labview-mcp tooling
    doing much of the implementation.

## Goals

Each goal has an ID so that later sections and the decision log can refer to it.

*   **G1. Gherkin runs as LUnit tests.** Standard Gherkin feature files run as
    LUnit 2.x tests, one LUnit test per feature file, in the LabVIEW IDE and
    from CI through the LUnit command line. Adding, renaming or deleting a
    scenario needs no change in LabVIEW.
*   **G2. Steps are plain LabVIEW VIs.** A step definition is a VI with one
    fixed connector pane, registered in code with a Cucumber Expression, a
    description and an example sentence.
*   **G3. One result per scenario in CI.** Besides LUnit's one row per feature,
    the runner writes a JUnit XML file with one test case per scenario and per
    Examples row. GitHub Actions shows these in the check summary.
*   **G4. Requirement tracing.** `@REQ-…` tags on scenarios or features appear
    as a `requirements` property in the per-scenario JUnit file. The headless
    check writes a committed `traceability.md` mapping each requirement ID to
    its scenarios, and, if a list of requirement IDs is supplied, the
    requirements no scenario covers. The JUnit property is the extension point
    for a later Jira or Polarion import.
*   **G5. QA can work without LabVIEW.** A committed `steps.md` lists every
    registered step with its expression, description and example, and CI fails
    when it is stale. Undefined steps are reported with the three closest
    existing steps. Failure messages name feature, scenario, Examples row, step
    text and line, and expected versus actual.
*   **G6. Scenarios are isolated.** Each scenario starts from a fresh World
    object. A failing scenario does not stop the others. Every hook failure has
    a stated rule.
*   **G7. Results never disagree.** A failure travels only on the step's error
    wire. The runner is the only component that reports to LUnit. The LUnit
    feature row fails if and only if at least one scenario in the per-scenario
    file failed.
*   **G8. The engine is swappable.** All text processing (parsing, tag
    expressions, Cucumber Expressions, matching) sits behind one LabVIEW
    interface that passes only plain LabVIEW types. A golden test suite built
    from the official Cucumber test data runs at that interface, so a future
    pure-G engine can prove it behaves the same.
*   **G9. Success is one real project.** v1 succeeds when one real company
    project runs its acceptance tests on LUnit-BDD. Measured as two gates:
    *   **Gate 1 (pilot), on LabVIEW 2026 64-bit:**
        *   installed from the built LVPM package;
        *   at least 5 features and 20 scenarios, at least half written by QA;
        *   at least 3 QA scenarios built entirely from existing catalog steps;
        *   Check, LUnit and the result upload running in GitHub Actions on
            every merge for 4 weeks;
        *   `steps.md` and `traceability.md` regenerated on every merge;
        *   every failure showing feature, scenario, Examples row, step text,
            file and line;
        *   no release that forces users to resave their step VIs.
    *   **Gate 2 (public release):** the package installs and passes its own
        test suite on LabVIEW 2020 SP1, 32-bit and 64-bit. If it does not, the
        package is published with the oldest version actually tested as its
        minimum. If LVPM itself cannot target 2020 SP1, the minimum is the
        oldest LabVIEW version LVPM supports (Q8).

## Non-Goals

*   **NG1. Non-Windows targets.** No NI Linux Real-Time, no LabVIEW for Linux or
    macOS. The engine uses .NET, which LabVIEW only offers on Windows.
*   **NG2. A pure-G engine in v1.** The interface makes it possible later; v1
    ships only the .NET engine.
*   **NG3. Per-scenario LUnit tests, a binding generator, or Sync in v1.** One
    LUnit test per feature file. Per-scenario methods ("option C") are the
    documented upgrade path.
*   **NG4. Replacing LUnit or unit tests, or changing LUnit internals.**
    LUnit-BDD targets acceptance and integration behavior and uses only LUnit's
    public extension points.
*   **NG5. A Gherkin editor in LabVIEW.** Feature files are edited in any text
    editor, for example VS Code with the Cucumber extension.
*   **NG6. Running scenarios inside built applications.**
*   **NG7. Parallel execution.** Features and scenarios run sequentially. The
    `@exclusive` and `@resource:` locks of the earlier design are dropped.
*   **NG8. Step timeouts.** A step that hangs blocks its feature; the CI job
    timeout is the only guard. The runner logs which step it is about to call,
    so a hang can be traced.
*   **NG9. A fast QA lint job without LabVIEW.** QA's feedback comes only from
    the full LabVIEW CI job, which takes 20 minutes or more including the
    container pull. This is a known cost; see Future Improvements.
*   **NG10. Direct Jira or Polarion integration.** v1 traces to a document.
*   **NG11. Further v1 cuts:** raw regular-expression step definitions,
    `Before Step` and `After Step` hooks, a non-strict pending mode (pending
    always fails), VI-scripted step snippets (Check prints a text snippet), the
    Cucumber JSON report, a machine-readable step catalog (`steps.json`), and
    strict keyword matching.

## Open Questions

*   **Q1. LabVIEW licensing in the CI container.** How NI's Windows LabVIEW
    container is licensed in GitHub Actions, and whether the GitHub-hosted
    Windows runner version matches the container's Windows version. Decided by
    spike S5.
*   **Q2. How LMock reports a broken expectation.** If LMock can only report
    through LUnit assertions, a mock failure cannot be tied to one scenario and
    G7 breaks for mock checks. Decided by spike S6, with S4 as the follow-up if needed.
*   **Q3. LUnit behavior under one test per feature.** How LUnit discovers
    tests, reports a test's error output, and handles zero or several hundred
    assertions in one test. Decided by spike S2.
*   **Q4. .NET loading in LabVIEW 2026.** Whether the merged engine assembly
    loads in LabVIEW 2026 64-bit without editing `LabVIEW.exe.config`, and which
    .NET runtime LabVIEW 2026 uses. This gates the whole runtime. Decided by
    spike S1.
*   **Q5. Down-conversion to 2020 SP1.** Assumed to work, not verified: Save for
    Previous Version from 2026 to 2020, the .NET Framework 4.x runtime in 2020,
    LUnit's own minimum LabVIEW version, and building the LVPM package for
    2020. Checked at Gate 2, with a first attempt during spike S0.
*   **Q6. Expected suite size.** How many features and scenarios the pilot will
    have. This affects assertion-list length per LUnit row, not the
    architecture.
*   **Q7. Requirement property names for Jira and Polarion.** Which JUnit
    property names Xray and Polarion's importers expect. Only needed when one
    is added.
*   **Q8. LVPM capabilities.** Distribution is LVPM only (this replaces VIPM in
    the concepts brief). Unverified: the oldest LabVIEW version LVPM can
    target; whether LUnit and LMock are available as LVPM packages so they can
    be declared as dependencies; and whether LVPM installs packages from the
    command line, without interaction, inside NI's Windows container. Decided by
    spike S7 before any packaging work.

## Critical User Journeys (CUJs)

### CUJ 1: QA writes a scenario from existing steps

*   **Given**: a feature file `features/power_supply.feature` with its feature
    class, a committed `steps.md`, and a green main branch.
*   **When**: QA adds a scenario in VS Code, using only sentences listed in
    `steps.md`, tags it `@REQ-114`, and opens a pull request.
*   **Then**: the CI job runs Check, then LUnit. The PR check summary shows the
    new scenario as its own test case, passing or failing, with `REQ-114` in its
    properties. `traceability.md` in the job's diff check is unchanged except
    for the new `REQ-114` line, which QA commits with the scenario. No LabVIEW
    change was needed.

### CUJ 2: QA uses a sentence that does not exist yet

*   **Given**: the same setup.
*   **When**: QA writes `Given the supply limit is 2 A`, which no step matches,
    tags the scenario `@wip`, and pushes.
*   **Then**: Check prints a warning, not an error:
    `Undefined step at features/power_supply.feature:14: "Given the supply limit is 2 A". Closest existing steps: "Given a supply with limit {float} A".`
    The `@wip` scenario does not run under the default tag expression, so CI
    stays green. Check's job summary lists the undefined sentence in the
    developer backlog together with a ready-made registration line. Without
    `@wip`, the same finding is an error and CI fails.

### CUJ 3: A developer implements a missing step

*   **Given**: an undefined sentence from the backlog in CUJ 2.
*   **When**: the developer creates a step VI from the step template on the
    project's World class, adds one `Add Given.vi` call with expression
    `the supply limit is {float} A`, a description and an example to the
    World's `Steps.vi`, runs Check locally, commits the regenerated `steps.md`,
    and removes `@wip`.
*   **Then**: CI runs the scenario. `steps.md` lists the new step. If the
    developer forgets to commit `steps.md`, CI fails with
    `steps.md is out of date; run LUnitBDD Check and commit the result.`

### CUJ 4: A developer adds a new feature file

*   **Given**: QA has committed `features/overcurrent.feature`, which has no
    feature class yet.
*   **When**: CI runs.
*   **Then**: Check fails with
    `features/overcurrent.feature has no feature class. Create overcurrent.lvclass next to it from the LUnitBDD feature template.`
    The developer creates the class from the template (it inherits the
    project's feature base class and contains one `Run Feature.vi`), commits,
    and the feature runs on the next CI run.

### CUJ 5: Reading a failure in CI

*   **Given**: scenario "Overcurrent trips output", Examples row 2, fails at
    `Then the output is off`.
*   **When**: QA opens the PR check summary.
*   **Then**: the per-scenario test case
    `Overcurrent trips output [row 2: load=1.2]` is red with the message
    `features/overcurrent.feature:18 Scenario "Overcurrent trips output" [row 2: load=1.2] FAILED at step "Then the output is off" (line 18): expected off, got on.`
    The other scenarios of the feature are listed with their own results. The
    LUnit row for the feature is red too, and its first assertion reads
    `1 of 6 scenarios failed: Overcurrent trips output [row 2: load=1.2]`.

### CUJ 6: A developer runs one scenario in the IDE

*   **Given**: a feature with many scenarios, one of which is being debugged.
*   **When**: the developer tags that scenario `@focus`, sets
    `tags = @focus` in the local `lunitbdd.ini` without committing it, and runs
    the feature class's `Run Feature.vi` from LUnit.
*   **Then**: only that scenario runs. If the `@focus` tag or the narrowed ini
    is committed by mistake, Check fails in CI with a message naming the file
    and line, so CI never runs a silently reduced suite.

## Technical Plan (Architecture)

### Architecture overview

LabVIEW does what only LabVIEW can do: hold the step registry, call step VIs,
and report to LUnit. Everything that is text in and text out runs in one .NET
call per feature file. The two sides meet at one LabVIEW class, the engine
interface, which passes only LabVIEW typedefs.

```text
 Design time / repository                     Run time (one LUnit test per feature file)
 ------------------------                     ------------------------------------------
 features/power_supply.feature  <-- pairs by name -->  power_supply.lvclass
                                                         |  inherits MyProject Features.lvclass
                                                         |    (overrides Create World.vi once)
                                                         |  inherits LUnitBDD Feature.lvclass
                                                         |  inherits LUnit Test Case
                                                         v
                                               Run Feature.vi  (template copy, one call)
                                                         |
                                                         v
                                      LUnitBDD Run Feature Core.vi  (vi.lib)
                                       |   1. Create World -> Steps.vi -> registry array
                                       |   2. Engine.Plan Feature(path, registry, tags)
                                       |          |
                                       |          v
                                       |   LUnitBDD Engine.lvclass (abstract)
                                       |     +- LUnitBDD DotNet Engine.lvclass --> LUnitBDD.Engine.dll (C#)
                                       |     |                                       Gherkin, Cucumber Expressions,
                                       |     |                                       Tag Expressions, matcher
                                       |     +- LUnitBDD Fake Engine.lvclass (tests only)
                                       |          returns Feature Plan typedef
                                       |   3. for each selected pickle: fresh World,
                                       |      hooks, step VIs via Call By Reference
                                       |   4. report: LUnit assertions + per-scenario JUnit XML
                                       v
 test-results/lunitbdd/lunitbdd-power_supply.xml        LUnit's own JUnit XML

 LUnitBDD Check.vi (headless, same engine call, no execution)
   -> errors and warnings, exit code
   -> steps.md, traceability.md (committed; CI fails if stale)
```

### Roles

*   **QA author:** edits `.feature` files, reads `steps.md`, `traceability.md`
    and GitHub Actions results. Never uses LabVIEW.
*   **Step developer:** owns the project's World class, step VIs, feature
    classes, and `lunitbdd.ini`.
*   **Framework maintainer:** owns LUnit-BDD itself.

### Component 1: Engine interface

`LUnitBDD Engine.lvclass` is an abstract class with six dynamic-dispatch
operations: two for planning and four for formatting output files (D17). None
keeps state between calls, and no .NET object or reference leaves a call. All
text logic, including the formatting of every file LUnit-BDD writes, sits
behind this interface, so a future pure-G engine must reproduce the planning
and the file formats byte for byte (checked by the golden suite).

*   **`Engine Info.vi`**: returns implementation name, interface version,
    engine version, and the path the engine loaded from. The runner and Check
    log this at start. If the interface version does not match the version the
    G code was built for, the call returns error 5407.
*   **`Plan Feature.vi`**: inputs are the feature file path, the registry
    (array of Registry Entry), the tag expression, and options (requirement tag
    prefix). The output is one Feature Plan:
    *   feature name, file, tags, description;
    *   parse errors (line, column, message);
    *   registry errors (definition index, message), for example an invalid
        Cucumber Expression;
    *   per definition: parameter type names, for the catalog;
    *   pickles: id, AST node id, scenario name, Examples row index and values,
        tags, requirement IDs, line, and a selected flag from the tag
        expression;
    *   per pickle step: keyword, keyword type, text, line, data table, doc
        string and media type, match status (matched, undefined, ambiguous),
        definition index, captured arguments as raw strings with parameter type
        names, ambiguous candidate indices, the three nearest definitions, a
        keyword-mismatch hint, and a text snippet for undefined steps.

*   **`Render Results.vi`**: Feature Plan plus the runner's Scenario Results
    in; the per-scenario JUnit XML document out, as UTF-8 bytes.
*   **`Render Catalog.vi`**: registry plus the parameter types from a plan in;
    `steps.md` out.
*   **`Render Trace.vi`**: all Feature Plans of the project plus the optional
    requirement ID list in; `traceability.md` out.
*   **`Render Check Report.vi`**: Check's findings in; `lunitbdd-check.md` out.

The G side only collects data and writes the returned bytes to disk.

Matching happens once per feature, inside the plan, because Gherkin step text is
fixed after compilation. The runner and Check make the same call, so the
runtime and Check cannot disagree about which step matches.

**Text encoding.** The engine reads feature files itself, as UTF-8, and returns
all text as UTF-8 bytes. G passes these bytes unchanged into step VIs, reports,
`steps.md` and `traceability.md`. Characters outside the Windows code page may
display wrongly in the LUnit UI; Check warns when a feature file contains them.

**Arguments.** The engine returns captured arguments as text. Conversion
happens in G (`Arg to DBL.vi` and similar) with a period as decimal separator,
independent of the Windows locale. The engine never converts numbers.

**Children.**

*   `LUnitBDD DotNet Engine.lvclass` calls `LUnitBDD.Engine.dll` and decodes its
    JSON result with Unflatten From JSON into the Feature Plan typedef. The JSON
    is private to this class; the typedefs are the contract.
*   `LUnitBDD Fake Engine.lvclass` returns plans from JSON files and fixed
    rendered output, so the runner and Check can be tested without .NET.
*   A future pure-G engine is a third child and must pass the same golden suite
    (Component 13).

### Component 2: .NET engine (`LUnitBDD.Engine.dll`)

*   A C# class library targeting .NET Framework 4.8, AnyCPU, which LabVIEW loads
    in-process through .NET nodes.
*   Uses the official Cucumber packages: Gherkin (parsing and pickle
    compilation), Cucumber Expressions, and Tag Expressions. Exact versions are
    pinned and recorded in spike S1.
*   The step matcher, nearest-step suggestions (token edit distance) and
    snippet text are project code, because no official standalone .NET matcher
    exists (unverified).
*   All dependencies are merged into the one DLL and internalized, with no
    binding redirects, so nothing has to change in `LabVIEW.exe.config`.
*   Installed in a versioned folder (`vi.lib\LUnitBDD\Engine\<version>\`), so an
    upgrade while LabVIEW has the old DLL locked installs beside it instead of
    failing. `Engine Info.vi` reports which one was loaded.
*   Public surface: one static method per interface operation (engine info,
    plan, and the four render operations). Each takes its request as JSON and
    returns its result as JSON or as the finished file, both as UTF-8 byte
    arrays.
*   Any parsing cache inside the DLL is keyed by file content and invisible to
    callers.

### Component 3: Feature binding (option A)

*   **`LUnitBDD Feature.lvclass`** (vi.lib) inherits LUnit's Test Case. It
    declares `Create World.vi` (dynamic dispatch, must override) and contains
    no tests.
*   **Project feature base class**, for example `MyProject Features.lvclass`
    (one per project, user-written): inherits `LUnitBDD Feature.lvclass` and
    overrides `Create World.vi` to return the project's World object. This is
    the only place the World is named.
*   **Feature class**, one per feature file: inherits the project feature base
    class. It is named after its feature file and sits in the same folder:
    `features/power_supply.feature` and `features/power_supply.lvclass`. It
    contains one public method, `Run Feature.vi`, copied from the template.
*   **`Run Feature.vi`** contains exactly one call to
    `LUnitBDD Run Feature Core.vi`. It holds no path and no settings. The core
    gets the class's own path, replaces `.lvclass` with `.feature`, and runs
    that file. Behavior therefore ships through vi.lib and never needs edits to
    user copies.
*   The core also takes a scenario selector, left empty in v1. Option C would
    later pass "only scenarios without their own method" through it.
*   **Pairing rules, enforced by Check:** every `.feature` file under the
    configured features folder has a class of the same name next to it; every
    feature class has its file; the file name is a legal LabVIEW class file
    name. Renaming or moving a feature file needs a developer to rename or move
    its class.
*   LUnit runs the feature classes one after another (NG7). Spike S2 confirms
    that LUnit discovers `Run Feature.vi` three levels below Test Case and does
    not treat `LUnitBDD Feature.lvclass` or the project base class as tests.

### Component 4: World and step contract

*   **`LUnitBDD World.lvclass`** (vi.lib): base class for the project's World.
    It is not an LUnit Test Case, so LUnit never runs its methods. Dynamic
    dispatch methods with empty defaults:
    *   `Steps.vi` returns the registry. Overrides call the parent first, then
        add their own steps.
    *   `Before Feature.vi` / `After Feature.vi`: once per feature, for
        resources that live as long as the feature.
    *   `Before Scenario.vi` / `After Scenario.vi`: once per scenario. LMock
        mocks are created in `Before Scenario.vi`. `After Scenario.vi`
        receives the scenario's outcome, read-only.
*   **Project World class**, for example `MyProject World.lvclass`: inherits
    `LUnitBDD World.lvclass`. Its private data is the scenario state. Step VIs
    are its methods.
*   **Step VI**: a public, static-dispatch method of the project World class,
    created from the step template. Connector pane: World in and out at the
    top, Step Context in at the middle left, error in and out at the bottom.
*   **`LUnitBDD Step Context.lvclass`**: a by-value class with read accessors
    only: step text, keyword, keyword type, arguments (strings), argument type
    names, data table, doc string, media type, feature file, line, scenario
    name, Examples row index. New fields in later versions are new accessors,
    so the step connector pane never changes.
*   The runner calls step VIs through Call By Reference with the strictly typed
    step VI reference from the registry. Spike S3 settles reentrancy and the
    open options.

### Component 5: Registry and step metadata

*   `Add Given.vi`, `Add When.vi`, `Add Then.vi` and `Add Step.vi` append one
    Registry Entry: keyword, Cucumber Expression, description, example sentence,
    strictly typed step VI reference, and the step VI's path for messages.
*   Static VI references keep step VIs in the dependency tree, so a missing step
    VI shows as a broken arrow in the IDE.
*   Only Cucumber Expressions are supported. There is no raw regular-expression
    kind in v1 (NG11).
*   Matching is keyword-agnostic: any registered step can match a Given, When,
    Then, And, But or `*` line, as in Cucumber. The keyword is kept for the
    catalog, and Check warns when a step is used under a different keyword than
    it was registered with.
*   One World class per project is the documented rule in v1, so the flat
    `steps.md` is accurate for every feature.

### Component 6: Runtime lifecycle

`LUnitBDD Run Feature Core.vi` runs these steps for one feature:

1.  Log the run header: engine info, LabVIEW version and bitness, feature file,
    active tag expression.
2.  Load configuration (Component 11). On error: fail the LUnit test with error
    5409.
3.  Call `Create World.vi`, then the World's `Steps.vi`, to get the registry.
4.  Call `Plan Feature.vi`. On parse or registry errors: report them as failed
    assertions, write the per-scenario file with every scenario marked as not
    run, and stop.
5.  If no pickle is selected: write one passing assertion
    `0 of N scenarios selected by tag expression "<expr>"`, and stop. Never a
    bare pass.
6.  Call `Before Feature.vi`. On error: report every selected scenario as not
    run with the reason, call `After Feature.vi`, stop.
7.  For each selected pickle, in file order:
    1.  Copy the World as `Before Feature.vi` left it. Each pickle gets its own
        copy, so private data cannot leak between scenarios. Resources behind
        references (queues, DVRs, sessions) are shared by design.
    2.  Call `Before Scenario.vi`. On error: mark the scenario failed, skip its
        steps, still call `After Scenario.vi`.
    3.  For each step: write a log line naming feature, scenario, row, step and
        line, flushed to disk; then run the step by its plan status:
        *   matched: call the step VI. No error means passed. An error means
            failed, or pending for error 5401.
        *   undefined or ambiguous: the step fails without a call, with the
            snippet or the candidate list in the message.
        *   after the first non-passing step: the remaining steps are skipped.
    4.  Call `After Scenario.vi` with the outcome, always.
    5.  If `After Scenario.vi` returns an error: mark the scenario failed with
        "cleanup failed", mark all remaining scenarios of the feature as
        `not run: previous cleanup failed`, and leave the loop.
    6.  Clear the error wire, rewrite the per-scenario JUnit file.
8.  Call `After Feature.vi`, always.
9.  Report to LUnit (Component 8).
10. Return on `error out` only framework errors (engine load, config), so that
    LUnit can tell an error apart from a test failure. Spike S2 checks how LUnit
    shows each.

Everything runs sequentially. There are no step timeouts (NG8).

### Component 7: Failure detection

*   **The error wire is the only failure channel.** A step fails when its
    `error out` carries an error. Pending is error 5401.
*   **Assertion helpers** (`Assert Equal.vi`, `Assert True.vi`,
    `Assert In Range.vi`, `Assert Contains.vi`, `Fail.vi`, `Pending.vi`) never
    call LUnit. They set error 5400 with expected, actual and the helper name in
    the message.
*   **The runner is the only component that reports to LUnit.**
*   **Invariants:** the per-scenario result and the LUnit row never disagree;
    the LUnit row fails if and only if at least one scenario failed; a failing
    scenario never stops later scenarios, except after a failed cleanup (step
    7.5).
*   **Plain LUnit assertions in step VIs:** Check warns when a step VI's
    hierarchy calls LUnit assertion VIs (Component 10). Because the World is not
    a Test Case, those VIs are not at hand inside step VIs.
*   **LMock (Q2, spike S6):** the target design is a `Verify Mocks` step or a
    call in `After Scenario.vi` that turns LMock's verification result into
    error 5400 for that scenario. If S6 shows LMock can only report through
    LUnit, spike S4 checks whether user code can read LUnit's "failed so far"
    state, so the runner can turn a new LUnit failure into a failure of the
    current scenario. Only if S4 finds no way does the design record that mock
    failures are reported at feature level only, and G7 is narrowed
    accordingly.
*   **Known gap:** a step VI that clears its own error wire hides its failure.
    The documentation and the step template say so.

### Component 8: Reporting

*   **LUnit assertions**, per feature test: first a summary assertion
    (`3 of 20 scenarios failed: <names>` or `20 of 20 scenarios passed`), then
    one assertion per executed step, in the format
    `<file>:<line> Scenario "<name>" [row n: k=v] <STATUS> at step "<keyword> <text>" (line L)[: <message>]`.
*   **Per-scenario JUnit XML**: one file per feature,
    `<report dir>/lunitbdd-<feature>.xml`, rewritten after each scenario, so after an aborted run it holds every
    scenario finished so far (see file 28 for the one moment when it does not):
    *   one `testsuite` per feature, named after the feature;
    *   one `testcase` per pickle: classname = feature file path, name =
        scenario name plus ` [row n: k=v]` for Examples rows;
    *   `failure` for failed scenarios with the failing step's message;
        `skipped` for scenarios not selected, not run, or after a cleanup
        failure, with the reason;
    *   properties: `requirements` (comma-separated IDs from tags with the
        configured prefix, including feature-level tags), `tags`, `file`,
        `line`;
    *   `system-out`: the scenario's steps with status and duration.

    Test case names are the names option C would give per-scenario methods, so
    CI history carries over if option C is added.
*   **Run log**: `<report dir>/lunitbdd-run.log`, one line before each step
    call, flushed, so a hang or crash shows the last step that started.

### Component 9: Step catalog and trace matrix

*   **`steps.md`** is written by Check from the registry and the plan's
    parameter types. One entry per registered step: keyword, expression,
    parameters with types, description, example sentence, and the step VI name.
    Grouped by keyword, then sorted by expression. It contains no counts or
    dates, so it only changes when the registry changes.
*   **`traceability.md`** is written by Check from all feature files: one row
    per requirement ID with the scenarios (feature, name, line) that carry it.
    If `requirements_file` is set in `lunitbdd.ini` (a text file with one ID per
    line), the matrix also lists IDs no scenario covers, and Check warns about
    tags whose ID is not in that list.
*   Both files are committed. CI regenerates them and fails if `git diff` shows
    a change.
*   Results per requirement come from the `requirements` property in the
    per-scenario JUnit file, not from the matrix. A later Jira (Xray) or
    Polarion import maps that property (Q7).

### Component 10: Headless Check

`LUnitBDD Check.vi` runs without UI through g-cli or LabVIEWCLI. Inputs: the
project root (it finds `lunitbdd.ini` there) and an optional tag expression. It
finds feature files and pairs them with classes by name, loads each feature
class by path, calls `Create World.vi` and `Steps.vi`, and calls
`Plan Feature.vi` for each file without executing anything.

| Finding | Severity |
| --- | --- |
| Parse error, invalid Cucumber Expression | Error |
| Feature file without class, class without feature file, illegal file name | Error |
| Undefined or ambiguous step in a selected scenario | Error |
| Undefined step in a `@wip` scenario | Warning, listed in the developer backlog |
| Committed `@focus` tag or a narrowing tag expression in the committed ini | Error |
| Step used under a different keyword than registered | Warning |
| Step VI hierarchy calls LUnit assertion VIs | Warning |
| Requirement tag not in `requirements_file` | Warning |
| Characters outside the Windows code page in a feature file | Warning |
| `steps.md` or `traceability.md` content changed | Written; CI fails on the diff |

Exit codes: 0 without errors, 1 with at least one error, 2 for a framework
failure (engine did not load, config invalid). Output goes to standard output
and to `<report dir>/lunitbdd-check.md`, which the CI job appends to the GitHub
job summary.

### Component 11: Configuration

*   One file, `lunitbdd.ini`, at the project root. The runner finds it by
    searching upward from the feature file.
*   Keys and defaults: `features_dir = features`;
    `tags = not @skip and not @wip`; `report_dir = test-results/lunitbdd`;
    `requirement_tag_prefix = REQ-`; `requirements_file =` (empty, off).
*   One exception: the environment variable `LUNITBDD_TAGS` overrides `tags`,
    for CI.
*   Built-in tags: `@skip` never runs; `@wip` runs only when the tag expression
    names it; `@focus` has no built-in meaning and is used with a local tag
    expression (CUJ 6).

### Component 12: CI on GitHub Actions

One job on a GitHub-hosted Windows runner, using NI's Windows LabVIEW container,
so the 16-minute image pull happens once per run:

1.  Check out the repository; pull and start the container (Q1, spike S5).
2.  Install LUnit-BDD, LUnit and LMock with LVPM (Q8, spike S7).
3.  Run `LUnitBDD Check.vi`. Append `lunitbdd-check.md` to the job summary.
4.  Fail if `git diff --exit-code steps.md traceability.md` reports a change.
5.  Run LUnit through its command line on the project.
6.  Publish all JUnit files under `test-results/` with
    `mikepenz/action-junit-report`, which shows them in the PR check summary
    and as annotations.
7.  Upload `test-results/` as a job artifact.

Steps 5 to 7 run even if step 3 or 4 failed, so QA always sees scenario
results.

### Component 13: Golden tests at the engine interface

*   C# side, run with `dotnet test`: the official `cucumber/gherkin` test data
    (expected pickles), the `cucumber-expressions` and tag-expressions test
    data, and a project-owned suite for matching, ambiguity, suggestions,
    encoding (Ω, µ, umlauts) and a de-DE locale.
*   C# side, rendering: golden output files for `steps.md`, `traceability.md`,
    the per-scenario JUnit XML and the Check report, compared byte for byte.
    The JUnit output is also validated against a JUnit XML schema.
*   G side, run with LUnit: the same Gherkin test data and golden output files
    through the six interface operations of the .NET child, compared field by
    field and byte for byte. A future G engine must pass this suite.

### Component 14: Distribution

*   One LVPM package, MIT licensed (Q8). It depends on LUnit and installs:
    `vi.lib\LUnitBDD\` (library, classes, templates, helpers, Check),
    the engine in `vi.lib\LUnitBDD\Engine\<version>\`, the error code file, and
    an example project with a simulated power supply and LMock mocks.
*   Prerequisite: .NET Framework 4.8.
*   Until Gate 2 passes, the package description says
    "verified on LabVIEW 2026 64-bit only".

### Component 15: Building with labview-mcp

labview-mcp regenerates a whole VI from AIXML and loses layout and icons. VIs are
split into three tiers:

*   **Tier A, regenerated freely:** internal subVIs with no user-facing type.
    AIXML is committed as their reviewable source.
*   **Tier B, generated once, cleaned up by hand, then frozen:** the runtime core
    and the .NET engine child. Extended only by adding small subVIs. AIXML is
    committed.
*   **Tier C, frozen at pilot start:** the public API (World base class, Step
    Context, step template, feature template, Add and assertion helpers, public
    typedefs, error codes) and the example project. Hand-finished; the VI is the
    source; changed only in a major version.
*   All text logic lives in C#. labview-mcp output uses only constructs that
    LabVIEW 2020 has. A release step runs an icon and cleanup pass. Shipped
    tooling contains no labview-mcp dependency.

### Error codes

LUnit-BDD reserves 5400 to 5409 (to be checked against other packages before
freezing): 5400 assertion failed, 5401 pending, 5402 undefined step, 5403
ambiguous step, 5404 parse error, 5405 feature file not found, 5406 engine load
failed, 5407 engine interface version mismatch, 5408 hook failed, 5409
configuration invalid.

### Versioning

*   Semantic versioning for the package. Tier C changes need a major version.
*   Each `Run Feature.vi` copy carries the VI tag `LUnitBDD.TemplateVersion`.
*   The engine interface version is checked by `Engine Info.vi` (error 5407).
*   Generated JSON (engine wire format) carries `schemaVersion`.

### Dependencies to verify

| Dependency | Assumption | Checked by |
| --- | --- | --- |
| LUnit 2.x | Discovers public methods of Test Case subclasses three levels deep; reports `error out` apart from failures; handles 0 and about 300 assertions per test | S2, then a regression test in LUnit-BDD's own suite |
| LabVIEW 2026 .NET | Loads a merged .NET Framework 4.8 DLL from vi.lib without config edits | S1 |
| LMock | Verification result readable inside a scenario | S6 |
| NI Windows container | LabVIEW licensed and runnable on a GitHub-hosted Windows runner | S5 |
| LVPM | Hosts LUnit and LMock, installs headless, supports the minimum version | S7 |
| LabVIEW 2020 SP1 | Source saves back from 2026 and runs | S0 (first attempt), Gate 2 |

### Spike plan (before any production VI)

*   **S0, labview-mcp:** generate one VI per needed construct (LVOOP override
    with Call Parent Method, strict static VI reference and Call By Reference,
    .NET node, typedef, VI tag). Regenerate one and record what survives. Save
    each to LabVIEW 2020 and record the warnings.
*   **S1, .NET engine (go/no-go for the runtime):** pin package versions, build
    the merged DLL, load it from a vi.lib-style folder in LabVIEW 2026 64-bit,
    confirm the runtime it uses, run one plan on a 50-scenario feature, decode
    it with Unflatten From JSON, check the UTF-8 round trip and a de-DE locale.
*   **S2, LUnit:** test discovery three levels deep, error versus failure, 0
    and 300 assertions, message length in the UI and JUnit XML, sequential
    execution, LUnit's minimum LabVIEW version.
*   **S3, Call By Reference:** strict calls to public step VIs on the World,
    reentrancy setting.
*   **S5, CI container:** pull time, licensing, Windows version match, running
    g-cli and the LUnit command line inside it.
*   **S6, LMock:** how a broken expectation is reported and whether it can be
    read inside a scenario.
*   **S7, LVPM:** minimum LabVIEW version, availability of LUnit and LMock,
    headless install in the container.
*   **S4, LUnit assertion state (conditional):** runs only if S6 shows that
    LMock reports broken expectations through LUnit assertions. Find where
    LUnit stores assertion state and whether user code can read "failed so
    far" inside a test, so mock failures can be tied to the scenario that
    caused them. Not needed otherwise, because the assertion helpers never call
    LUnit.

### Decision log

| ID | Decision | Source |
| --- | --- | --- |
| D1 | Windows only | Brief R2 |
| D2 | .NET engine for parsing, tags, expressions and matching, behind a swappable G interface | Brief R3, R9 |
| D3 | QA writes features, developers write steps; QA never uses LabVIEW | Brief R4; drafting |
| D4 | QA-readable `steps.md` is a v1 must-have | Brief R5 |
| D5 | Public, MIT, distributed through LVPM only | Brief R6, changed in drafting (was VIPM) |
| D6 | Success is one real company project (G9 gates) | Brief R7 |
| D7 | Develop in LabVIEW 2026, pilot on 2026 64-bit, minimum 2020 SP1 by Save for Previous (assumed) | Brief R10 |
| D8 | One LUnit test per feature file (option A) | Brief R11 |
| D9 | Per-scenario JUnit XML | Brief R12 |
| D10 | Reviewer splits as accepted in brief R13 | Brief R13 |
| D11 | CI: GitHub Actions on NI's Windows container, results via `mikepenz/action-junit-report` | Drafting |
| D12 | Requirement tracing via `@REQ-` tags, JUnit `requirements` property, committed `traceability.md` | Drafting |
| D13 | No hardware in the pilot suite; LMock; sequential execution | Drafting |
| D14 | QA feedback only from the full LabVIEW CI job (no fast lint job) | Drafting |
| D15 | The World is linked through one project feature base class overriding `Create World.vi` | Drafting |
| D16 | Feature files pair with feature classes by name, in the same folder | Drafting |
| D17 | All output files are formatted in C#, through four render operations on the engine interface | Drafting |

### Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| The merged DLL does not load in LabVIEW 2026 | No runtime at all | S1 first; no production VI before it passes |
| LMock reports only through LUnit | Mock failures not tied to a scenario | S6, then S4 if needed; narrow G7 for mock checks only if S4 finds no way |
| LVPM lacks LUnit, LMock or old LabVIEW support | Two-tool install or a higher minimum | S7 before packaging; Gate 2 rollback rule |
| 20+ minute QA feedback loop | QA writes fewer scenarios | Accepted (D14); fast lint job is the first Future Improvement |
| QA renames a feature file | Pairing breaks until a developer renames the class | Check names the fix; documented in the QA guide |
| Long assertion lists per LUnit row | Failures hard to find in the LUnit UI | Summary assertion first; per-scenario JUnit for CI |
| labview-mcp regeneration loses layout or VI tags | Unreadable or broken VIs | Tiers A to C; S0 |
| Save-back to 2020 fails late | Public minimum moves up | S0 first attempt; Gate 2 rollback rule |

## Alternatives Considered

### Platform and engine

#### Alternative A1: Support NI Linux Real-Time

*   **Pros**: tests could run on RT targets next to deployed code.
*   **Cons**: forces a pure-G engine, since RT has no .NET; adds RT deployment
    and path handling.
*   **Reason for Rejection**: Rejected by author: Windows only. No adopter needs
    RT, and RT was the only reason for a pure-G runtime.

#### Alternative A2: Support LabVIEW for Linux desktop (the pilot's existing Linux container)

*   **Pros**: the pilot's existing end-to-end jobs already run on NI's Linux
    container, which pulls faster than the Windows image.
*   **Cons**: LabVIEW for Linux has no .NET nodes. It needs either the engine as
    a separate command-line program per platform, called with System Exec, or a
    pure-G engine. Whether LUnit runs on LabVIEW for Linux is unverified.
*   **Reason for Rejection**: Rejected by author: the Windows container's 20 GB
    image and 16-minute pull are acceptable for a one-person project, and
    Windows-only keeps the in-process .NET engine.

#### Alternative A3: Pure-G engine in v1

*   **Pros**: no .NET, no assembly loading risk, one language, would also allow
    Linux and RT later.
*   **Cons**: a Gherkin parser, pickle compiler, all languages in
    `gherkin-languages.json`, Cucumber Expressions, tag expressions and a
    matcher, all in G. This was the largest work item of the earlier design and
    the part labview-mcp is least suited to.
*   **Reason for Rejection**: Rejected by author: deferred behind the engine
    interface in favor of the official Cucumber .NET libraries. A pure-G engine
    remains possible as another child class that must pass the same golden
    suite.

#### Alternative A4: .NET for parsing only, everything else in G

*   **Pros**: .NET runs only at load time; matching stays in one regex dialect
    in G; a later G port is smaller.
*   **Cons**: a hand-written Cucumber Expressions translator in G. The earlier
    design's version already had a grouping bug in `{string}` that shifted every
    later argument by one.
*   **Reason for Rejection**: Rejected by author: .NET does everything it can,
    using the official Cucumber Expressions and Tag Expressions libraries,
    behind one swappable interface.

#### Alternative A5: Per-step match calls with a registry handle

*   **Pros**: matching stays simple to explain; no up-front work for filtered
    scenarios.
*   **Cons**: a handle is .NET state crossing an interface meant to carry only
    plain data; its lifetime across IDE runs is undefined; a G port would have
    to copy a stateful object model. Gherkin step text is fixed after
    compilation, so per-step calls gain nothing.
*   **Reason for Rejection**: one stateless plan call per feature, accepted by
    the author with the reviewers' agreed points (brief R13).

#### Alternative A6: Walk the .NET Gherkin object model from G with property nodes

*   **Pros**: no project-written C# for serialization.
*   **Cons**: slow, verbose, leaks references, handles generics poorly, and is
    hard for labview-mcp to generate.
*   **Reason for Rejection**: dominated by a C# method that returns one JSON
    document per call, decoded with Unflatten From JSON.

#### Alternative A7: Bundled Gherkin command-line tool as a fallback

*   **Pros**: no in-process .NET for parsing if the DLL does not load.
*   **Cons**: covers parsing only, not Cucumber Expressions, tag expressions or
    matching, so it is no longer a full fallback.
*   **Reason for Rejection**: not planned. If S1 fails, the design is revisited
    (A2's separate-program variant and A3 are the known options).

#### Alternative A8: Raw regular-expression step definitions in v1

*   **Pros**: some sentences are easier to match with a regex than with a
    Cucumber Expression.
*   **Cons**: with matching in .NET, user regexes would be .NET Regex. A future
    G engine would use PCRE, which differs in lookbehind, named groups and
    Unicode classes, and the golden suite cannot cover user-written regexes.
*   **Reason for Rejection**: cut from v1 (NG11) to keep the engine swap
    testable. Adding it later as an opt-in breaks nothing.

### Binding and runtime

#### Alternative B1: One generated LUnit method per scenario (earlier design)

*   **Pros**: one LUnit row per scenario; single scenarios run from LUnit's run
    arrow.
*   **Cons**: a new or renamed scenario does not run until a developer runs the
    generator in LabVIEW; renamed scenarios leave orphaned VIs; needs the most
    VI scripting.
*   **Reason for Rejection**: Rejected by author for v1. QA, who never use
    LabVIEW, would depend on a developer for every scenario edit.

#### Alternative B2: Per-scenario generation, create only

*   **Pros**: no delete or rename dialogs.
*   **Cons**: the same dependency on a developer for new and renamed scenarios;
    orphans removed by hand.
*   **Reason for Rejection**: Rejected by author for v1, for the same reason as
    B1.

#### Alternative B3: Per-scenario methods plus a catch-all for unbound scenarios ("option C")

*   **Pros**: per-scenario LUnit rows where bound, while new scenarios still run
    through the catch-all.
*   **Cons**: brings back the generator and Sync.
*   **Reason for Rejection**: Deferred by author as the upgrade path. The
    runtime core already takes a scenario selector, and per-scenario JUnit
    names already match what option C would generate.

#### Alternative B4: LUnit parameterized or dynamic tests

*   **Pros**: could give per-scenario LUnit rows without generated VIs.
*   **Cons**: unknown whether LUnit supports it.
*   **Reason for Rejection**: not needed under option A; relevant only to
    option C.

#### Alternative B5: The World is the feature's Test Case object

*   **Pros**: one class fewer; Setup and Teardown hold resources directly.
*   **Cons**: step VIs must be protected or LUnit runs them as tests; plain LUnit
    assertions are within reach inside steps, which breaks G7; protected Call
    By Reference needed checking.
*   **Reason for Rejection**: replaced by a separate World class, accepted by
    the author with the reviewers' agreed points (brief R13).

#### Alternative B6: World linked by an override in every feature class, or by a path in `lunitbdd.ini`

*   **Pros**: per-feature override: one inheritance level fewer, different
    Worlds possible. Ini path: no extra class.
*   **Cons**: per-feature override: one more VI per feature, and mixed Worlds
    make the flat `steps.md` wrong. Ini path: step VIs leave the static
    dependency tree, so missing VIs show only at run time.
*   **Reason for Rejection**: Rejected by author in favor of one project feature
    base class (D15).

#### Alternative B7: Feature file pairing by a path constant in `Run Feature.vi`, or by a mapping in `lunitbdd.ini`

*   **Pros**: free naming of classes and files.
*   **Cons**: path constant: Check needs VI scripting or a special run mode to
    read it. Ini mapping: a third place to keep in sync.
*   **Reason for Rejection**: Rejected by author in favor of pairing by name in
    the same folder (D16).

#### Alternative B8: Assertion wrappers that set a flag in Step Context (earlier design)

*   **Pros**: plain LUnit assertions still appear in the LUnit report.
*   **Cons**: does not work: Step Context is an input only, so the flag never
    reaches the runner. A plain LUnit assertion failure turns the feature row
    red while the scenario report says passed.
*   **Reason for Rejection**: replaced by error-wire assertions that never call
    LUnit (Component 7).

#### Alternative B9: Depend on an upstream LUnit "failed so far" query

*   **Pros**: plain LUnit assertions could stop a scenario.
*   **Cons**: does not exist today (unverified); LUnit-BDD would depend on an
    upstream change.
*   **Reason for Rejection**: not needed with error-wire assertions. Can be
    requested from Astemes without the design depending on it.

#### Alternative B10: Per-row generated methods for Scenario Outlines

*   **Pros**: one LUnit row per Examples row.
*   **Cons**: rows change more often than scenarios; every table edit would need
    regeneration.
*   **Reason for Rejection**: rejected in the earlier design; moot under
    option A.

### Reporting, catalog and tooling

#### Alternative C1: Cucumber Messages NDJSON stream with official formatters

*   **Pros**: the current official Cucumber format; official formatters produce
    JUnit XML and HTML reports.
*   **Cons**: needs Node or another formatter host in CI; .NET formatter ports
    unverified.
*   **Reason for Rejection**: Rejected by author: per-scenario JUnit XML (D9),
    which GitHub Actions shows without extra tools. Can be added later as a
    second writer over the same result data.

#### Alternative C2: Legacy Cucumber JSON report (earlier design)

*   **Pros**: read by Jenkins Cucumber Reports, Allure and test management
    tools.
*   **Cons**: GitHub's test views do not read it; no adopter tool needs it.
*   **Reason for Rejection**: cut from v1 (NG11).

#### Alternative C3: Machine-readable catalog (`steps.json`) and a fast QA lint job without LabVIEW

*   **Pros**: QA would get undefined-step and parse feedback in about a minute
    on a plain Ubuntu runner, from the same engine code.
*   **Cons**: a second committed generated file with its own staleness rule, a
    command-line build of the engine, and one more CI job; false "undefined"
    results when a developer forgets to regenerate the file.
*   **Reason for Rejection**: Rejected by author (D14): QA feedback comes only
    from the full LabVIEW job. Listed first under Future Improvements.

#### Alternative C4: Step metadata in VI tags with a generated registration VI

*   **Pros**: the step VI alone defines the step; registration is generated.
*   **Cons**: needs a generator, which v1 does not have; labview-mcp may drop VI
    tags on regeneration (S0).
*   **Reason for Rejection**: replaced by `Description` and `Example` inputs on
    the `Add` helpers.

#### Alternative C5: Step registration by naming convention or by scanning VI descriptions

*   **Pros**: no registration code.
*   **Cons**: hidden rules; scanning needs VI scripting; step VIs may fall out of
    the build dependency tree.
*   **Reason for Rejection**: rejected in the earlier design in favor of
    visible registration with static references.

#### Alternative C6: Strict keyword matching (pytest-bdd behavior)

*   **Pros**: a Given step cannot be used as a When step by accident.
*   **Cons**: differs from Cucumber and the VS Code extension; a registered
    sentence under another keyword shows as undefined, which confuses QA.
*   **Reason for Rejection**: keyword-agnostic matching with a Check warning,
    accepted by the author (brief R13). Strict mode can be added later as an
    option.

#### Alternative C7: Format output files in G, or in a separate .NET reporting class

*   **Pros**: G: the engine interface stays at two operations and a G engine
    swap replaces only parsing and matching. Separate .NET class: cheap C#
    tests with a small engine interface.
*   **Cons**: G: string and XML building in G is the diagram type labview-mcp
    handles worst and is harder to test. Separate .NET class: .NET would remain
    required for reports even after a pure-G engine swap.
*   **Reason for Rejection**: Rejected by author in favor of render operations on
    the engine interface (D17). Cost accepted: a G engine must reproduce the
    file formats too.

### Distribution and CI

#### Alternative D1: Distribute through VIPM, or through both VIPM and LVPM

*   **Pros**: VIPM is where most LabVIEW community tools are found today, and it
    supports old LabVIEW versions. Both would reach everyone.
*   **Cons**: VIPM only goes against the author's choice of LVPM; both means two
    package definitions, builds and release steps for one developer.
*   **Reason for Rejection**: Rejected by author: LVPM only (D5). Its unknowns
    are Q8 and spike S7.

#### Alternative D2: A self-hosted Windows CI runner with LabVIEW installed

*   **Pros**: no 16-minute image pull per run.
*   **Cons**: a machine and license to maintain.
*   **Reason for Rejection**: not chosen. The author chose NI's Windows
    container on GitHub-hosted runners (D11) and accepted the pull time. A
    self-hosted runner remains an option if pull time becomes a problem.

#### Alternative D3: Embed features or plans in built applications

*   **Pros**: scenarios could run inside a built application.
*   **Cons**: no adopter needs it; feature text alone no longer removes .NET,
    because matching runs in .NET.
*   **Reason for Rejection**: out of scope (NG6). The future path is to embed
    the serialized Feature Plan, which needs neither .NET nor a matcher.

--------------------------------------------------------------------------------

## Non-Functional Requirements

*   **Performance.** The suite runs sequentially, so total time is the sum of
    all features. Target: one `Plan Feature` call on a 50-scenario feature
    under 500 ms, and runner overhead per step under 5 ms, excluding the step
    VI itself. Both are measured in spike S1 and by a timing test in the G
    suite. The 16-minute container pull dominates CI time and is accepted
    (D11, D14).
*   **Security and privacy.** No network access at run time. The engine DLL is
    loaded only from LUnit-BDD's own versioned vi.lib folder. Feature files,
    reports and logs stay in the repository workspace. No secrets are involved.
*   **Rollout and rollback.**
    *   Semantic versioning; Tier C public API changes only in a major version.
    *   The engine installs in a versioned folder, so a new version never
        overwrites a locked DLL; downgrading is reinstalling the older LVPM
        package.
    *   `Run Feature.vi` copies contain one call and a template version tag, so
        user projects pick up fixes without editing their feature classes.
    *   Gate 2 rollback: if the 2020 SP1 check fails, publish with the oldest
        tested LabVIEW version as the minimum and lower it later.
*   **Compatibility.** LabVIEW 2026 64-bit is verified at Gate 1. LabVIEW 2020
    SP1 32-bit and 64-bit are the target minimum, verified at Gate 2. .NET
    Framework 4.8 is required. The supported LUnit range is the version tested
    at Gate 1 up to the next major version.

--------------------------------------------------------------------------------

### Additional Resources

*   `concepts_brief.md`: the brainstorm brief with all resolved decisions and
    both Goldfish review rounds.
*   `LUnit-BDD Design Document.md`: the earlier design (pure G, per-scenario
    generation, Real-Time). Superseded by this document.
*   Cucumber: `cucumber/gherkin` (parser and test data),
    `cucumber/cucumber-expressions`, `cucumber/tag-expressions`.
*   pytest-bdd, the model for running scenarios as tests of the host framework.
*   Astemes LUnit 2.x and LMock.
*   SAS Approval Tests (`sas_lib_approval_tests` on vipm.io), the closest
    existing LabVIEW package.

### Future Improvements

*   **Fast QA lint job without LabVIEW** (C3): commit a machine-readable
    registry export and run the engine as a .NET command-line tool on a plain
    Ubuntu runner, so QA get undefined-step feedback in about a minute. First
    candidate if QA find the 20-minute loop too slow.
*   **Option C** (B3): per-scenario LUnit methods plus a catch-all, through the
    scenario selector the core already has.
*   **Jira (Xray) or Polarion import** of the per-scenario JUnit file, by
    mapping the `requirements` property (Q7).
*   **Pure-G engine** as another engine child that passes the golden suite.
*   **Parallel execution**, with the resource locks of the earlier design.
*   **Cucumber Messages NDJSON output** as a fifth render operation.
*   **A portable raw-regex step kind** and an optional strict keyword mode.
*   **Embedding the serialized Feature Plan in built applications.**

--------------------------------------------------------------------------------

## Detailed Implementation Plan

### Repository layout

```text
LUnit-BDD/
  README.md  LICENSE  CHANGELOG.md
  docs/        designs, QA guide, developer guide, glossary
  engine/      C# solution: LUnitBDD.Engine and its tests
  source/      LabVIEW 2026 sources: LUnitBDD.lvlib
  tests/       LabVIEW tests of the framework itself (LUnit)
  examples/    PowerSupply example project
  packaging/   LVPM package definition
  .github/     CI workflows
```

All LabVIEW sources are saved in LabVIEW 2026. Paths below are relative to the
repository root. Tier (A, B, C) follows Component 15.

### Target Files to Create/Modify

#### Engine (C#)

##### 1. `engine/LUnitBDD.Engine.sln` (Create)

*   **Type / Scope**: .NET solution.
*   **Proposed Changes**: contains `LUnitBDD.Engine` and
    `LUnitBDD.Engine.Tests`. Needed so `dotnet build` and `dotnet test` run
    both projects in one command.

##### 2. `engine/Directory.Build.props` (Create)

*   **Type / Scope**: shared build settings.
*   **Proposed Changes**: target framework `net48`, `PlatformTarget AnyCPU`,
    `Deterministic true`, the globalization analyzers (CA1304, CA1305, CA1307,
    CA1309) as errors so no code depends on the current culture, assembly
    version from one `Version` property, strong-name key
    path. Keeps both projects on identical settings so the DLL loaded in
    LabVIEW matches the one tested.

##### 3. `engine/src/LUnitBDD.Engine/LUnitBDD.Engine.csproj` (Create)

*   **Type / Scope**: C# class library.
*   **Proposed Changes**: references pinned versions of the Gherkin,
    Cucumber.Messages (if required by Gherkin), Cucumber.CucumberExpressions
    and Cucumber.TagExpressions packages, recorded in spike S1. A post-build
    step merges all dependencies into `LUnitBDD.Engine.dll` and internalizes
    them (ILRepack), so LabVIEW loads one assembly with no binding redirects.

##### 4. `engine/src/LUnitBDD.Engine/EngineApi.cs` (Create)

*   **Type / Scope**: public entry points called from LabVIEW.
*   **Proposed Changes**: one static class with six static methods, each taking
    and returning `byte[]` (UTF-8):
    `EngineInfo()`, `PlanFeature(byte[] requestJson)`,
    `RenderResults(byte[] requestJson)`, `RenderCatalog(byte[] requestJson)`,
    `RenderTrace(byte[] requestJson)`, `RenderCheckReport(byte[] requestJson)`.
    Every method catches all exceptions and returns a JSON error object with an
    LUnit-BDD error code, so no .NET exception reaches LabVIEW as error 1172.
    This is the only public type in the DLL.

##### 5. `engine/src/LUnitBDD.Engine/Contracts/` (Create)

*   **Type / Scope**: request and response classes.
*   **Proposed Changes**: one class per G typedef (Registry Entry, Plan Request,
    Feature Plan, Pickle, Plan Step, Parse Error, Registry Error, Definition
    Info, Scenario Result, Step Result, Check Finding, Render requests, Engine
    Info, Error Result). Property names and enum values are identical to the
    G typedef field names, because Unflatten From JSON matches by name. Every
    top-level response carries `schemaVersion`. Serialization uses fixed
    settings: no culture, enums as strings, empty arrays emitted as `[]`.

##### 6. `engine/src/LUnitBDD.Engine/Planning/FeaturePlanner.cs` (Create)

*   **Type / Scope**: plan operation.
*   **Proposed Changes**: reads the feature file by path as UTF-8, parses it with
    the official Gherkin parser, compiles pickles, evaluates the tag expression
    per pickle (selected flag), extracts requirement IDs by prefix (feature and
    scenario tags), and calls the matcher for every step. Returns parse errors
    instead of throwing. Keeps the AST node id per pickle for option C.

##### 7. `engine/src/LUnitBDD.Engine/Matching/StepMatcher.cs` (Create)

*   **Type / Scope**: project-written matcher.
*   **Proposed Changes**: compiles each registry expression once per call with
    the official Cucumber Expressions library; reports invalid expressions as
    registry errors. For each step text: collects all matching definitions,
    keyword-agnostic. One match: definition index plus captured groups as raw
    strings and parameter type names. None: undefined. Several: ambiguous with
    all candidate indices. Adds a keyword-mismatch hint when the matching
    definition was registered under another keyword. Never converts numbers.

##### 8. `engine/src/LUnitBDD.Engine/Matching/Suggestions.cs` (Create)

*   **Type / Scope**: near-miss suggestions.
*   **Proposed Changes**: for undefined steps, ranks definitions by token edit
    distance between the step text and each expression's literal text, and
    returns the three nearest. Deterministic tie-break by registry order.

##### 9. `engine/src/LUnitBDD.Engine/Matching/SnippetGenerator.cs` (Create)

*   **Type / Scope**: text snippet for undefined steps.
*   **Proposed Changes**: proposes a Cucumber Expression by replacing integers,
    decimals and quoted strings with `{int}`, `{float}` and `{string}`, and
    returns the ready-made registration line
    (`Add Given.vi: "<expression>"`) shown in Check's developer backlog.

##### 10. `engine/src/LUnitBDD.Engine/Rendering/JUnitRenderer.cs` (Create)

*   **Type / Scope**: per-scenario JUnit XML.
*   **Proposed Changes**: from a Feature Plan and Scenario Results, writes the
    XML described in Component 8: `testsuite` per feature, `testcase` per
    pickle with name `<scenario>[ row n: k=v]`, `failure` and `skipped`
    elements, properties `requirements`, `tags`, `file`, `line`, and
    `system-out` with the step list. Uses an XML writer, so escaping is never
    done by hand.

##### 11. `engine/src/LUnitBDD.Engine/Rendering/CatalogRenderer.cs` (Create)

*   **Type / Scope**: `steps.md`.
*   **Proposed Changes**: one section per keyword, entries sorted by
    expression, each with expression, parameters and types, description,
    example sentence, step VI name. No dates or counts, so output changes only
    when the registry changes.

##### 12. `engine/src/LUnitBDD.Engine/Rendering/TraceRenderer.cs` (Create)

*   **Type / Scope**: `traceability.md`.
*   **Proposed Changes**: one table row per requirement ID, sorted, listing
    feature file, scenario name and line. With a requirement ID list: an
    "Uncovered requirements" section and a list of tagged IDs missing from the
    list.

##### 13. `engine/src/LUnitBDD.Engine/Rendering/CheckReportRenderer.cs` (Create)

*   **Type / Scope**: `lunitbdd-check.md`.
*   **Proposed Changes**: errors first, then warnings, then the developer
    backlog of undefined steps grouped by proposed expression, each with every
    location and the snippet line. Written for the GitHub job summary.

##### 14. `engine/tests/LUnitBDD.Engine.Tests/LUnitBDD.Engine.Tests.csproj` (Create)

*   **Type / Scope**: xUnit test project, `net48`.
*   **Proposed Changes**: references the engine project and the test data
    folder.

##### 15. `engine/tests/LUnitBDD.Engine.Tests/GherkinGoldenTests.cs` (Create)

*   **Type / Scope**: golden tests.
*   **Proposed Changes**: for every `.feature` file in the official good test
    data, plans it with an empty registry and compares names, steps, tags,
    lines, arguments and Examples rows with the official expected pickles. For
    the bad test data, compares parse errors.

##### 16. `engine/tests/LUnitBDD.Engine.Tests/ExpressionAndTagGoldenTests.cs` (Create)

*   **Type / Scope**: golden tests.
*   **Proposed Changes**: runs the official Cucumber Expressions and tag
    expressions test data through the matcher and planner.

##### 17. `engine/tests/LUnitBDD.Engine.Tests/MatcherTests.cs` (Create)

*   **Type / Scope**: unit tests.
*   **Proposed Changes**: single match with arguments; undefined; ambiguous with
    all candidates; keyword-agnostic match with mismatch hint; nearest three
    suggestions; invalid expression as registry error; `{string}` followed by
    `{int}` keeps argument order.

##### 18. `engine/tests/LUnitBDD.Engine.Tests/EncodingAndLocaleTests.cs` (Create)

*   **Type / Scope**: unit tests.
*   **Proposed Changes**: a feature containing Ω, µ and umlauts round-trips
    byte for byte through plan and render; all tests repeated with the thread
    culture set to de-DE and de-CH, checking that `3.3` is captured as the
    string `3.3`.

##### 19. `engine/tests/LUnitBDD.Engine.Tests/RenderGoldenTests.cs` (Create)

*   **Type / Scope**: golden tests.
*   **Proposed Changes**: renders fixed inputs and compares byte for byte with
    files in `engine/testdata/golden/`; validates JUnit output against the
    schema in `engine/testdata/junit.xsd`.

##### 20. `engine/testdata/cucumber/` (Create)

*   **Type / Scope**: vendored test data.
*   **Proposed Changes**: copies of the official Gherkin, Cucumber Expressions
    and tag expressions test data at the pinned versions, with their MIT
    license files and a `SOURCE.md` naming the upstream commit. Shared by the
    C# and the G golden suites.

##### 21. `engine/testdata/golden/` and `engine/testdata/junit.xsd` (Create)

*   **Type / Scope**: golden output files.
*   **Proposed Changes**: expected `steps.md`, `traceability.md`, JUnit XML and
    Check report for fixed inputs, plus their input JSON files. The G suite
    reuses them.

#### LabVIEW framework (`source/`)

##### 22. `source/LUnitBDD.lvlib` (Create)

*   **Type / Scope**: LabVIEW library, Tier C.
*   **Proposed Changes**: owns every framework class and VI. Public items are
    exactly the Tier C API; everything else is private or community scope.

##### 23. `source/Typedefs/*.ctl` (Create)

*   **Type / Scope**: typedefs, Tier C for public ones.
*   **Proposed Changes**: Registry Entry, Plan Options, Feature Plan, Pickle,
    Plan Step, Parse Error, Registry Error, Definition Info, Scenario Result,
    Step Result, Step Status enum (passed, failed, pending, undefined,
    ambiguous, skipped, not run), Check Finding, Engine Info, Config. Field
    names match the C# contracts exactly. All text fields are strings holding
    UTF-8 bytes.

##### 24. `source/Engine/LUnitBDD Engine.lvclass` (Create)

*   **Type / Scope**: abstract interface class, Tier C.
*   **Proposed Changes**: six dynamic-dispatch methods, `Engine Info.vi`,
    `Plan Feature.vi`, `Render Results.vi`, `Render Catalog.vi`,
    `Render Trace.vi`, `Render Check Report.vi`, each returning error 5406 by
    default ("no engine"). Also `Interface Version.vi` returning the constant
    the G code was built for.

##### 25. `source/Engine/DotNet/LUnitBDD DotNet Engine.lvclass` (Create)

*   **Type / Scope**: .NET engine child, Tier B.
*   **Proposed Changes**: overrides all six methods. Each flattens its input
    typedef to JSON, calls the matching `EngineApi` method through a .NET node
    with the DLL path from `Engine Path.vi`, checks for a JSON error object,
    and unflattens the result into the output typedef or returns the bytes.
    `Engine Path.vi` resolves `vi.lib\LUnitBDD\Engine\<version>\LUnitBDD.Engine.dll`
    from a version constant. `Engine Info.vi` compares interface versions and
    returns error 5407 on mismatch.

##### 26. `source/Engine/Fake/LUnitBDD Fake Engine.lvclass` (Create)

*   **Type / Scope**: test engine child, Tier B.
*   **Proposed Changes**: overrides all six methods to return canned plans and
    rendered bytes from a folder of JSON and text files set at creation. Used
    by the framework's own tests.

##### 27. `source/Feature/LUnitBDD Feature.lvclass` (Create)

*   **Type / Scope**: Test Case subclass, Tier C.
*   **Proposed Changes**: inherits LUnit's Test Case; declares `Create World.vi`
    (dynamic dispatch, must override, returns `LUnitBDD World.lvclass`). No test
    methods.

##### 28. `source/Feature/Run Feature Core.vi` and subVIs (Create)

*   **Type / Scope**: runtime core, Tier B; subVIs Tier A.
*   **Proposed Changes**: implements the lifecycle in Component 6 as a thin loop
    over small subVIs:
    *   `Feature Path From Class.vi`: class path with `.lvclass` replaced by
        `.feature`; error 5405 if missing.
    *   `Load Config.vi`: finds `lunitbdd.ini` upward from the feature file,
        applies `LUNITBDD_TAGS`; error 5409 on invalid values.
    *   `Log Line.vi`: appends and flushes one line to `lunitbdd-run.log`.
    *   `Run Pickle.vi`: World copy, scenario hooks, step loop, cleanup rule.
    *   `Run Step.vi`: Step Context creation, Call By Reference, outcome from the
        error code.
    *   `Report To LUnit.vi`: summary assertion, then one assertion per executed
        step, using LUnit's public pass/fail assertion.
    *   `Write Results.vi`: calls `Render Results.vi`, writes a temporary file,
        deletes the old file, and renames the temporary file. LabVIEW's file
        primitives cannot replace a file in one step, so for a moment no file
        exists; a run aborted in that moment leaves the temporary file, which
        the next run removes.
    Inputs: the feature class object, engine object, scenario selector (empty
    in v1). Outputs: framework error only.

##### 29. `source/World/LUnitBDD World.lvclass` (Create)

*   **Type / Scope**: World base class, Tier C.
*   **Proposed Changes**: dynamic-dispatch `Steps.vi`, `Before Feature.vi`,
    `After Feature.vi`, `Before Scenario.vi`, `After Scenario.vi` (with a
    read-only Scenario Result input), all with empty defaults. Not a Test Case.

##### 30. `source/Step Context/LUnitBDD Step Context.lvclass` (Create)

*   **Type / Scope**: by-value class, Tier C.
*   **Proposed Changes**: read accessors listed in Component 4. A community-scope
    `Create.vi` used only by the runner.

##### 31. `source/Registry/Add Given.vi`, `Add When.vi`, `Add Then.vi`, `Add Step.vi` (Create)

*   **Type / Scope**: public helpers, Tier C.
*   **Proposed Changes**: inputs: registry in, expression, description, example,
    strictly typed step VI reference; output: registry out. `Add Step.vi` takes
    the keyword as an enum. Each stores the step VI's path for messages.

##### 32. `source/Assertions/*.vi` (Create)

*   **Type / Scope**: public helpers, Tier C.
*   **Proposed Changes**: `Assert Equal.vi` (polymorphic: numeric, string,
    Boolean), `Assert True.vi`, `Assert In Range.vi`, `Assert Contains.vi`,
    `Fail.vi`, `Pending.vi`. Each passes an incoming error through unchanged
    and otherwise sets error 5400 (or 5401 for `Pending.vi`) with expected,
    actual and helper name in the message. None calls LUnit.

##### 33. `source/Arguments/*.vi` (Create)

*   **Type / Scope**: public helpers, Tier C.
*   **Proposed Changes**: `Arg to I32.vi`, `Arg to DBL.vi` (always period as
    decimal separator), `Arg to Bool.vi` (true/false/yes/no, case-insensitive),
    `Arg to Enum.vi` (by item name), `Table to Maps.vi` (header row to an array
    of maps). Each returns error 5400 with the step's argument text on a bad
    value.

##### 34. `source/Check/LUnitBDD Check.vi` and subVIs (Create)

*   **Type / Scope**: headless tool, Tier B; subVIs Tier A.
*   **Proposed Changes**: implements Component 10. Command-line arguments:
    project root, optional tag expression. Subtasks: find and pair feature
    files and classes; load each class by path and get the registry; plan every
    feature; collect findings; detect committed `@focus` and a narrowing
    committed `tags`; scan step VI hierarchies for LUnit assertion VIs
    (warning); call the render operations; write `steps.md`,
    `traceability.md` and `lunitbdd-check.md`; set the exit code 0, 1 or 2.

##### 35. `source/Templates/` (Create)

*   **Type / Scope**: templates, Tier C.
*   **Proposed Changes**: `Feature Template.lvclass` (inherits a placeholder
    project base class, contains `Run Feature.vi` with one call to the core and
    the VI tag `LUnitBDD.TemplateVersion`), `Project Features Template.lvclass`
    (overrides `Create World.vi`), `World Template.lvclass` (overrides
    `Steps.vi`), `Step Template.vi` (fixed connector pane, a comment stating
    that clearing the error wire hides failures). The developer guide says how
    to copy each.

##### 36. `source/Errors/LUnitBDD-errors.txt` (Create)

*   **Type / Scope**: LabVIEW error code file.
*   **Proposed Changes**: codes 5400 to 5409 with the texts from "Error codes".
    Installed into the LabVIEW `user.lib\errors` folder by the package.

#### Framework tests (`tests/`)

##### 37. `tests/LUnitBDD Tests.lvproj` and test classes (Create)

*   **Type / Scope**: LUnit test suite for the framework.
*   **Proposed Changes**:
    *   Runner tests with the Fake engine: passing feature; failing step stops
        its scenario only; undefined and ambiguous steps; pending; `Before
        Scenario` failure; `After Scenario` failure marks the rest not run;
        zero selected scenarios; parse error; LUnit row result equals the
        per-scenario results (G7).
    *   Golden tests at the G interface with the .NET engine, reading
        `engine/testdata/`.
    *   Check tests on fixture projects: unpaired files, committed `@focus`,
        stale `steps.md`, exit codes.
    *   Argument conversion with the Windows locale set to German.
    *   Timing test for planning and per-step overhead (Non-Functional
        Requirements).
    *   LUnit dependency tests from the spike results (discovery three levels
        deep, error versus failure), so an LUnit update that breaks them is
        caught.

#### Example project (`examples/`)

##### 38. `examples/PowerSupply/` (Create)

*   **Type / Scope**: example project, Tier C.
*   **Proposed Changes**: a simulated power supply class with an interface
    mocked by LMock; `PowerSupply World.lvclass` with about ten step VIs;
    `PowerSupply Features.lvclass`; three feature files with classes, one with
    a Scenario Outline and one with a data table; `lunitbdd.ini`;
    `requirements.txt`; committed `steps.md` and `traceability.md`. It doubles
    as the end-to-end test in CI and as the starting point for the pilot.

#### Packaging and CI

##### 39. `packaging/lvpm/` (Create)

*   **Type / Scope**: LVPM package definition.
*   **Proposed Changes**: package name `lunitbdd`, MIT license, dependency on
    LUnit (and LMock for the example only, if LVPM supports optional
    dependencies), install targets for `vi.lib\LUnitBDD\`, the versioned engine
    folder, the error file and the example. The exact file format depends on
    LVPM (Q8, spike S7) and is fixed after the spike.

##### 40. `.github/workflows/engine.yml` (Create)

*   **Type / Scope**: CI workflow without LabVIEW.
*   **Proposed Changes**: on every push, a `windows-latest` job runs
    `dotnet build` and `dotnet test` on `engine/` and uploads the merged DLL as
    an artifact. Fast feedback for engine changes without the container.

##### 41. `.github/workflows/labview.yml` (Create)

*   **Type / Scope**: CI workflow with LabVIEW.
*   **Proposed Changes**: the job from Component 12 inside NI's Windows
    LabVIEW container: install dependencies with LVPM, place the engine DLL
    from `engine.yml`, run the framework tests and the example project through
    the LUnit command line, run Check on the example, fail on a diff in
    `steps.md` or `traceability.md`, publish JUnit files with
    `mikepenz/action-junit-report`, upload `test-results/`. Also the template
    for adopters' own workflow, documented in the developer guide.

##### 42. `.github/workflows/release.yml` (Create)

*   **Type / Scope**: release workflow.
*   **Proposed Changes**: on a version tag, builds the engine, builds the LVPM
    package in the container, attaches it to a GitHub release. The 2020 SP1
    Gate 2 run is a manual step until a 2020 environment exists.

#### Documentation

##### 43. `README.md` (Create)

*   **Type / Scope**: project front page.
*   **Proposed Changes**: what LUnit-BDD is, install with LVPM, a five-minute
    walkthrough on the example, the tested LabVIEW versions ("verified on
    LabVIEW 2026 64-bit only" until Gate 2), and which JUnit file CI should
    read for per-scenario results.

##### 44. `docs/qa-guide.md` (Create)

*   **Type / Scope**: guide for QA authors.
*   **Proposed Changes**: written for people without LabVIEW: Gherkin basics,
    using `steps.md`, `@REQ-` tags, `@wip`, reading the CI summary, what to do
    with each Check message, and the rule that renaming a feature file needs a
    developer.

##### 45. `docs/developer-guide.md` (Create)

*   **Type / Scope**: guide for step developers.
*   **Proposed Changes**: project setup (project feature base class, World,
    `lunitbdd.ini`), adding a feature class, writing and registering a step VI,
    assertion and argument helpers, hooks and LMock usage, running Check and
    one scenario locally, adapting `labview.yml`.

##### 46. `docs/glossary.md` (Create)

*   **Type / Scope**: glossary.
*   **Proposed Changes**: feature, scenario, Examples row, step, pickle, World,
    engine, feature class, catalog, trace matrix, Check, VI scope, tag
    expression, Cucumber Expression. Checked by one QA reader before Gate 1.

##### 47. `docs/designs/lunit_bdd.md` (Create)

*   **Type / Scope**: this design document, final version.
*   **Proposed Changes**: written from `design_draft.md` when the draft is
    finalized.

##### 48. `LUnit-BDD Design Document.md` (Modify)

*   **Type / Scope**: earlier design.
*   **Proposed Changes**: add one line at the top stating that it is superseded
    by `docs/designs/lunit_bdd.md`, so nobody implements from it.

##### 49. `LICENSE`, `CHANGELOG.md` (Create)

*   **Type / Scope**: project files.
*   **Proposed Changes**: MIT license text; changelog started at 0.1.0.

### Delivery plan

Each milestone is one or more `egm-lite` cycles on its own branch, ending in a
pull request.

| # | Milestone | Content | Estimate (working days) |
| --- | --- | --- | --- |
| M0 | Spike | S0, S1, S2, S3, S5, S6, S7, and S4 only if S6 requires it; go or redesign after S1 | 5 to 7 |
| M1 | Engine | Files 1 to 21, `engine.yml` | 7 to 10 |
| M2 | G contract | Typedefs, engine classes, Fake engine (22 to 26) | 3 to 4 |
| M3 | Runtime | Feature, core, World, Step Context, registry, helpers, errors (27 to 33, 36) | 6 to 8 |
| M4 | Check | File 34, Check tests | 3 to 5 |
| M5 | Example, CI, docs | Files 35, 37 to 46, `labview.yml` | 5 to 7 |
| M6 | Package and pilot | LVPM package, `release.yml`, cleanup and icon pass, install in the pilot (Gate 1) | 3 to 5 |
| M7 | Gate 2 | 2020 SP1 check, release | 3 to 8 |

Total to Gate 1: about 32 to 46 working days. These estimates are unverified
until M0 is done and are re-estimated after S0 and S1.

### Verification Plan

*   **Compilation/Build**: `dotnet build engine/LUnitBDD.Engine.sln -c Release`;
    all LabVIEW sources free of broken VIs in LabVIEW 2026 (checked by g-cli
    mass compile in `labview.yml`).
*   **Unit Tests**: `dotnet test engine/LUnitBDD.Engine.sln`; the LUnit suite in
    `tests/` through the LUnit command line.
*   **Golden tests**: official Gherkin, Cucumber Expressions and tag
    expressions data pass in C# and at the G interface; rendered files match
    the golden files byte for byte.
*   **Static Analysis & Linting**: .NET analyzers with warnings as errors; Check
    on the example project exits 0; `git diff --exit-code` on `steps.md` and
    `traceability.md`.
*   **Test Coverage Requirement**: every Plan Step status and every lifecycle
    failure branch in Component 6 has at least one runner test; every Check
    finding has a fixture.
*   **E2E/Integration**: `labview.yml` on the example project in NI's Windows
    container, with results visible in the PR check summary.
*   **Acceptance**: Gate 1 and Gate 2 criteria from G9.

--------------------------------------------------------------------------------

*Drafted with EGM*
