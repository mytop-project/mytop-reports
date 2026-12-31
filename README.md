# mytop-reports

Shared code for droidtop, Pythia, Enginehost and droidtop-agent: the bug reporter (#655), crash capture and diagnostics archives.

One of the shared libraries of mytop-project/tracker#867, in the split the owner approved on 2026-11-21
(mytop-project/tracker#960, step 1.0). Where its code comes from: new; seeded from mytop-net's report module.

**Shared source snapshots, not standalone applications.** Native JVM unit tests qualify exact commits. Until a library version is declared, channel release tags include the exact source SHA, with no invented semantic version. Develop is integration only.

- **Platform-neutral:** no Android-only code; an Android adapter, where one is needed, is a separate, marked module.
  The programs also target mobile Linux.
- **Replace in place:** code moves here in the change that deletes the copy it replaces in a program.
- Licence: GPL-3.0 (see `LICENSE`).
