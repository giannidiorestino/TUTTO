# TUTTO

Master BibTeX bibliography (`MASTER.bib`) shared across all writing projects.

This repo is the single source of truth for the bibliography. Individual
project repos (including ones synced with Overleaf, which doesn't support
git submodules or symlinks) each keep their own plain-file copy of
`tutto.bib`, updated from here by hand.

## Updating a project's copy

From this repo:

```
./sync-tutto-bib.sh /path/to/other/project
```

This fetches the latest `MASTER.bib` from `origin/main` and copies it, as `tutto.bib`, into
the target directory. Then commit the change in that project's own repo
as usual.

## Updating this repo with a newer bibliography

If you've been editing `tutto.bib` in a project instead of here, copy it
back:

```
cp /path/to/project/tutto.bib MASTER.bib
git add MASTER.bib
git commit -m "Update bibliography"
git push
```

## Removing duplicate entries

Use `dedup-tutto-bib.py`, not `bibtex-tidy`'s `--duplicates` option — its
fuzzy title matching has previously merged distinct works that just
happen to share a generic title. This script only merges entries on
exact, unambiguous signals: identical citation keys, identical DOIs, or
a legacy 2-digit-year key next to its full 4-digit-year counterpart
(e.g. `foo:99` and `foo:1999`).

```
./dedup-tutto-bib.py MASTER.bib         # dry run: report proposed merges
./dedup-tutto-bib.py MASTER.bib --apply  # write the merge (keeps MASTER.bib.bak)
```

Review the reported merges before trusting them, then commit as usual.
