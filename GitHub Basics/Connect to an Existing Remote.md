# Connect to an existing remote

[Handbook](../README.md) · Open [Command Prompt](../Using%20the%20Terminal.md) **inside your project**. The GitHub repo already exists.

## 1. Check both sides

```bat
git rev-parse --show-toplevel
git status -sb
git remote -v
```

If the root is a parent folder, **stop**. If you have local commits, continue to step 2.

**No local commits yet?**

- **GitHub empty** — [initialize and commit locally](Publish%20an%20Existing%20Folder.md#1-check-the-existing-folder), then return here before publishing.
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

If successful, go to step 4. If both branches advanced, review the graph. Use a [pull request](Create%20and%20Merge%20a%20Branch.md) or, for a personal branch, `git merge origin/main` to combine changes.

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
