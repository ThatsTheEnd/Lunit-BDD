# Stage 7: Critic Review

**Target:** `docs/designs/lunit_bdd.md`, FeatureRange (lines 1–1095)
**GoldfishContext:** none. **Mode:** uninterrupted, single pass.

| Reviewer | Standard | Status |
| --- | --- | --- |
| `egm-design` | `feature-spec-standard` | completed |
| `egm-structural` | `feature-spec-standard` | completed |
| `egm-style` | none | completed |

## Blockers

### K1. QA cannot keep `traceability.md` current, so ordinary QA edits fail CI (design)
- **Scope:** CUJ 1; G4; Component 9; Component 12 step 4; NG9; D14.
- **Discrepancy:** the matrix lists scenarios with name and line, and CI fails on any diff. Only Check regenerates the file, and Check needs LabVIEW. Inserting, reordering, renaming or re-tagging a scenario therefore makes the file stale, and QA can only fix it with a developer's help.
- **Recommendation:** pick one of three ways:
  - CI regenerates the file and commits it back, or publishes it as an artifact or PR comment;
  - drop line numbers and make the output order-insensitive;
  - bring forward the LabVIEW-free generator for this file only.

  Rewrite CUJ 1 to match, and state that `steps.md` is safe because it depends only on the registry.
- **Same finding in other stages:** Z1 (Stage 5), C1 (Stage 6).

### K2. Strictly typed step VI references probably cannot hold project-specific World terminals (design)
- **Scope:** G2; Component 4; Component 5; S3.
- **Discrepancy:** a strict VI refnum's type includes the exact class types on its connector pane, and refnum types have no covariance. A step VI with `MyProject World` terminals does not fit a vi.lib Registry Entry typed for `LUnitBDD World`, and the runner cannot call it through a base-typed Call By Reference.
- **Recommendation:** make this a go/no-go criterion of S3 or S0, and record the fallback before Tier C freezes. Options:
  - step VIs take `LUnitBDD World` terminals and cast to the child inside the template;
  - a generic refnum plus a base-typed strict reference for the call;
  - a generated registry type per project.

## Major

### K3. G7's "if and only if" contradicts feature-level failure paths (design)
- **Scope:** G7; Component 6 steps 2, 3, 4, 6 and 10; Component 7 invariants.
- **Discrepancy:** on config, parse, registry and Before Feature failures the LUnit row turns red, but the scenarios are "not run", which JUnit shows as `skipped`.
- **Recommendation:** fail the affected scenarios, or add a synthetic "feature setup" test case. Restate G7, and say which file is written on each failure path.
- **Same finding in other stages:** C4 (Stage 6).

### K4. Hook failure rules are incomplete (design)
- **Scope:** G6; Component 6.
- **Discrepancy:** there is no rule for errors from `Create World.vi`, `Steps.vi` or `After Feature.vi`. Error 5408 is never raised anywhere. "Fresh World" in G6 does not match the copy semantics in Component 6. Nothing says which World instance After Feature receives.
- **Same finding in other stages:** C13 and C15 (Stage 6).

### K5. The non-ASCII handling targets the wrong character set (design)
- **Scope:** Text encoding; Check table; Component 13.
- **Discrepancy:** IDE string constants are in the system code page, so a UTF-8 "µ" (0xC2 0xB5) never equals a constant "µ" (0xB5). Any non-ASCII text in step arguments fails comparisons, not only characters outside the code page. It is also unverified how Unflatten From JSON decodes `\uXXXX` escapes.
- **Recommendation:** decide one contract: convert to the code page at the G boundary, or keep UTF-8 and ship UTF-8-aware helpers. Make the C# side emit unescaped UTF-8, and test that in S1.

### K6. Feature classes can collide by name, and a class missing from the project silently never runs (design)
- **Scope:** Component 3; CUJ 4; CUJ 6.
- **Discrepancy:**
  - `ui/login.feature` and `api/login.feature` produce two `login.lvclass` files that cannot load in one application instance. A feature can also collide with a product class name.
  - A class not added to the `.lvproj` passes Check, never runs in LUnit, and CI stays green.
- **Recommendation:** namespace the classes with a library or a suffix, and add a Check uniqueness rule. Check that every feature produced a per-scenario result file.

### K7. "Never a silently reduced suite" has holes (design, style)
- **Scope:** CUJ 6; Component 11; Check table.
- **Discrepancy:** "narrowing" is undefined, and "anything other than the default" would block legitimate policies such as `not @slow`. `LUNITBDD_TAGS` can narrow the CI suite with no finding. The tracked ini is edited locally, and a local Check run fails on the developer's own uncommitted changes.
- **Recommendation:**
  - a gitignored `lunitbdd.local.ini`;
  - define narrowing precisely, or use an allow-list;
  - log the effective tag expression and its source;
  - require an explicit opt-in before the environment override applies in CI.
- **Same finding in other stages:** C6 (Stage 6).

### K8. Per-scenario JUnit rewrite and the dangling "file 28" reference (design, structural, style)
- **Scope:** Component 8; Component 6 step 7.6.
- **Discrepancy:** "see file 28" points outside the feature spec. The design critic did not see the temp-file-and-rename rule because it lives in the implementation plan, and raised truncated XML as a risk. The full re-render after every scenario is quadratic in scenario count.
- **Note:** the implementation plan (file 28) already writes a temp file and renames it. The finding stands as a spec-level gap: state the rule in Component 8.
- **Same finding in other stages:** Z8, Z9 and I6 (Stage 5); C19 (Stage 6).

### K9. JUnit test case identity is unstable or ambiguous (design)
- **Scope:** Component 8; CUJ 5.
- **Discrepancy:**
  - Examples values in the name ("load=1.2") rename the test whenever a value changes.
  - "Row n" is ambiguous when an outline has several Examples blocks.
  - Duplicate scenario names have no rule.
  - The claim of option C compatibility ignores VI file-name limits.
- **Recommendation:** a stable identity made of Examples block index plus row index; disambiguation for duplicates; a Check warning on duplicate names; and qualify or drop the option C claim.

### K10. CI cost, disk and runner assumptions are not quantified (design, style)
- **Scope:** The Problem; Component 12; Q1; S5; NFR.
- **Discrepancy:**
  - A 20 GB pull on every push costs about 40–50+ billed minutes on a private repository.
  - There is no monthly estimate for Gate 1.
  - Runner disk space and Windows process-isolation build matching are not checked.
  - The figures are given inconsistently: 16 minutes, 20 minutes, 20+.
- **Recommendation:** add a cost estimate, add disk and isolation checks to S5, name the self-hosted fallback with a trigger, and use one sourced figure throughout.

### K11. Several rejection rationales do not meet the Alternatives Rule (design, structural, style)
- **Scope:** D1, D2, C3, A5, B5, C6, A2.
- **Discrepancy:**
  - D1 says "goes against the author's choice", which is attribution, not a trade-off.
  - D2 has no cost comparison.
  - C3 cites D14, which is circular.
  - A5, B5 and C6 rest on "brief R13" alone.
  - The rationale wording is inconsistent across alternatives: "Rejected by author:", "Deferred", "not chosen", "dominated by" and others.
- **Recommendation:** use one form throughout: status, then the concrete trade-off, then the decision ID.

### K12. Labels used without definitions: option A/B/C, Sync, brief R2–R13, D10, pickle (structural, style)
- **Scope:** NG3; Component 3; D8; D10; B3; A5; B5; C6; Components 1 and 6.
- **Discrepancy:**
  - Option C is first used about 740 lines before B3 explains it.
  - Option A and Sync are never defined, and option B never appears.
  - The option letters clash with the Alternatives group letters.
  - D10 is opaque.
  - "Pickle" is never defined.
- **Recommendation:** define the binding options, Sync and pickle once, early. Replace D10 with the actual decisions, or link the brief.
- **Same finding in other stages:** C2, C3 and C20 (Stage 6).

### K13. Decision-log IDs collide with Alternatives IDs (structural)
- **Discrepancy:** Decision D1 to D17 and Alternatives D1 to D3 share a prefix, so "(D5)" inside Alternative D1 is ambiguous.
- **Recommendation:** rename one of the two series, for example DEC-n for decisions or E1–E3 for the alternatives.

### K14. Risks & Mitigations is not a top-level section, and the trailing sections sit under the wrong parent (structural)
- **Discrepancy:**
  - Risks is an H3 at the end of the Technical Plan.
  - Additional Resources and Future Improvements are H3s under Non-Functional Requirements.
  - Horizontal rules are used inconsistently.
- **Recommendation:**
  - promote Risks to `## Risks & Mitigations`, pointing to Dependencies, NG8 and NG9;
  - make Additional Resources and Future Improvements H2;
  - use horizontal rules consistently.
- **Missing risks to add** (design): class name collisions, the traceability loop, strict-refnum feasibility, and a single maintainer for a public package.

### K15. References are not links (structural)
- **Discrepancy:** the brief, the earlier design, the Cucumber repositories, pytest-bdd, LUnit, LMock and vipm.io are named but not linked.
- **Recommendation:** use relative links for repository documents and full URLs for external projects.

### K16. Absolute claims that the document's own caveats contradict (style)
- **Discrepancy:**
  - G7 "Results never disagree", while the document itself names a known gap and the LMock exception.
  - "No usable framework", which is subjective.
  - "Spike S2 confirms …", which presents an open question as a result.
- **Recommendation:** calibrate each claim and name its exceptions.

## Nits

| # | Lens | Finding |
| --- | --- | --- |
| K17 | design | G5 promises three suggestions; CUJ 2 shows one |
| K18 | design | Pending (5401) has no JUnit mapping; state that it maps to failure |
| K19 | design | Check runs user code (`Create World.vi`, `Steps.vi`); require it to be side-effect free and document that |
| K20 | design | An engine upgrade needs a LabVIEW restart (AppDomain); state it |
| K21 | design | The 500 ms plan target does not say cold or warm |
| K22 | design | Gate 1 metrics need measurement methods: git authorship for "written by QA", a mass-compile or diff test for "no resave" |
| K23 | design | S2 should also check LUnit's method naming rule for `Run Feature.vi` |
| K24 | design, structural | The error block 5400–5409 leaves no spare codes; several codes have no raise site; put them in a table |
| K25 | structural, style, Stage 6 | Engine operation grouping: "two for planning" counts Engine Info |
| K26 | structural | The spike list is out of order (S4 last, not labelled conditional); S3 has no Dependencies row |
| K27 | structural | Lines 32, 167, 548 and 1005 exceed the wrap width |
| K28 | structural | The heading "Technical Plan (Architecture)" differs from the standard's "Proposed Architecture" |
| K29 | style | Performance targets are assigned to S1, but S1 has no runner; per-step overhead belongs to the G timing test |
| K30 | style | Subjective cons in A6 and C7; jargon "dominated by" |
| K31 | style | "QA never use LabVIEW" is restated about eight times |
| K32 | style | "(unverified)" hedges with no follow-up; the redundant VIPM history note at Q8 |
| K33 | style | Vague phrasing: "much of the implementation", ".NET does everything it can", the LUnit support range claimed beyond what was tested |

## Gate

Uninterrupted mode, so there is no Stage 7 gate. Findings are consolidated in `consolidated_review_report.md`.
