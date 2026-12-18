# Contributing

## Setup

- Use **AnyLogic 8.9.10**. Older versions may not open files saved by newer ones.
- Clone the repo, then open the `.alp` file in AnyLogic.

## Team workflow

Each AnyLogic model is a single XML `.alp` file, and Git can't reliably merge edits to the same part of it. To avoid painful conflicts:

1. **One branch per change** (`feature/<name>`), and open a pull request into the default branch. Don't commit directly to it.
2. **Pull before you start, push when you finish.** Keep branches short-lived.
3. **Don't edit the same agent, page or experiment at the same time as someone else.** Say in the team chat what you're working on.
4. **Save and close AnyLogic before committing**, so the file on disk is complete.
5. **Split large models** into separate agent types and library files where possible, so people touch different files.
6. If a merge conflict hits the `.alp` file, don't resolve it by hand. Take one side (`git checkout --theirs/--ours <file>`) and redo the other person's change in AnyLogic.
7. Keep generated output (`out/`, exports, logs) out of Git. The `.gitignore` handles this.

## Where things go

- New strategy models go in `FinalModels/<strategyName>/`, with their input CSVs and `3d/` folder beside the `.alp`.
- Screenshots and figures for the README go in `docs/images/`. Save them as real PNG or JPEG files. iPhone and Mac screenshots are sometimes HEIC files with a `.jpg` name, and GitHub can't display those.
- Superseded models go in `archive/` rather than being deleted.
