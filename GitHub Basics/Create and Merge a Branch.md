# Create and merge a branch

[Handbook](../README.md) · [Command Prompt](../Using%20the%20Terminal.md) in the repo root. Replace `main` and `feature/docs` as needed.

## 1. Start clean

```bat
git status -sb
git branch -avv
```

Commit or set aside unfinished work first. For local-only work, run just `git switch main`.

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

If both branches advanced, switch back to `feature/docs` and use the pull request route. Otherwise test before pushing.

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

[Git branches](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) · [Pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) · [Desktop merges](https://docs.github.com/en/desktop/working-with-your-remote-repository-on-github-or-github-enterprise/syncing-your-branch-in-github-desktop)
