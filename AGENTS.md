# TIP4PATLIBS

Course for PATLIB staff on the EPO Technology Intelligence Platform (TIP): notebooks, deck,
handouts. This repo is **public**: nothing confidential from mtc.berlin's other repos comes in.
Course dates, modules and numbers must agree with `mtc-patent-intelligence-reports` and
`mtc-depatech`.

## Run and verify
- `python3 .github/scripts/check_course.py`
- `python -m pytest 1_querylib/tests`: needs `epo.tipdata`, so fully only on TIP.
- Notebooks run only on TIP. For a changed notebook say whether it ran there.
- Handouts: `9_misc/handouts/source/build_handouts.py`.

## Rules that must hold
- `4_patentreports/` and `9_misc/ipscore/` are Riccardo Priore's material (see each
  `PROVENANCE.md`): never re-run or regenerate it, not even to tidy. Generated IPScore HTML is
  never edited by hand.
- No credentials in the repo, logs or notebook outputs.
- No invented figures: each number comes from a query or a cited source (PATSTAT Global, Autumn
  2025, unless stated).
- Prices and terms of the mtc.berlin offering are Arne's: never write or change them.
- Do not add `CLAUDE.md` files under `4_patentreports/`, `5_ipscore/` or `9_misc/`:
  `tip_tools.py` finds the repo root by the nearest one.

## TIP trap
`/home/<user>` is a symlink to `/home/jovyan`, so `Path.cwd().relative_to(Path.home())` raises;
use `Path.home().resolve()`.

## Branches and release
`main` is what participants get (`install.sh` clones it). Work goes into `develop`; a release to
`main` needs Arne. Open decisions: `OPEN-DECISIONS.md`.
