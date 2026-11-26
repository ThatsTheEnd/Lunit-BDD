# Stage 5: Initial Zoom Out Review

**Target:** `docs/designs/lunit_bdd.md` (lines 1–1596)
**GoldfishContext:** none

| Reviewer | Status |
| --- | --- |
| `egm-zoom-out` (standard `zoom-out-standard`) | completed |
| `egm-inventive-catalyst` (Mode: REVIEW) | completed |

## Part A: Zoom Out (`egm-zoom-out`)

Verdict: revise before approval. 1 Blocker, 5 Major, 6 Nit. Context sufficiency passes. The project-alignment and code-reuse checks could not be run against code: the repository holds only design documents, so reuse was checked against external packages only.

### Z1. QA cannot complete CUJ 1 without LabVIEW because generated files are committed and gated — Blocker
- **Scope:** CUJ 1; G5; Component 9; Component 12 step 4; CUJ 3.
- **Discrepancy:** CUJ 1 has "QA commits" the new `traceability.md` line. Only `LUnitBDD Check.vi` produces that file, which needs LabVIEW, and CI fails on any diff of it. The matrix lists scenario names and lines, so most QA edits change it and fail the gate.
- **Rationale and recommendation:** this breaks G5 and D3. The gate fits `steps.md`, which only developers change, but not `traceability.md`, which every feature edit changes. Options:
  - CI generates and publishes the matrix (job summary and artifact), and it is not committed.
  - A CI step commits the regenerated file back to the branch.
  - Line numbers are dropped and only the mapping is gated (a bot commit is still needed for new tags).

  Update CUJ 1 to match.

### Z2. Render operations tie file formatting to the engine swap — Major
- **Scope:** Component 1; D17; Alternative C7; Component 13; Future Improvements (NDJSON as "a fifth render operation").
- **Discrepancy:** a future G engine must reproduce four file formats byte for byte. Every new output format widens the engine contract.
- **Recommendation:** keep `Engine Info` and `Plan Feature` on the engine interface. Put rendering behind its own small interface, which can be implemented in the same DLL. C7's reason for rejecting this only holds if the renderer interface can have just a .NET child.

### Z3. One class per feature file adds pairing machinery, and the simpler alternative was not considered — Major
- **Scope:** Component 3; CUJ 4; D16; Alternatives B6 and B7; the Risks row on renames; three-level discovery (S2).
- **Discrepancy:** per-feature classes need:
  - pairing rules enforced by Check;
  - a developer for every new or renamed feature;
  - LUnit discovery three inheritance levels deep.

  All of that buys one LUnit row per feature, while CI already has per-scenario JUnit results.
- **Recommendation:** add the alternative of one project-level test class that plans every feature under `features_dir`. Adopt it, or record which user need per-feature rows serve.

### Z4. Speculative hooks for option C in v1 — Major (together)
- **Scope:** the scenario selector input on the core; the AST node id per pickle; B3's rationale.
- **Recommendation:** remove both from v1, because a later input with a default breaks no user copies. Keep the option-C-compatible JUnit names.

### Z5. Too many overlapping version mechanisms — Major
- **Scope:** Versioning; `Engine Info.vi`; `Interface Version.vi`; `schemaVersion`; the versioned DLL folder; `LUnitBDD.TemplateVersion`.
- **Rationale:** the G code loads the DLL from a path built from its own version constant, so within one package the interface and schema cannot mismatch.
- **Recommendation:** keep the semantic version and the versioned folder. Drop `schemaVersion` and the separate interface check, or keep one. Keep the template tag only if a tool reads it.

### Z6. Check's hierarchy scan for LUnit assertions is not worth its cost — Major
- **Scope:** Component 7; Component 10 table; file 34.
- **Rationale:** the scan needs VI Server or scripting work, which labview-mcp handles worst. It guards a case the design already made unlikely, because the World is not a Test Case.
- **Recommendation:** cut it from v1.

### Z7. Premature parse cache — Nit
Component 2 mentions a content-keyed cache with no measured need. Delete it, and add one only if the timing targets are missed.

### Z8. Per-scenario JUnit rewrite with a temp-file swap — Nit
Consider writing the file once when the feature ends, plus once on the error path, and rely on the run log for hangs. If incremental writes are kept, the rename-window explanation belongs in the implementation plan.

### Z9. Low-level details in the architecture sections — Nit
- Component 8 forward-references "file 28".
- Component 1 names `Arg to DBL.vi`.
- Component 13 lists specific characters and locales.

Describe behavior instead.

### Z10. G-side golden suite duplicates the C# tests while only one engine exists — Nit
Run a representative subset that exercises every typedef field. The full G harness belongs to the pure-G engine work.

### Z11. Unverified "no reusable matcher" claim — Nit
During S1, check Reqnroll's (BSD-3) binding-matching and snippet code as a library or as a reference, and record the result.

### Z12. Stale self-referencing file entry — Nit
File 47 lists the document under review as "Create". Remove it, or replace it with "delete or archive `design_draft.md`".

## Part B: Inventive Catalyst (`egm-inventive-catalyst`)

Six false compromises: 4 Major and 2 Nit, all advisory.

### I1. The fast QA lint job is rejected for problems the design already solves — Major
- **Scope:** NG9; D14; C3; the Risks row on the QA loop; Future Improvements.
- **Contradiction:** C3 rejects the lint job because it needs a second committed generated file with a staleness rule. `steps.md` is already committed, regenerated, gated, and holds every expression, keyword and parameter type, which is all `PlanFeature` needs.
- **Resolution:** make `steps.md` the registry export, with an embedded JSON block or a strictly parseable table. Add a console host over `EngineApi` and run it in a plain `windows-latest` job next to `engine.yml`. Its output is advisory, and the LabVIEW job stays the authority.
- **Cost:**
  - the format of `steps.md` becomes a contract;
  - a second job;
  - Ubuntu would need netstandard2.0, which reopens S1;
  - a short window of wrong results while `steps.md` is stale.

### I2. S1 failing means "no runtime at all", though an out-of-process fallback is nearly free — Major
- **Scope:** Q4; S1; A7; the Risks row on DLL loading.
- **Contradiction:** `EngineApi` is already six byte-in/byte-out static methods, which is the shape of a command-line program. Wrapping the whole engine is not A7's partial fallback.
- **Resolution:** build the console host in M1, plus a `LUnitBDD Process Engine.lvclass` child that uses System Exec. Swap the child instead of redesigning if S1 fails. It also covers a later Linux route.
- **Cost:**
  - 100–300 ms per process start, up to six starts per feature;
  - quoting and temp-file handling;
  - a second shipped artifact;
  - antivirus blocking;
  - the golden suite has to run against both children.

### I3. A feature file without its own class cannot run — Major
- **Scope:** Component 3; D16; CUJ 4; B7; the Risks row on renames; the QA guide.
- **Contradiction:** G1 promises no LabVIEW work for scenario changes, but a new feature file still needs a class. The design already uses a catch-all one level down (option C).
- **Resolution:** add one `MyProject Unbound Features.lvclass` per project that runs every unpaired `.feature` file. Check reports an unpaired feature as a warning. A dedicated class becomes an optional upgrade that gives the feature its own LUnit row.
- **Cost:**
  - one coarse LUnit row for unbound features;
  - the summary must name the feature;
  - a failing `After Feature` must not stop the other features;
  - a fresh World per feature.

### I4. A cleared error wire hides failures, and B8's reasoning does not hold — Major
- **Scope:** Component 7 known gap; B8; files 32 and 35.
- **Contradiction:** "Step Context is an input only" rules out a by-value flag, not a reference. Sequential execution also allows a runner-owned store.
- **Resolution:** helpers also append the failure to a runner-owned per-step record, either a DVR in Step Context or a functional global reset before each step. If the wire is clear but the record holds a failure, the step fails with "failure was cleared from the error wire".
- **Cost:**
  - hidden state, which must be keyed per scenario if parallel execution ever comes;
  - helpers called outside the runner write to an unread store;
  - this must be decided before Tier C freezes.

### I5. A hanging step can hold a CI job for hours — Nit
- **Scope:** NG8; Component 6 step 3; Component 12.
- **Resolution:**
  - an asynchronous watchdog that reads the run log's last line time;
  - after `step_timeout` (off in the IDE, on in CI), write a "timed out at step X" JUnit entry and exit LabVIEW with a nonzero code;
  - set `timeout-minutes` in `labview.yml`.
- **Cost:** cleanup hooks are skipped; a healthy but slow step can be killed; one more config key.

### I6. The results file can briefly vanish, though Windows can replace a file in one step — Nit
- **Scope:** file 28; Component 8.
- **Resolution:** call `kernel32 MoveFileExW` with `MOVEFILE_REPLACE_EXISTING | MOVEFILE_WRITE_THROUGH` through a Call Library Function Node.
- **Cost:**
  - a Windows API call a future G engine elsewhere would need to replace;
  - UTF-16 path handling;
  - a retry if antivirus holds the file.

**Considered and not raised:** option A with per-scenario JUnit; D17 rendering in the engine (the inventive catalyst judged its cost accepted, which disagrees with Z2); the container pull; mojibake in the LUnit UI.

## Overlaps and conflicts between the two lenses

- **Z3 and I3** reach the same problem, a feature file that needs a developer-made class, with different fixes:
  - Z3: one project-level class runs every feature, and per-feature classes go away.
  - I3: a catch-all class runs only unpaired features, and per-feature classes become optional.
- **Z2 conflicts with the inventive catalyst's "not raised" note on D17.** Zoom-out wants rendering split from the engine interface; the catalyst sees D17's cost as accepted.
- **Z8 and I6** both address the result-file rename window:
  - Z8: write the file less often.
  - I6: replace it in one step with `MoveFileExW`.
