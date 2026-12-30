# Commit and push changes

[Handbook](../README.md) / GitHub Basics

**Stage** selects changes. **Commit** saves that selection locally. **Push** sends commits to a remote. You can commit offline and push later.

## 1. Check the project and branch

Open [Command Prompt](../Using%20the%20Terminal.md) in your existing repo root. Save your edits first.

```bat
git rev-parse --show-toplevel
git status --short --branch
git remote -v
git diff
```

Check the folder, branch and push URL. `git diff` shows unstaged changes to tracked files. Open new files marked `??` to review them separately. If you need a [feature branch](Create%20and%20Merge%20a%20Branch.md), confirm the correct branch before committing.

## 2. Choose what to stage

| Goal | Run one of these |
| --- | --- |
| One file, safest for a targeted edit | `git add -- "README.md"` |
| A folder and its contents | `git add -- "GitHub Basics"` |
| Selected parts of a tracked file | `git add -p -- "README.md"` |
| All changes under the current folder, including deletions and new unignored files | `git add .` |

Replace the example paths with yours. Check for secrets, generated files and [nested repositories](Fix%20an%20Embedded%20Repository.md) before staging everything.

```bat
git diff --cached --stat
git diff --cached
```

The staged diff is what the next commit will contain, including anything staged earlier. To unstage a file after the repository’s first commit, use `git restore --staged -- "README.md"`. This keeps your edits. If you edit a file after staging it, stage it again to include the newer edits.

## 3. Save locally

Check your [Git author identity](../Using%20the%20Terminal.md#git-setup-only-as-needed) if needed. Replace the example message with a summary of your change.

```bat
git commit -m "Clarify the installation steps"
git status --short --branch
```

If no remote is set, [publish to a new repository](Publish%20an%20Existing%20Folder.md) or [connect an existing one](Connect%20to%20an%20Existing%20Remote.md). Otherwise choose the appropriate push command.

## 4. Upload when ready

- **Tracking the correct branch already**, such as `main...origin/main` — use `git push`.
- **First push of a new branch** — use `git push -u origin HEAD`. This publishes the current named branch under the same name and remembers its upstream. Replace `origin` if your remote has a different name.
- **Push rejected** — run `git fetch origin` and inspect `git status -sb`. If you’re only behind and the worktree is clean, `git pull --ff-only` can catch up. If both sides have commits, [review both histories](Connect%20to%20an%20Existing%20Remote.md#3-choose-the-matching-case). If branch rules block direct pushes, use a [pull request](Create%20and%20Merge%20a%20Branch.md).

**Verify** with `git status -sb` and `git log -1 --oneline`. After a successful push the branch should match its upstream and the latest commit should be visible on that branch on GitHub. Unselected edits can still be present locally.

## GitHub Desktop alternative

Check **Current repository** and **Current branch**. Under **Changes**, review diffs and check only the files to include. Enter a **Summary** and click **Commit** for the displayed branch. Click **Push origin** or **Publish branch** when ready. Check **History** and the matching branch on GitHub.

[Review changes](https://git-scm.com/docs/git-diff) · [Git push](https://git-scm.com/docs/git-push) · [Desktop commits](https://docs.github.com/en/desktop/making-changes-in-a-branch/committing-and-reviewing-changes-to-your-project-in-github-desktop)
