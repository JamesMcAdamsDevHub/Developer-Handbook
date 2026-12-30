# Connect to an existing remote

[Handbook](../README.md) / GitHub Basics

Use this when **both your folder and the GitHub repository exist**. A remote is a saved URL. Adding it alone leaves your files and GitHub unchanged.

## 1. Check both sides

On GitHub, check the owner, visibility and files. An empty repo shows setup instructions. **A README, license or .gitignore means GitHub already has a commit.** Copy the HTTPS URL from **Code** or the empty repo’s setup page. Use SSH instead if you have an SSH key configured.

In [Command Prompt](../Using%20the%20Terminal.md), start **inside the local project**. Run `git rev-parse --show-toplevel`. If it prints a parent folder, stop and confirm which project you want to publish. If it prints your project folder, use `git log -1 --oneline` to check for a local commit. A folder without Git or a repo that says it has no commits yet belongs in one of the first two rows.

| Local folder | GitHub | What to do |
| --- | --- | --- |
| No local commits | Empty | [Initialize and commit your files](Publish%20an%20Existing%20Folder.md#1-check-the-existing-folder), then return to step 2 here. |
| No local commits | Already has files | [Clone](Clone%20a%20Repository.md) into a separate sibling folder. Copy only the project files you need into that copy, comparing same-named files first. Leave `.git`, secrets and generated files behind. [Commit and push](Commit%20and%20Push%20Changes.md) from the clone. |
| Local commits | Empty or populated | Continue below to keep your local history. |

## 2. Set the destination once

```bat
git status --short --branch
git branch --show-current
git remote -v
```

The examples use `main` for both branches. For an empty remote, substitute your current branch name in step 4. If both sides use `master`, substitute it throughout. If the names differ, decide whether to keep separate branches. For example, to match a remote `main`, you can rename your current local branch with `git branch -m main` if no local `main` exists. If no branch name prints, switch to the intended branch before pushing.

- **No `origin`** — Replace the example URL and run `git remote add origin https://github.com/OWNER/REPO.git`.
- **Correct `origin`** — Skip adding it. Check both the fetch and push entries.
- **Different `origin`** — Check that you’re in the right folder. To keep two destinations, add the new URL under another name with `git remote add github https://github.com/OWNER/REPO.git` and use `github` in place of `origin` below. Use `git remote set-url origin https://github.com/OWNER/REPO.git` only if you intend to replace the old link.

```bat
git remote -v
git fetch origin
git branch -r
```

Fetch updates your local view of GitHub without changing your working files. If it fails, check the URL and your access. An error is not proof the remote is empty.

## 3. Choose the matching case

**Empty GitHub repository.** If GitHub shows no commits and fetch succeeds with no branches for this remote, go to step 4.

**GitHub already has commits.** Confirm the target branch in `git branch -r`. Review the two histories before merging. Start with a clean working tree. Commit intended edits or set unfinished work aside first.

```bat
git log --oneline --graph --decorate --all -15
git diff --stat HEAD origin/main
git merge-base HEAD origin/main
```

- **A commit ID prints.** The branches share history. Run `git merge --ff-only origin/main`. If it succeeds or says you’re up to date, continue to step 4. If the branches diverged, review `git log --left-right --oneline HEAD...origin/main`. On your own branch, use `git merge origin/main` if you want to combine both sets of changes. For a shared branch, follow the team’s merge or pull request process.
- **No ID prints, both branches exist and you initialized them separately.** Use the next section only if you confirmed these are two histories for the same project. An error or a shallow clone warrants further checking.

### Both sides started independently

For example, your local handbook has a full README and GitHub has its own starter README. Confirm the destination again. Save a local branch pointing to your current commit, using an unused name. Then combine the two histories for review.

```bat
git branch before-connect
git merge --allow-unrelated-histories --no-commit origin/main
git status
```

### Resolve a conflict or finish a pending merge

If Git reports a conflict, open each conflicted text file. In a normal merge, the lines between `<<<<<<< HEAD` and `=======` are local, and the lines below `=======` up to `>>>>>>>` are incoming. Keep the intended content from either or both versions, remove the marker lines and save. Stage each resolved file, for example `git add -- "README.md"`. You can cancel an in-progress merge with `git merge --abort` if you started clean.

```bat
git diff --cached --stat
git diff --cached
git status
```

Once all conflicts are resolved and Git says the merge is still in progress, run `git commit -m "Combine local and GitHub project history"`. If the merge failed to start, investigate the error first.

## 4. Publish the current branch

Check the commits and files for secrets and confirm write access. This sends local `main` and sets its upstream, the branch Git uses for future pushes and pulls.

```bat
git push -u origin main
git status --short --branch
```

**Verify** that `main...origin/main` shows no ahead or behind count and GitHub shows the expected files and commit. If GitHub rejects a push because the remote moved, fetch again and review step 3. Avoid force-pushing over another history. For a protected branch, [use a pull request](Create%20and%20Merge%20a%20Branch.md).

[Managing remotes](https://docs.github.com/en/get-started/git-basics/managing-remote-repositories) · [Git merge](https://git-scm.com/docs/git-merge) · [Git merge-base](https://git-scm.com/docs/git-merge-base)
