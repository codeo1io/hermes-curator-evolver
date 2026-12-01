# Cycle-6 compounding: reusable lessons and prevention rules

**Run** `6f5d76c84f52491ba25460c4a6e1a454` · **Phase** compound (attempt `0cefc0271e6a4509ac4243e9537a75a3`) · **Date** 2026-09-02
**Skill**: ce-ship/ce-code-review methodology applied in-thread (no `ce-*` router on host — standing disclosed deviation, cycles 2-6).

Cycle 6 shipped U51+U52+U53(+U54) as `ab54279` (fix) + `1622c89` (docs) on
`fix/maintenance-cycles-1-5`, pushed to the codeo1io fork, PR #1 CI-green on both
matrix legs (286/286). This document extracts the transferable rules so the next
cycle starts from judgment, not rediscovery.

## Prevention rules (code-level)

1. **Never encode numeric semantics in regex lookarounds.** The `(?<!0\s)failed`
   lookbehind "guarded" a bare leading zero and cleared every count ending in a
   zero (`10 failed`, `100 failed`, `110 failed` → success). The durable fix is
   grammar, not regex: capture `(\d+)\s+failed` and compare `N > 0`.
   *Prevention*: any text-classification change ships a digit-width sweep
   (`1,10,20,100,110,1000,10,000` — including comma forms: `1,000` vs `1,200`
   behave differently) as a permanent test.
2. **Success phrases clear only their own clause.** A global "no errors"
   anywhere in a payload used to erase "deploy failed" three lines earlier.
   *Prevention*: scope cancellation to the same sentence/line (`[;\n；]` and
   sentence-terminal punctuation + whitespace) and test the cross-clause poison
   case explicitly.
3. **Generic `code` keys are ambiguous; explicit fields are not.** HTTP-shaped
   200/201/202/204 stored verbatim by tool wrappers is not a process failure —
   but only when no explicit failure field exists. `exit_code`/`returncode` keep
   strict (nonzero = error) semantics forever. *Prevention*: document the
   evaluation order in the module docstring and pin it with a test; when a
   docstring and a pinned test disagree, one commit reconciles them (S7 lesson:
   pick the code's truth, then say it).
4. **Cap the RESULT, never the SCAN.** Limits applied while iterating in storage
   order discard the newest data (10,040 sessions, limit 2 → two oldest; newest
   never read). *Prevention*: order → window → limit, with monotonicity asserted;
   hostile/repeat/infinite pagination must terminate with a disclosed
   truncation flag (`metadata_scan_truncated`), and counters must name what they
   count (`sessions_seen` vs `metadata_seen` vs `in_window` vs `selected`).
5. **Readers get read-only connections; writers hold the lock.** A reader's
   `with conn:` block can COMMIT or ROLL BACK another thread's in-flight
   transaction on a shared path. *Prevention*: `file:...?mode=ro` URI +
   `PRAGMA query_only=1` for every read path, single-flight cache keyed by
   normalized path, PRAGMA setup outside the global lock, and the docstring must
   state the guarantee actually delivered.
6. **One extraction entry point per concept.** Skill-name extraction diverged by
   tool (`read_file` payload vs `skill_view` list) so the same lookup attributed
   differently. *Prevention*: shared helper for ALL tools; count ACTIONS, not
   event rows (same-second double-tags collapse; second-granularity is a
   disclosed heuristic, `event_rows` ships alongside `event_count`).

## Craft lessons (test and tooling)

7. **Adversarial probes become permanent regressions.** The pass-6 reproducer
   corpus (`repro-pass6.py`/`-fixups.py`) lifted into the suite verbatim:
   249 → 286 tests, none deleted. *Prevention*: every assessment probe that
   flips gets a same-shaped unit test in the same change unit.
8. **Epoch-second fixtures dodge lint traps.** New tests that avoid
   `datetime` constructors entirely (epoch-second ints parsed by `_parse_dt`)
   keep the ruff count exactly flat (UP017/DTZ001 traps) — the standing "ruff
   never rises" discipline costs one fixture convention.
9. **Verify pre-change behavior before pinning blame.** F8 (`crashed:false`)
   looked like a regression but was probe semantics; `git archive HEAD` into a
   temp tree and re-running the probe byte-identically settled attribution.
   *Prevention*: pin a finding only after reproducing it on the pre-change tree
   when the probe itself is new.
10. **Load flakes need evidence, not hope.** A 2-of-~9 transient failure under
    heavy load was met with a widened-but-still-meaningful timeout (6→10s on the
    deadlock test), a 7-consecutive-green streak, and a full-CPU-load green run —
    and disclosed in the implementation report. *Provisional follow-up*: convert
    external-lock wall-clock assertions to window-count assertions (cycle-7
    candidate, pairs with U56).
11. **Match the repository's own commit topology.** One validated-tree fix commit
    + one companion docs commit (the repo's cycles-1-5 shape) beat per-file
    fragmentation; per-unit reviewability lives in the implementation report's
    change-unit map.

## Process lessons (campaign-level)

12. **Ship shape that worked**: commit locally (validated tree) → push branch to
    fork → fork-internal PR (head `fix/…` → base `main`) → observe CI by exact
    head sha → reconcile all three surfaces (local/fork/origin). The fork-internal
    PR is new this cycle (upstream PR #26 was closed earlier in favor of fork
    shipping); it runs CI without the first-time-contributor approval gate and
    leaves the merge to the conductor.
13. **Query CI by head sha, not by branch or recency.** The branch push doesn't
    trigger CI (main-only push trigger); the `pull_request` event run is the
    authoritative one for the pushed target.
14. **Origin is never-push, verify it.** Reconciliation re-queried origin
    (`ls-remote` + `actions/runs?head_sha=…` → 0 runs) rather than assuming.

## Cycle-7 candidates (concrete context, left for the next batch)

- **Core: U55 + U56** (B27 duplicate-name collision reporting — also U59's
  remediation prerequisite; B28 hygiene: version single-source incl. bundled
  SKILL.md, traceback hygiene, cap unification, **ruff gate in CI at the
  63-error baseline**, Q6 residual re-measure).
- **Then U18+U19** (still the highest-value carried defects with homes unchanged).
- **Extensions unlock**: U57 (bundled-origin provenance — live sanity baseline on
  this host: 81 tracked, 1 support-file-diverged `evaluating-llms-harness`),
  U58, U59 (consumes U55), U60 (needs U51 — now satisfied), U61.
- **U62 stays double-gated** (KTD28): re-verify `HERMES_INDEX_URL` liveness and
  PR #101237 state at the next research pass.
- **Watch item**: #95387 implicit skill prefetch — if it merges, `skill_view`
  attribution (U54) loses coverage; re-run U54's evidence.
- **Small cleanups surfaced this cycle**: `SKILL_TOOL_NAMES` is now a documented
  vocabulary constant only (extraction no longer consults it — retire or
  re-purpose in U55/U56); `error_events` pre-fix rows stay poisoned by design
  (append-only history — U58's reconciliation reads around them).
