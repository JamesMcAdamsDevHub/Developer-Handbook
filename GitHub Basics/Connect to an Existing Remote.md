# Connect to an existing remote

[Handbook](../README.md) · GitHub repo already exists. In [Command Prompt](../Using%20the%20Terminal.md), replace the project path.

## 1. Check both sides

```bat
cd /d "D:\Projects\My Project" && git rev-parse --show-toplevel
```

- **Parent folder** — stop. Check which project owns the files.
- **“Not a git repository”** — expected for a folder without Git. Skip to **No local commits** below.
- **This folder** — check the branch and remotes.

```bat
git status -sb
git remote -v
```

Have local commits? Go to step 2. No remote output means none is configured.

**No local commits** or `No commits yet`

- **GitHub empty** — [initialize and commit locally](Publish%20an%20Existing%20Folder.md#1-check-the-existing-folder). Follow steps 1–2 only, then return to step 2 here.
- **GitHub has files** — [clone into a separate folder](Clone%20a%20Repository.md). Copy your files into that clone, comparing duplicates. Leave behind `.git`, secrets and generated files. [Commit and push](Commit%20and%20Push%20Changes.md) there.

## 2. Set the destination once

**No `origin`?** Replace the entire URL with the one from GitHub → **Code → HTTPS** or the empty repo’s setup page.

```bat
git remote add origin https://github.com/OWNER/REPO.git
```

If `origin` already exists, skip that command. Check both URLs before continuing.

```bat
git remote -v
```

<details>
<summary>Origin points somewhere else</summary>

Check your folder first. To keep the old connection, add a second remote and use `github` instead of `origin` below.

```bat
git remote add github https://github.com/OWNER/REPO.git
```

Only to replace the old connection, use this instead.

```bat
git remote set-url origin https://github.com/OWNER/REPO.git
```

</details>

## 3. Check the remote

```bat
git fetch origin && git branch -r
```

**Fetch failed?** Check access and URL. **Empty repo?** Go to step 4.

**Even one README counts as history.** If GitHub has commits, expand the steps below before pushing.

<details>
<summary>GitHub already has files — compare and combine histories</summary>

Start with a clean working tree. These examples use `main` on both sides. Substitute the actual target branch in `origin/main`.

```bat
git status -sb
git log --oneline --graph --all -12
git merge-base HEAD origin/main
```

**A commit ID prints** — the branches share history. Try a fast-forward.

```bat
git merge --ff-only origin/main
```

If successful, go to step 4. If both branches advanced, review the graph. On a personal branch, `git merge origin/main` combines changes. [Resolve conflicts](Create%20and%20Merge%20a%20Branch.md#3-choose-one-merge-method) before step 4. For a protected branch, publish your work on a separate branch and open a pull request.

**No ID and no error** — only proceed if you created the two histories independently for this same project. Save a backup branch first. Stop if the name is taken.

```bat
git branch before-connect
```

```bat
git merge --allow-unrelated-histories --no-commit origin/main
git status
```

**If a merge is pending**, resolve conflicts in each listed file. Keep the intended text, remove marker lines and stage each resolution, e.g. `git add -- "README.md"`. To cancel the pending merge, use `git merge --abort`.

```bat
git status
git diff --cached
```

Only commit if all conflicts are resolved and the merge is still pending.

```bat
git commit -m "Combine local and GitHub histories"
```

</details>

## 4. Push

Confirm the branch, destination and history are safe to share. Replace `main` with your current branch. If the remote has a different branch name, confirm where you want to publish first.

```bat
git push -u origin main
```

**Check** the latest commit on GitHub. If rejected, fetch again and review step 3. Avoid force-pushing.

[Managing remotes](https://docs.github.com/en/get-started/git-basics/managing-remote-repositories) · [Git merge](https://git-scm.com/docs/git-merge) · [Git merge-base](https://git-scm.com/docs/git-merge-base)
