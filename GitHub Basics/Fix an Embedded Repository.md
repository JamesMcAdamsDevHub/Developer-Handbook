# Fix an embedded repository warning

[Handbook](../README.md) / GitHub Basics

`warning: adding embedded git repository` means Git found another repository inside the one you’re staging. A normal clone of the outer project won’t include the inner files. **Pause before committing.** A staged entry hasn’t been published.

## Check which folder is which

Start in the **outer** project. This example uses an inner folder named `Developer Handbook`. Replace that name everywhere with the path in your warning.

```bat
git rev-parse --show-toplevel
git status
git ls-files --stage -- "Developer Handbook"
git -C "Developer Handbook" rev-parse --show-toplevel
git -C "Developer Handbook" status --short --branch
git -C "Developer Handbook" remote -v
```

Two different roots and an entry starting with `160000` mean the outer repo records a reference to an inner commit. Save the inner remote URL if it’s the destination you meant to use. If the project intentionally uses a submodule, follow its [submodule instructions](https://git-scm.com/docs/git-submodule) instead.

## Undo only an accidental new entry

Use this if the outer `git status` shows the folder as a staged **new file**. If it was already committed, first review `git log -- "Developer Handbook"` and the project’s `.gitmodules` file, if present. The steps below address the uncommitted case.

- If the outer repo has commits, run `git restore --staged -- "Developer Handbook"`.
- Before the outer repo’s first commit, confirm that `git status` says **No commits yet** and the exact path has a single `160000` entry. Only in that case, use `git rm --cached -f -- "Developer Handbook"`. Git can refuse to unstage this reference without `-f` because there’s no first commit to compare against. **Keep `--cached`** so only the staged reference is removed and the folder stays on disk.

Run `git status` again. The folder may appear as untracked. **Running `git add .` now would stage it again.**

## Keep the right copy

- **Accidental clone.** In File Explorer, move the entire inner folder, including its hidden `.git`, to a new location outside the outer project. For example, move `D:\Projects\Developer Handbook\Developer Handbook` to `D:\Projects\Handbook backup`. Keep it until you have checked both copies. [Connect the outer project to GitHub](Connect%20to%20an%20Existing%20Remote.md).
- **Independent project.** Keep it in a sibling folder, or add its exact directory path to the outer `.gitignore` if it must stay nested and untracked.
- **Files belong in the outer project.** Keep the inner repo as a separate backup. Copy only the wanted files back, excluding its `.git` and local-only files. This copies the current contents without importing their commit history.

**Verify** with `git status` and `git diff --cached --stat` in the outer repo. The accidental entry should be gone and any other staged edits should remain. Check that the moved copy still opens with its files and history.

[Git add](https://git-scm.com/docs/git-add) · [Git restore](https://git-scm.com/docs/git-restore) · [Git rm](https://git-scm.com/docs/git-rm)
