# LabVIEW BDD on LUnit: Design Document

Nov 24, 2026 · @Nikolaus Naredi-Rainer

## Summary

LUnit-BDD adds Gherkin feature files to LabVIEW, executed on top of Astemes LUnit 2.x. Each `.feature` file is bound to a generated LUnit Test Case class, and each scenario to one generated test method. The generated method contains a single call to `Run Scenario.vi`; step text is parsed, matched and executed at runtime. LUnit keeps doing discovery, execution, UI, CLI and JUnit XML. LVBDD adds the parser, the step registry, the scenario runner, binding generation and step-level reporting.

The model is pytest-bdd: no separate runner, scenarios become ordinary tests of the host framework, step definitions are registered code.

### Goals

- Write executable specifications in standard Gherkin and run them as LUnit tests, in the IDE and from CI.
- One LUnit test per scenario, so results, overlays, filtering and JUnit XML work unchanged.
- Editing step text in a feature file needs no regeneration. Only adding, removing or renaming scenarios does.
- Step definitions are plain LabVIEW VIs, shareable through class inheritance.
- Pure G at runtime: works in built applications and on LabVIEW Real-Time, like LUnit itself.
- Spec-compliant parsing, verified against the official Cucumber Gherkin test data.
- Step-level results in a Cucumber-compatible report for living documentation and traceability.

### Non-goals

- Replacing LUnit or plain unit tests. LVBDD targets acceptance and integration level behavior.
- Modifying LUnit internals. LVBDD uses only LUnit's public extension surface (inheritance, Setup/Teardown, assertions, report plugins).
- A Gherkin editor inside LabVIEW. Feature files are edited in any text editor.
- pytest-style dependency injection. State passes through a World object instead.

Target: LabVIEW 2020 SP1 or later (32 and 64 bit), LUnit 2.0 or later, Windows and NI Linux Real-Time.

## Concept mapping

Every Gherkin and pytest-bdd concept maps to an existing LUnit or LabVIEW construct; only the parser, matcher and runner are new.

| Gherkin / pytest-bdd | LVBDD on LUnit |
| --- | --- |
| `.feature` file | Text file next to the test code, added to the project as a support item |
| Feature | Generated Test Case class, one per feature file |
| Scenario | Generated public method on that class (= one LUnit test) |
| Scenario Outline + Examples | One generated method; each Examples row runs as an isolated sub-scenario |
| Pickle (compiled scenario) | `Pickle` cluster produced by the G compiler |
| Background | Steps prepended to each pickle by the compiler |
| `@given` / `@when` / `@then` | Entry in the step registry returned by `Steps.vi` |
| Step function | Protected step VI with the fixed step connector pane |
| `conftest.py` shared steps | Steps registered by a parent class; children call `Call Parent Method` |
| Fixtures / `target_fixture` | Private data of the feature class (the World), passed by value step to step |
| `parsers.parse` / `cfparse` | Cucumber Expressions compiled to PCRE |
| `parsers.re` | Raw PCRE expression |
| `datatable` / `docstring` args | Fields of the `Step Context` cluster |
| Tags and `-m` selection | Tag expression from config or environment, evaluated by `Run Scenario.vi` |
| Hooks (`before_scenario`, ...) | Protected dynamic dispatch hook VIs on `BDD Test Case` |
| `pytest-bdd generate` / `--generate-missing` | Tools menu generator and headless check VI |
| `--cucumberjson` | Cucumber JSON sidecar written by the runner |
| pytest assertions | LUnit assertions, via thin LVBDD wrappers (see Runtime) |

## Architecture

Design-time tools only create the binding. Everything that interprets Gherkin runs inside `Run Scenario.vi`, so edits to step text, tables and tags take effect on the next run without regeneration.

&#91;embedded content: LVBDD architecture · design time and run time\]

LUnit discovers the generated class like any Test Case. Each generated method hands control to `Run Scenario.vi`, which pulls pickles from the parser, resolves steps through the registry, calls step VIs and reports every step to both LUnit and the sidecar.

## Gherkin parser and pickle compiler

The parser and compiler are written in pure G and mirror the official `cucumber/gherkin` design: text is parsed to an AST, and the AST is compiled to flat pickles that the runner executes. No .NET, no external CLI, so the same code runs on Real-Time targets.

### Pipeline

1. **Scanner.** Line-based token matcher. Keywords come from `gherkin-languages.json`, loaded once; a `# language: de` header switches the keyword set (Angenommen / Wenn / Dann / Und / Aber).
2. **Parser.** State machine over the token stream, following the official grammar. Produces a `GherkinDocument` with line and column on every node.
3. **Compiler.** Turns each Scenario into one pickle and each Examples row into one pickle. Prepends Background steps, substitutes `<placeholders>` in step text, data tables and doc strings, and merges feature, rule, scenario and examples tags.

### v1 language scope

- Feature, Background, Scenario / Example, Scenario Outline / Scenario Template
- Multiple Examples tables per outline, each with its own tags
- Given, When, Then, And, But, `*`
- Tags, comments, descriptions
- Data tables with escaping (`\|`, `\n`, `\\`), doc strings with `"""` and ```` ``` ```` delimiters and media type
- All languages in `gherkin-languages.json`
- Rule: parsed in v1, so files with Rule do not fail; Rule-level Background is v2.

### Data model

| Type | Key fields |
| --- | --- |
| `Pickle` | id, name, uri, scenario name, examples row index (-1 if none), tags, steps, source line |
| `Pickle Step` | keyword type (Context / Action / Outcome / Unknown), keyword text, step text, argument, source line |
| `Step Argument` | kind (none / data table / doc string), data table (2D string), doc string, media type |
| `Parse Error` | uri, line, column, message |

Keyword type follows the official compiler: And, But and `*` inherit the type of the previous step.

### Caching

`Load Feature.vi` keeps parsed pickles in a functional global keyed by file path. An entry is reused while the file's size and modification time are unchanged. One feature file is therefore parsed once per run, not once per scenario.

### Conformance

The `cucumber/gherkin` repository ships good and bad feature files with expected ASTs, pickles and errors as NDJSON. LVBDD's own LUnit suite runs every file in that set against the G implementation and compares pickles field by field. The supported subset is defined by which test data files pass; failures outside the v1 scope are listed explicitly. Parse errors carry line and column and fail the scenario with a readable message.

## Scenario binding

Binding is generated once per feature file and stays thin: one class per feature, one public method per scenario, each method a single call to `Run Scenario.vi`. LUnit sees ordinary tests; LVBDD does the rest at runtime.

### Class layout

```text
LVBDD.lvlib
  BDD Test Case.lvclass            inherits LUnit Test Case
    Steps.vi                       protected, dynamic dispatch: returns the step registry
    Run Scenario.vi                protected: load, filter, match, execute, report
    Before Scenario.vi / After Scenario.vi / Before Step.vi / After Step.vi
                                   protected, dynamic dispatch hooks, default no-op

PowerSupply Steps.lvclass          optional, user-written, inherits BDD Test Case
  Steps.vi                         override: Call Parent + register shared supply steps
  Given a supply with limit.vi     protected step VI

features/power_supply.feature
PowerSupply Feature.lvclass        generated, inherits PowerSupply Steps (or BDD Test Case)
  Steps.vi                         optional override for feature-only steps
  Scenarios/
    Output enables at setpoint.vi  generated, public = LUnit test
    Overcurrent trips output.vi    generated, public = LUnit test
```

The generator asks for the parent class. Choosing a user step class gives every feature that inherits from it the same shared steps, like a parent `conftest.py`.

### Generated test method

- Created from a template VI with LUnit's 4-2-2-4 test connector pane, static dispatch, public scope.
- Block diagram: two string constants (feature path relative to the class file, scenario name) wired to `Run Scenario.vi`.
- VI name: scenario name with characters illegal in file names (`\ / : * ? " < > |`) replaced, truncated to 80 characters. Duplicate names after sanitizing get a numeric suffix.
- Binding key: the scenario name, stored unmodified in the constant and in VI tags (`LVBDD.Generated`, `LVBDD.Scenario`, `LVBDD.Feature`). Line numbers are not used, because they shift on every edit.
- Scenario names must be unique within a feature. The parser stage reports duplicates as an error.

### Scenario Outlines

One generated method per Scenario Outline, not per Examples row. Rows are added and edited far more often than scenarios, and per-row methods would force regeneration on every table change. `Run Scenario.vi` runs each row as its own pickle with a fresh World and reports each row as a separate result inside the test. A failing row does not stop later rows; the LUnit test fails if any row fails.

### What triggers regeneration

| Change in the feature file | Regeneration needed |
| --- | --- |
| Step text, data table, doc string, tags | No |
| Examples rows added, removed or edited | No |
| Background edited | No |
| Scenario added | Yes, missing method |
| Scenario removed or renamed | Yes, orphaned method |

The headless check (see Tooling) fails CI on any missing or orphaned binding.

## Step definitions

A step definition is a protected VI with one fixed connector pane, registered explicitly in `Steps.vi` with a keyword and an expression. No naming conventions, no scanning of VI descriptions: registration is visible code, and static VI references keep step VIs in the dependency tree for builds and RT deployment.

### Step VI contract

| Terminal | Type | Purpose |
| --- | --- | --- |
| World in / World out | `BDD Test Case.lvclass` | Scenario state; the step casts to its concrete class with To More Specific Class |
| Step Context in | cluster | Captured arguments (1D string), data table (2D string), doc string, media type, step text, keyword |
| error in / error out | error cluster | Failure and pending signalling |

Step VIs must have protected or community scope. LUnit 2.x treats every public method of a Test Case class as a test, so a public step VI would run as a test on its own. The generator and the check tool flag public VIs that are registered as steps.

Step VIs are static dispatch. The runner calls them through a strictly typed Call By Reference, prepared once per run with the `0x8` (prepare for reentrant run) option so parallel LUnit runners do not serialize on shared clones.

### Registry

`Steps.vi` returns an array of `Step Definition` clusters:

| Field | Type |
| --- | --- |
| Keyword | enum: Given, When, Then, Any |
| Expression | string |
| Expression kind | enum: Cucumber Expression, Regex |
| Step VI | strict static VI reference |
| Source | string, VI path for error messages |

Helpers `Add Given.vi`, `Add When.vi`, `Add Then.vi` and `Add Step.vi` append to the array. An override calls the parent first, then appends, so steps accumulate down the inheritance chain. The registry is built once per class per run and cached with its compiled expressions.

### Matching

1. Resolve the step's keyword type: Given = Context, When = Action, Then = Outcome; And, But and `*` take the previous type.
2. Candidates are definitions with the same keyword or keyword Any. This follows pytest-bdd, where a `@given` step does not match a When line.
3. Every candidate expression is compiled to PCRE, anchored at both ends, and matched against the step text with Match Regular Expression.
4. Zero matches: **undefined**. More than one: **ambiguous**, with all matching definitions listed. Exactly one: capture groups become the arguments.

### Cucumber Expressions (v1 subset)

| Syntax | Matches | Regex |
| --- | --- | --- |
| `{int}` | -12, 400 | `(-?\d+)` |
| `{float}` | 3.3, -0.25, 1e-3 | `(-?\d*\.?\d+(?:[eE][-+]?\d+)?)` |
| `{word}` | any token without whitespace | `([^\s]+)` |
| `{string}` | "text" or 'text', quotes stripped | `"([^"]*)"\|'([^']*)'` |
| `{}` | anything | `(.*)` |
| `text(s)` | optional text | `text(?:s)?` |
| `\{`, `\(` | literal brace or parenthesis | escaped |

Alternation (`a/b`) and custom parameter types are v2. The first planned custom type is `{quantity}`: a number with an SI unit and prefix, so "250 mA" arrives as 0.25 with unit A.

### Argument conversion

Arguments arrive as strings in expression order. Helper VIs convert them: `Arg to I32.vi`, `Arg to DBL.vi`, `Arg to Bool.vi`, `Arg to Enum.vi`. Number conversion always uses a period as decimal separator, independent of the OS locale. Otherwise a German or Swiss Windows locale would parse "3.3" as 33 or fail. Data table helpers convert a table with a header row into an array of maps (column name to cell).

## Runtime execution

`Run Scenario.vi` executes every pickle of one scenario against a fresh copy of the World and stops each pickle at its first failing step, as Cucumber does. LabVIEW's by-value classes make the fresh World nearly free.

### The World

The World is the feature class object itself. Its private data holds scenario state; Setup and Teardown hold per-test resources; LUnit assertions are usable inside steps. Because LabVIEW classes are by-value, `Run Scenario.vi` keeps the object as it left Setup and hands each pickle its own copy. Example rows therefore cannot leak state into each other. References held in the World (instrument sessions, queues, DVRs) are shared across rows by design; `Before Scenario.vi` and `After Scenario.vi` are where per-row resources are opened and closed.

### Lifecycle per LUnit test

1. LUnit calls `Setup.vi`.
2. LUnit calls the generated method, which calls `Run Scenario.vi` with feature path and scenario name.
3. Load pickles (cached), select those of the named scenario, apply the tag filter.
4. For each pickle: copy the World, call `Before Scenario.vi`.
5. For each step: match, call `Before Step.vi`, call the step VI, call `After Step.vi`, record status and duration.
6. After the first failed, undefined, ambiguous or pending step, mark the remaining steps skipped. `After Scenario.vi` always runs.
7. Report each step to LUnit and to the sidecar reporter.
8. LUnit calls `Teardown.vi`.

### Step outcomes

| Outcome | How a step produces it | Scenario result |
| --- | --- | --- |
| Passed | Returns without error and no LVBDD assertion failed | Continues |
| Failed | error out set, or an LVBDD assertion failed | Fails, rest skipped |
| Pending | error out with the LVBDD Pending code | Fails in strict mode (default), skipped otherwise |
| Undefined | No matching definition | Fails, snippet in the report |
| Ambiguous | Several matching definitions | Fails, all matches listed |
| Skipped | Follows a non-passing step | Not executed |

### Failure detection

LUnit assertions record a failure and let the test continue; Cucumber stops at the first failing step. LVBDD therefore ships thin assertion wrappers (`Then Assert Equal.vi`, `Then Assert True.vi`, `Then Assert In Range.vi`, ...). Each wrapper calls the matching LUnit assertion and also sets a failed flag in the Step Context, which `Run Scenario.vi` reads after the step returns. Plain LUnit assertions in a step still appear in the LUnit report but do not stop the scenario. The spike checks whether LUnit exposes a public "failed so far" query; if it does, the flag becomes redundant and plain assertions work too.

### Reporting to LUnit

Each step becomes one LUnit Pass/Fail assertion with the message `Given a supply with limit 1.0 A [passed, 12 ms]`. The LUnit UI then shows the scenario as a readable step list. For outlines, the message is prefixed with the Examples row, for example `[row 2: load=1.2]`.

### Tags

Cucumber tag expressions (`@smoke and not @slow`) are read from the environment variable `LVBDD_TAGS`, falling back to `lvbdd.ini` next to the project. A scenario with no matching pickle reports skipped. Built-in tags: `@skip` never runs; `@wip` runs only when `LVBDD_TAGS` names it; `@exclusive` serializes execution (below).

### Concurrency and hardware

LUnit's parallel runner runs each Test Case class in its own thread, so different features execute concurrently. Pure-logic features benefit. Features that touch shared hardware are tagged `@exclusive`: before the first step, `Run Scenario.vi` obtains the named semaphore `LVBDD.exclusive` (one per application instance) and releases it after `After Scenario.vi`. Finer resource locks use tags of the form `@resource:dmm1`, each mapping to its own named semaphore, acquired in sorted order to avoid deadlock.

### Real-Time

Nothing at runtime uses VI scripting, .NET or the project. Feature files are deployed to the target as support files, and paths resolve relative to the feature class, as LUnit itself does on RT.

## Reporting

LVBDD produces two outputs: LUnit's own reports at scenario level, unchanged, and a Cucumber JSON sidecar at step level for living documentation and traceability tools.

| Output | Level | Written by | Consumers |
| --- | --- | --- | --- |
| LUnit UI and project overlays | Scenario, steps as assertion messages | LUnit | Developer in the IDE |
| JUnit XML | Scenario = test case | LUnit report plugin | CI test result views (GitLab, Jenkins, Azure DevOps, GitHub) |
| Cucumber JSON | Feature, scenario, step, with durations and errors | LVBDD runner | Jenkins Cucumber Reports, Allure, test management tools |

### Cucumber JSON sidecar

- Format: the legacy Cucumber JSON schema that pytest-bdd's `--cucumberjson` also emits, outlines expanded to one element per Examples row.
- Location: directory from `LVBDD_REPORT_DIR`, else `lvbdd.ini`, else reporting off.
- One file per feature class (`<feature>.json`). Parallel runners never write the same file, so no locking is needed.
- Each scenario rewrites its feature's file atomically (write temp file, rename). The file is valid JSON after every scenario, also when a run is aborted.
- Step entries carry keyword, text, source line, status, duration in nanoseconds, error message, data table and doc string. Undefined steps carry the generated snippet.
- Tags are copied verbatim. Requirement IDs as tags (for example `@REQ-123`) give a scenario-to-requirement trace with no extra tooling.

Cucumber Messages NDJSON, the current official format, is v2. The step data model already matches it, so the work is a second serializer.

## Tooling

All VI scripting lives in the IDE tools (Tools > LVBDD menu and project right-click); the runtime never depends on it. A headless check VI enforces binding and step completeness in CI.

### Generate and sync bindings

Right-click a `.feature` file in the project: **Generate / Sync Bindings**.

- First run: asks for the parent class, creates the feature class next to the feature file, adds one method per scenario from the template, sets the VI tags, adds everything to the project.
- Later runs compare scenarios in the file with methods tagged `LVBDD.Scenario`. Missing methods are created. Orphaned methods are listed in a dialog and deleted only after confirmation. A renamed scenario shows as one orphan plus one missing; the dialog offers to rename the existing method instead, preserving its history in source control.
- Generation never touches user-written VIs, only VIs with `LVBDD.Generated` set.

### Step snippets

For each undefined step, **Create Step Definition** generates a protected step VI from the step template. The VI name is derived from the step text; numbers and quoted strings are replaced by `{int}`, `{float}` and `{string}` in the proposed expression. The expression is shown for copying into `Steps.vi`. Scripting the registration into `Steps.vi` itself is v2, because editing an existing user block diagram safely is the fragile part.

### Headless check

`LVBDD Check.vi` runs without UI via LabVIEWCLI `RunVI` or g-cli. Inputs: project or directory path, tag expression. It parses every feature file, then dry-runs matching for every step without executing anything. It reports and returns a non-zero exit code for:

- parse errors
- scenarios without a bound method, and orphaned methods
- undefined and ambiguous steps
- public step VIs (which LUnit would run as tests)
- duplicate scenario names within a feature

Typical CI order: `LVBDD Check`, then LUnit through its CLI on the same directory.

### Editing feature files

Feature files are plain UTF-8 text edited outside LabVIEW, for example VS Code with the official Cucumber extension. Double-clicking a `.feature` item in the project opens the system default editor.

### Distribution

One VIPM package depending on the LUnit package, MIT licensed like LUnit. It installs `LVBDD.lvlib` into vi.lib, the Tools menu items, the templates and an example project with a simulated power supply.

## Risks, spike and roadmap

The design rests on three LUnit behaviors that a 2 to 3 day spike must confirm before any parser work; the full v1 is about 5 to 6 person-weeks.

### Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| LUnit offers no public way to see an assertion failure inside a running test | Plain LUnit assertions cannot stop a scenario | LVBDD assertion wrappers set their own flag (design default) |
| LUnit changes how it discovers or reports tests | Generated methods or step messages break | Depend only on inheritance, public scope and public assertions; pin the tested LUnit range in the package |
| Call By Reference to protected step VIs fails under LUnit's parallel runner or on RT | Steps cannot be invoked | Spike item 2; fallback is community scope with the BDD library as friend |
| Expression matching is slow with large registries | Long runs | Compile once per run; at 500 definitions a linear PCRE scan is still well under 1 ms per step |
| Users put logic in Gherkin and keystrokes in steps | Unreadable specs, brittle tests | Example project and docs show declarative steps; check warns on scenarios above 10 steps |
| Long VI paths on Windows | Generation fails on deep folders | Name truncation at 80 characters, check reports paths above 240 characters |

### Spike (2 to 3 days)

Hand-write one feature class with two methods that call a stub `Run Scenario.vi` with a hard-coded pickle and two step VIs. Answer:

- [ ] Can user code detect that an LUnit assertion has already failed in the current test?
- [ ] Do strictly typed Call By Reference calls to protected step VIs work under the parallel runner, on Windows and on an NI Linux RT target?
- [ ] Does LUnit's run-arrow single-test execution work for a generated method?
- [ ] Do assertion messages of 200 characters render in the LUnit UI and in JUnit XML?

### Roadmap

1. **Spike**: the four questions above, go or redesign.
2. **Parser and compiler**: scanner, parser, compiler, i18n, conformance suite against `cucumber/gherkin` test data.
3. **Runtime**: registry, Cucumber Expressions, matcher, `Run Scenario.vi`, hooks, assertion wrappers, tags, exclusive locks.
4. **Tooling**: generate and sync, snippets, headless check.
5. **Reporting and release**: Cucumber JSON sidecar, example project, documentation, VIPM package.

v2 candidates: `{quantity}` and other custom parameter types, expression alternation, Rule-level Background, Cucumber Messages NDJSON, scripted registration into `Steps.vi`.

### Open questions

- [X] Project name. LVBDD is a placeholder. -> Lunit-BDD
- [ ] Upstream the assertion-state query to LUnit, or keep the wrappers permanently? -> Not decided yet, needs more information
- [ ] Built applications: read feature files at runtime (current design) or optionally embed them as string constants at build time? -> Not decided yet, needs more information
- [ ] Keyword-strict matching (pytest-bdd) as default, or keyword-agnostic matching (Cucumber)? -> Not decided yet, needs more information
