# TIP4PATLIBS

Course material for PATLIB staff on the EPO Technology Intelligence Platform (TIP): notebooks that
run top to bottom on TIP, plus deck and handouts, and the basis for a bookable mtc.berlin offering
(`9_misc/plan/offering-tip-presentation-and-workshop.md`). Siblings
`mtcberlin/mtc-patent-intelligence-reports` and `mtcberlin/mtc-depatech` market it; dates,
modules and numbers must agree across all three, so check their live state first. This
repo is **public**: nothing confidential from a sibling comes in.

A document and data project: **no staging**; the environment is TIP's JupyterLab.

## Rules that must hold
`.github/scripts/check_course.py` enforces the ones marked ✓.
1. ✓ Every `.py` compiles; the three `tip_tools.py` copies stay byte-identical.
2. ✓ Riccardo Priore's notebooks in `4_patentreports/` ship executed, code folded. Guest material
   there and in `9_misc/ipscore/` is **never re-run or regenerated**.
3. ✓ A participant's answers (`0_questionnaire_output/`) are never committed.
4. ✓ `install.sh` parses and stays idempotent.
5. No credentials in repo, logs or notebook outputs: DPMA (`DPMA_USER`/`DPMA_PASS`) and TIP
   access come from the environment.
6. No invented figures: every number comes from a query or a cited source (PATSTAT Global,
   Autumn 2025, unless stated).
7. Prices and terms of the offering are Arne's decisions; never write or change them.
8. Never weaken a gate (check script, gitleaks, CI) to get green.

## Run and verify
- `python3 .github/scripts/check_course.py`: the invariants, stdlib only.
- `python -m pytest 1_querylib/tests`: needs `epo.tipdata`, so fully only on TIP.
- Notebooks only run on TIP. For a changed notebook, say whether it ran there and look at the
  result. Handouts: `9_misc/handouts/source/build_handouts.py`.

## Delivery
`main` is what participants get: `install.sh` clones `main`, and `main` is the default branch, so
GitHub's front page shows `main`'s README. `develop` is not public yet. Paths in
`.github/CODEOWNERS` need Arne.

## More
Open questions: `OPEN-DECISIONS.md`; to-dos: `9_misc/plan/open-items.md`; layout, TIP notes,
conventions, guest material: `docs/agents.md`.
