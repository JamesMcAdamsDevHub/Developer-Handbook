# Create and merge a branch

[Handbook](../README.md) / GitHub Basics

Use a branch to develop changes separately or request review. A small direct commit can be enough in a personal project if the branch allows it.

## Start from the intended base

In [Command Prompt](../Using%20the%20Terminal.md), open the repo root. Use `git status -sb` and `git branch -avv` to check for unfinished changes and find the base branch. The example uses `main` tracking `origin/main` and a new branch named `feature/docs`. Replace those names as needed.

Start clean so unfinished edits don’t follow you between branches. Switch to the base and bring it up to date. Skip the pull for a local-only repo.

```bat
git switch main
git pull --ff-only
```

If the pull fails, check the upstream and history before continuing. `--ff-only` lets Git advance without creating a merge commit. Create and switch to the new branch with `-c`. For a branch you already created, omit `-c`.

```bat
git switch -c feature/docs
git status -sb
```

Edit a file, then [stage, review and commit](Commit%20and%20Push%20Changes.md#2-choose-what-to-stage) on `feature/docs`. Check `git log -1 --oneline`. Choose **one** route below.

## A. Request review on GitHub

Recommended for shared work or a protected base branch. While on `feature/docs`, run `git push -u origin feature/docs`. On GitHub, open **Pull requests → New pull request**. Set **base** to `main` and **compare** to `feature/docs`. Review the diff, create the request and follow the required checks and approvals.

After GitHub shows **Merged**, switch to `main` and run `git pull --ff-only` to update your local copy. With a squash merge, look for the combined change rather than the original commit ID.

## B. Merge locally

For a personal repo where you can push directly, first update `main` again. Skip the pull and push for a local-only repo.

```bat
git switch main
git pull --ff-only
git merge --ff-only feature/docs
```

If the merge succeeds, review and test the result, then run `git push origin main`. If `--ff-only` refuses because both branches advanced, your feature commits remain on their branch. Use route A after switching back to `feature/docs`, or review and merge locally with `git merge feature/docs` from `main` if a merge commit is appropriate. Resolve any conflicts before pushing. Use `git merge --abort` to cancel an in-progress merge that started clean.

## GitHub Desktop alternative

1. Select the base under **Current branch**, then **Fetch origin** and **Pull origin** if offered. Choose **Current branch → New branch**, name it and confirm the base.
2. Edit, review and commit under **Changes**. For review, choose **Publish branch** and create a pull request on GitHub.
3. For a local merge instead, switch to the base, update it and choose **Current branch → Choose a branch to merge into main**. Select the feature branch, review the proposed merge and confirm. Push when ready.

**Verify** the intended files on the base branch after merging. Publishing the feature branch alone leaves the base unchanged.

[Git branches](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) · [Pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) · [Desktop merges](https://docs.github.com/en/desktop/working-with-your-remote-repository-on-github-or-github-enterprise/syncing-your-branch-in-github-desktop)
