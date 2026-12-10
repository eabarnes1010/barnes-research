# Specification: Update `lin2026signoff` Bibliography Metadata (`update-signoff-paper-d71389`)

## 1. Objectives

Update the `@article{lin2026signoff, ...}` BibTeX entry in `_bibliography/papers.bib` of the `barnes-research` repository (`eabarnes1010/barnes-research.git`) on an isolated git worktree branch (`gemini/update-signoff-paper-d71389` off `main` `04aa9b7`) so that the Barnes Research Group publications page accurately reflects the public arXiv preprint (`arXiv:2612.13894`) and BayLearn 2026 peer-review status:

1. **Title**: Update from `Signoff: Bringing Human Accountability Back to Agent-Powered Research` to `git-signoff: Bringing Human Accountability Back to Agent-Powered Research`.
2. **Author List**: Verify and preserve `author = {Lin, Jerry}` (sole author on `arXiv:2612.13894`) alongside `group_led = {true}` (per `CONTRIBUTING.md` convention for group-member papers without Prof. Barnes as coauthor).
3. **Paper Link**: Add `preprint = {https://arxiv.org/abs/2612.13894}` (per `CONTRIBUTING.md` and commit `3074014` convention for arXiv preprints).
4. **Refereed Framing**: Remove `note = {non-refereed}` (per explicit human alignment decision Option B: BayLearn 2026 2-page NeurIPS-format submissions undergo Microsoft CMT peer review, matching non-archival workshop entry `lin2026runback`).

## 2. Scope & Project Structure

- **Target Repository**: `/Users/jerrylin/Desktop/polished_repos/barnes-research` (remote `origin`: `git@github.com:eabarnes1010/barnes-research.git`, base branch: `main`).
- **Isolated Worktree**: `/Users/jerrylin/.gemini/tmp/worktrees/barnes-research_update-signoff-paper-d71389` (feature branch: `gemini/update-signoff-paper-d71389`).
- **Production File Modified**:
  - `_bibliography/papers.bib` (sole persistent file modified after Phase 3 ephemeral cleanup; specifically `@article{lin2026signoff, ...}`).
- **Existing Test & Build Infrastructure Exercised (Unmodified)**:
  - `test/test_bibliography.py` (generalized bibliography integrity suite executed in CI via `.github/workflows/deploy.yml`).
  - `bin/build_pub_peryear.py` (stdlib BibTeX year parser invoked by `test_bibliography.py` and `deploy.yml`).
- **Ephemeral Lifecycle Artifacts (Purged at Phase 3 Step 7b via `git rm -rf --ignore-unmatch "update-signoff-paper-d71389"`)**:
  - `update-signoff-paper-d71389/spec.md`
  - `update-signoff-paper-d71389/plan.md`
  - `update-signoff-paper-d71389/test_signoff_bib.py` (entry-specific TDD RED/GREEN test suite validating `lin2026signoff` fields and BibTeX syntax without polluting Prof. Barnes's generalized `test/test_bibliography.py`, preserving commit `6c302bc` invariant)
  - `update-signoff-paper-d71389/review_prompt.md`
  - `update-signoff-paper-d71389/reviewer_scorecard.md`

## 3. Code Style & BibTeX Specification

Target BibTeX block in `_bibliography/papers.bib` (preserving 2-space indentation, column-15 `=` alignment, single outer braces, comma delimiters on all non-final fields, and no trailing comma on the final field):

```bibtex
@article{lin2026signoff,
  title       = {git-signoff: Bringing Human Accountability Back to Agent-Powered Research},
  author      = {Lin, Jerry},
  journal     = {Bay Area Machine Learning Symposium (BayLearn)},
  year        = {2026},
  group_led   = {true},
  preprint    = {https://arxiv.org/abs/2612.13894}
}
```

### Template & Rendering Invariants (`_layouts/bib.liquid`, `_layouts/bib_card.liquid`, `_config.yml`)
- **No Double-Bracing Around `git-signoff`**: `_layouts/bib.liquid` (`{{ entry.title }}` on line 28 and `cite_title` on line 297) and `_layouts/bib_card.liquid` (`{{ entry.title }}`) emit `entry.title` directly after `bibtex_filters: [latex, smallcaps, superscript]` rather than CSL APA sentence-casing. Extra inner braces (`{{git-signoff}}`) are unnecessary (no entry in `papers.bib` wraps acronyms like `AI`, `CESM2`, or `Run it Back`) and risk literal brace leakage.
- **Link Field Choice (`preprint` vs `arxiv`/`doi`/`html`/`url`)**: `preprint = {https://arxiv.org/abs/2612.13894}` renders both the `Preprint` link button (`_layouts/bib.liquid` lines 340–343) and the trailing URL in the `Cite` plain-text clipboard string (`_layouts/bib.liquid` lines 311–312, which ignores `entry.arxiv`). Using `doi` or `html` is prohibited for arXiv-only preprints (commit `3074014`).
- **Status Badge Preservation**: Because `doi`, `html`, `url`, `website`, `in_press`, and `hide_status` are absent, `_layouts/bib.liquid` lines 245–255 continue to render `&middot; Submitted / Preprint` and `group-led`, preventing misrepresentation as an archival journal article after `note = {non-refereed}` is removed.
- **Comma Separator Guard**: `group_led = {true}` previously lacked a trailing comma as the final field; adding `preprint` below it requires `group_led = {true},` so BibTeX/Jekyll-Scholar parses both fields.

## 4. Testing Strategy

1. **Phase 2 RED Test Suite (`update-signoff-paper-d71389/test_signoff_bib.py`)**:
   - Load `get_bib_entries` from `REPO_ROOT / "test" / "test_bibliography.py"` via `sys.path.insert(0, str(REPO_ROOT / "test"))` and `from test_bibliography import get_bib_entries` (matching the `sys.path.insert` pattern in `test/test_bibliography.py:58-59` and avoiding PEP 420 stdlib `Lib/test/__init__.py` shadowing, since `<repo>/test/` has no `__init__.py`), combined with strict per-field BibTeX key-value parsing (verifying balanced braces and mandatory trailing commas on every field except the last).
   - Assert exact `lin2026signoff` field contract:
     - Entry exists exactly once (`@article{lin2026signoff, ...}`).
     - `title == "git-signoff: Bringing Human Accountability Back to Agent-Powered Research"` (exact case match).
     - `author == "Lin, Jerry"`.
     - `journal == "Bay Area Machine Learning Symposium (BayLearn)"`.
     - `year == "2026"`.
     - `group_led == "true"`.
     - `preprint == "https://arxiv.org/abs/2612.13894"` (HTTPS `abs` URL, not `/pdf/` or `http://`).
     - `note` field is absent (specifically no `non-refereed` field).
     - `doi`, `html`, `url`, `arxiv` fields are absent.
   - Executed via isolated environment runner:
     `python3 ~/.gemini/scripts/run_in_env.py /Users/jerrylin/.gemini/tmp/worktrees/barnes-research_update-signoff-paper-d71389 pytest update-signoff-paper-d71389/test_signoff_bib.py`
     Must fail cleanly (`AssertionError` on `title`, missing `preprint`, and present `note`) prior to `_bibliography/papers.bib` edit.
2. **Phase 2 GREEN & Regression Suite**:
   - Run both `pytest update-signoff-paper-d71389/test_signoff_bib.py` and `pytest test/test_bibliography.py` via `run_in_env.py` (`test_pub_peryear_generator_runs` imports `build_pub_peryear.entry_years` in-memory to verify `papers.bib` parses cleanly without mutating `_data/pub_peryear.yml`; do NOT execute `python3 bin/build_pub_peryear.py` directly as a CLI command because `main()` ignores CLI flags and unconditionally overwrites `_data/pub_peryear.yml`).
3. **Post-Cleanup Verification (Phase 3 Step 7b)**:
   - After `git rm -rf --ignore-unmatch "update-signoff-paper-d71389"`, verify `git diff origin/main...HEAD` touches **only** `_bibliography/papers.bib`, and re-run `pytest test/test_bibliography.py` via `run_in_env.py` to confirm 100% pass.

## 5. Boundaries & Non-Goals

- **Non-Goals**:
  - Do NOT modify `/Users/jerrylin/Desktop/polished_repos/jerrylin96.github.io` (already updated in PR #25 / commit `9dae0b1`).
  - Do NOT modify any file in the primary workspace `/Users/jerrylin/Desktop/polished_repos/barnes-research`.
  - Do NOT push or merge to `main` (`eabarnes1010/barnes-research.git`); human engineer submits the PR from `gemini/update-signoff-paper-d71389`.
  - Do NOT reorder `@article{lin2026signoff, ...}` within `_bibliography/papers.bib` or add unrequested fields (`code`, `abstract`, etc.).
  - Do NOT mutate `_layouts/bib.liquid`, `_config.yml`, `_data/pub_peryear.yml`, or `test/test_bibliography.py` in the final PR diff.
- **Assumptions**:
  1. SSH push credentials for `git@github.com:eabarnes1010/barnes-research.git` permit pushing branch `gemini/update-signoff-paper-d71389` (consistent with prior PR #44 branch `eabarnes1010/update-jerry-papers`).
  2. Citekey `lin2026signoff` remains unchanged so existing anchor links (`#lin2026signoff`) remain stable.

## 6. Acceptance Criteria

- [ ] `@article{lin2026signoff, ...}` in `_bibliography/papers.bib` matches Section 3 byte-for-byte.
- [ ] `test/test_bibliography.py` and `update-signoff-paper-d71389/test_signoff_bib.py` pass 100% in GREEN phase; `test/test_bibliography.py` passes 100% post-ephemeral-cleanup.
- [ ] Final branch diff against `origin/main` modifies only `_bibliography/papers.bib` with zero ephemeral artifacts remaining.
- [ ] Primary workspace `/Users/jerrylin/Desktop/polished_repos/barnes-research` remains clean on `main` (`04aa9b7`).
