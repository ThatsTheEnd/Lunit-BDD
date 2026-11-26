# Round 2 · Stage 7: Critic Review

**Target:** `docs/designs/lunit_bdd.md`, FeatureRange (lines 1–1300)
**GoldfishContext:** `concepts_brief.md`, `LUnit-BDD Design Document.md`, `consolidated_review_report.md`. **Mode:** uninterrupted, single pass.

| Reviewer | Standard | Status | Result |
| --- | --- | --- | --- |
| `egm-design` | `feature-spec-standard` | completed | 1 Blocker, 7 Major, 12 Nit |
| `egm-structural` | `feature-spec-standard` | completed | 6 Major, 11 Nit |
| `egm-style` | none | completed | 5 Major, 19 Nit |

Prefixes: K2 = design, ST = structural, SY = style.

## Blocker

### K2-1. "Re-running the checks" cannot put checks on the bot commit (design)
- **Scope:** CUJ 1; Component 11; Component 14 step 6; risk row "Bot commit has no checks".
- **Problem:** GitHub re-runs a workflow for the original run's commit, not for the branch's new head. Required checks are evaluated on the head, which is now the bot commit, so a re-run leaves `main` blocked. This affects nearly every QA pull request that adds or changes a `@REQ-` tag, which is CUJ 1 and part of Gate 1.
- **Options:**
  - After the push, the job publishes the "Scenarios", "Features" and Check results on the bot commit's SHA using its existing `checks: write` permission, and the repository requires those check names. This is valid because the bot commit only changes `traceability.md`.
  - A documented manual trigger (close and reopen the pull request, an empty commit, `workflow_dispatch`). Each costs a full run of about 20 minutes.
  - Reconsider C9 (commit-back on `main` after merge).
- **Same finding elsewhere:** I2-1 part 2 (status copy), C2-6.

## Major

| # | Finding | Lens | Recommendation |
| --- | --- | --- | --- |
| K2-2 | Commit-back races and merges: a non-fast-forward push during the ~20-minute job is unhandled; QA's local branch diverges and a force push drops the bot commit; concurrent pull requests conflict on adjacent rows; nothing verifies the matrix on `main` (Gate 1); a Check run with parse errors can commit a partial matrix | design | Fetch, regenerate, retry once, then warn; `traceability.md merge=ours` in `.gitattributes`; a `main` push job; skip the commit-back when Check had parse errors or exited 2; add risk rows (also Z2-M1, I2-1) |
| K2-3 | Feature-level errors can pass: a file that does not parse gives zero pickles, so step 6 ("none selected") reports a pass; "mark every selected scenario failed" fails nothing; errors in steps 3–4 come before planning; engine load and version errors are missing from G7's exceptions | design, Stage 6 C2-1 | Apply step 8 before step 6; render one synthetic failing test case `<feature> [feature error]`; state whether planning continues after a step-4 error; extend G7's exceptions |
| K2-4 | The adopter CI workflow is unspecified; there is no fallback if headless LVPM install fails; the NFR says the DLL loads only from vi.lib, which is untrue for framework CI | design, Stage 5 Z2-M3, C2-5 | Ship an adopter template with the example and point the CUJs at it; name a fallback (pre-built derived image); correct the security statement |
| K2-5 | Feature classes can collide with non-feature classes (`power_supply.lvclass` in product code) | design | Make Check fail on a name equal to any class or library in the project, or put feature classes in one project library and check membership |
| K2-6 | S3 go/no-go has no fallback; no alternative entry evaluates other step-call mechanisms; DEC-22 and DEC-23 say "confirmed" before their spikes run | design, structural ST-12, style SY-M1 | Add an alternative (command-pattern step class with dynamic-dispatch `Run.vi`; weakly typed reference with Set Control Value and Run VI); name the fallback in the risk row; mark DEC-22 and DEC-23 "pending S3/S1" |
| K2-7 | "One World class per project" is not enforced, so `steps.md` can be wrong | design, style SY-N7 | Check error when feature classes resolve to more than one World class or registry |
| K2-8 / ST-6 | Alternative E1 (VIPM) is rejected by preference, although VIPM's 2020 support is exactly the Gate 2 risk | design, structural | State the concrete reason LVPM wins, or state the accepted trade-off: "the minimum may rise above 2020 SP1" |
| ST-1 / K2-18 | Alternative IDs E1–E3 still collide with the review escalations E1–E7 | structural, design | Rename the alternatives to D1–D3, or write "round-1 E1" with a link |
| ST-2 | G8 cites DEC-17; the renderer decision is DEC-18 | structural, Stage 6 C2-14 | Fix |
| ST-3 | Component 1 cites Component 16 for the golden suite; it is Component 15 | structural | Fix |
| ST-4 | No component prints CUJ 3's "steps.md is out of date" message; `git diff` prints only a diff | structural | Name the workflow step that echoes the message, or add a Check finding |
| ST-5 | Risks has no security rows (the `contents: write` token, DLL load path) and no rows for S5 or S2 failing | structural | Add the rows with their mitigations and fallbacks (self-hosted runner for S5) |
| SY-M2 | The G7 title "agree by construction" is contradicted by its four exceptions | style | Retitle "LUnit and per-scenario results agree"; "Exceptions, where the two can differ:" |
| SY-M3 | G6 "isolated" leaves out the resources shared behind references | style | "Scenario state is isolated … resources behind references are shared" |
| SY-M4 | The 20-minute loop has no derivation and differs from the 21 minutes used in the cost estimate | style | Break it down once and use one figure; S5 measures it |
| SY-M5 | "No framework found on vipm.io or elsewhere": "elsewhere" is unbounded | style | Name the sources searched and the date |

## Nits

| # | Lens | Finding |
| --- | --- | --- |
| K2-9 / C2-2 | design | The header logs engine info before step 3 fetches it |
| K2-10 | design | 5406/5407 are test failures in the runner but framework failures (exit 2) in Check; pick one |
| K2-11 | design | Put `timeout-minutes` on the container step so publishing keeps its own budget |
| K2-12 | design | The cost estimate leaves out the Windows `engine` job |
| K2-13 | design | How Check is invoked for the result-file check; does LUnit still run when Check exits 1? |
| K2-14 | design | Side-by-side `LoadFrom` without a strong name is uncertain; add mark-of-the-web to S1 or S7 |
| K2-15 | design | `Create World.vi` scope unstated; make it protected; add to S2 |
| K2-16 | design | Container code page may differ from the developer's; add to S5 or warn in Check |
| K2-17 | design | DEC-24 (code-page contract) has no alternatives entry |
| K2-19 / ST-16 | design, structural | Two output files share one line in the diagram |
| K2-20 | design | State the quadratic rewrite cost; what a 5411 in mid-loop does |
| ST-7 | structural | 5405 has no lifecycle step; Check's exit-2 list is incomplete (5407, 5411) |
| ST-8 / C2-2 | structural | After Feature condition differs between steps 8 and 10 |
| ST-9 | structural | No Check row for unknown config keys |
| ST-10 / C2-13 | structural | Suite-level `tags` property missing from Component 10 |
| ST-11 | structural | Some alternatives have no DEC or NG reference; link the earlier design where it is cited |
| ST-13 | structural | M0–M4, Tier A/B/C and Gate 1/2 missing from the glossary |
| ST-14 | structural | Promote the Decision log and Spike plan to H2; move NFR next to Risks |
| ST-15 | structural | `consolidated_review_report.md` is untracked, so the link breaks unless it is committed; LUnit and LMock links are placeholders |
| ST-17 | structural | NG12 sits after the catch-all NG11; list spacing in Component 8; Q6 has no "Decided by" |
| SY-N1–N19 | style | Overstatements and calibration: "solved", "spreadsheet nobody updates", "never needs edits", atomic-write condition, golden suite "same behavior", "breaks nothing", "most/heavy", "about a minute" unverified, pricing date, risk-row condition. Terminology: one name for Save for Previous Version, QA grammatical number, pickle vs scenario in Component 8, "VIPM only" wording, vague "scope kept small", placeholder LUnit link |

## Round-1 status (design critic)

**Resolved:** E3, E4, E5, E6, E7, T7, T9, T10, T12, T15, T17, T30, T32–T38, T41, T42.

**Partly resolved:**

| Item | Status |
| --- | --- |
| E1 | Residual collision case remains (K2-5) |
| E2 / T1 | Open through K2-1 and K2-2 |
| T2 | No fallback, and DEC-22 overclaims its status (K2-6) |
| T6 | Still open (K2-3) |
| T13 | Engine-job minutes not in the estimate (K2-12) |
| T14 | Open for K2-6, K2-8 and K2-17 |
| T16 | Duplicate E IDs remain |

Detailed Implementation Plan items are checked in Stage 9.
