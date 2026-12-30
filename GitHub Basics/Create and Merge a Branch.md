# Create and merge a branch

[Handbook](../README.md) · [Command Prompt](../Using%20the%20Terminal.md) · Replace the repo path, `main` and `feature/docs`.

## 1. Start clean

```bat
cd /d "D:\Projects\My Project" && git status -sb
git branch -avv
```

Use a repo with at least one commit. Save unfinished work first. For local-only work, run just `git switch main`.

```bat
git switch main && git pull --ff-only
```

## 2. Create the branch

```bat
git switch -c feature/docs
git status -sb
```

For an existing branch, omit `-c`. Edit files and [stage, review and commit](Commit%20and%20Push%20Changes.md#2-choose-what-to-stage) on `feature/docs`.

## 3. Choose one merge method

**Pull request** — best for shared or protected branches.

```bat
git push -u origin feature/docs
```

1. **GitHub → Pull requests → New pull request**.
2. Set **base** to `main` and **compare** to `feature/docs`.
3. Review, submit and complete required checks. After GitHub shows **Merged**, update locally.

```bat
git switch main && git pull --ff-only
```

<details>
<summary>Merge locally instead — for direct write access</summary>

Skip pull and push for local-only work. Stop if a step fails.

```bat
git switch main && git pull --ff-only
```

```bat
git merge --ff-only feature/docs
```

A failed fast-forward leaves the branches separate. If both advanced, switch back to `feature/docs` and use the pull request route. For local-only work, review both branches before choosing a regular merge. Test the result before pushing.

```bat
git push origin main
```

</details>

<details>
<summary>GitHub Desktop</summary>

1. Select the base → **Fetch origin** → **Pull origin** if offered.
2. **Current branch → New branch** → name it and confirm the base.
3. Edit and commit. **Publish branch** for review, or switch to the base and choose **Current branch → Choose a branch to merge into main**. Select your feature, merge and push.

</details>

**Check** the changed files on `main`. Publishing the feature alone leaves `main` unchanged.

<details>
<summary>Resolve a regular merge conflict</summary>

Start with `git status`. Only follow these steps during a pending merge.

1. Edit each conflicted file, keep the intended changes and remove conflict markers.
2. Stage each resolution with `git add -- "README.md"` using the actual file path.
3. Check `git status` and `git diff --cached`. Test, then run `git merge --continue` and save the commit message.

To cancel a pending merge, use `git merge --abort`. A failed `--ff-only` check starts no merge.

</details>

<details>
<summary>Remove a merged local branch</summary>

Only after verifying the feature on `main`, run

```bat
git switch main && git branch -d feature/docs
```

If Git refuses, check for unmerged work or a squash merge before doing anything else.

</details>

[Git branches](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) · [Pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) · [Desktop merges](https://docs.github.com/en/desktop/working-with-your-remote-repository-on-github-or-github-enterprise/syncing-your-branch-in-github-desktop)
