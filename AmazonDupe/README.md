# AmazonDupe

AnyLogic simulation model.

## Setup

- **AnyLogic version:** _TODO: fill in (everyone must use the same version; older versions may not open files saved by newer ones)_
- Install [Git LFS](https://git-lfs.com) once per machine: `git lfs install`
- Clone, then open the `.alp` file in AnyLogic.

## Team workflow

AnyLogic models are a single XML `.alp` file, and Git cannot merge edits to the same part of it reliably. To avoid painful conflicts:

1. **One branch per change** (`feature/<name>`), and open a pull request into `main`. Don't commit directly to `main`.
2. **Pull before you start, push when you finish.** Keep branches short-lived.
3. **Don't edit the same agent, page or experiment at the same time as someone else.** Say in the team chat what you're working on.
4. **Save and close AnyLogic before committing**, so the file on disk is complete.
5. **Split large models** into separate agent types and library files where possible, so people touch different files.
6. If a merge conflict hits the `.alp` file, don't hand-resolve it. Take one side (`git checkout --theirs/--ours <file>`) and re-apply the other person's change in AnyLogic.
7. Keep generated output (`out/`, exports, logs) out of Git. The `.gitignore` handles this.

## Layout

_TODO: describe the model folder structure, inputs and which experiment to run._
