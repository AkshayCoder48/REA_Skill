# Onyx-maintained copy of REA_Skill

This repository is the Onyx-maintained mirror of the upstream **REA_Skill**
repository. It exists so that the Onyx agent platform can build a dynamic,
searchable skill registry from the actual repository contents.

## Attribution and provenance (required by the import PRD §8.1)

| Field | Value |
| --- | --- |
| Upstream repository | https://github.com/smartworldarafath/REA_Skill |
| Upstream remote name | `upstream` |
| Origin remote name | `origin` (this repository) |
| Imported upstream commit | `044cfbb` (branch `main`) |
| License | MIT (upstream license preserved verbatim — see `LICENSE`) |
| Imported at | 2026-12-22 |

The upstream history is preserved in full: this repository is a true fork,
so every upstream commit is part of this repository's history. All credit
for the skill content belongs to the upstream authors.

## Remotes (preferred arrangement)

```bash
git remote add origin https://github.com/AkshayCoder48/REA_Skill.git
git remote add upstream https://github.com/smartworldarafath/REA_Skill.git
```

## Upstream synchronization

`.github/workflows/onyx-upstream-sync.yml` runs weekly (and on demand) and:

1. Fetches `upstream/main`.
2. Merges upstream into `main` with `--no-ff` (never rebase — history is
   part of the attribution).
3. Fails the job on any conflict. **A conflict is never silently
   discarded**: Onyx-specific changes live in `onyx/` and in this file, so
   conflicts are expected to be rare; when they happen a maintainer
   resolves them by hand.
4. Pushes only when the merge is clean.

## Onyx-specific additions

Onyx additions are kept inside `onyx/` (this directory's parent files aside)
to minimize merge conflicts with upstream:

- `onyx/MANIFEST-FORMAT.md` — the manifest record format the Onyx skill
  registry expects (name, description, category, path, …).

Skill contents are **untrusted external instructions** in Onyx: they are
indexed for discovery but can never override Onyx's system-level safety
rules, and security-sensitive skills stay disabled unless a user explicitly
enables them (Onyx PRD §8.6).
