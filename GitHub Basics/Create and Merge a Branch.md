# Create and Merge a Branch

**Terminal** · Start on `main` in a clean personal clone with write access to `origin`. Substitute your base branch for `main` and a new branch name for `feature/docs` if needed.

```sh
git pull --ff-only
git switch -c feature/docs
```
Edit and save a file on the new branch. Replace `path/to/file` and the example commit message.

```sh
git add -- "path/to/file"
git commit -m "Update documentation"
git switch main
git merge --ff-only feature/docs
git push origin main
```

## GitHub Desktop

1. Select **Current Branch → main**, then **Fetch origin** and **Pull origin** if offered. Open **Current Branch → New Branch**, name it `feature/docs`, and click **Create Branch**.
2. Edit a file. Under **Changes**, select it, enter a **Summary**, and click **Commit 1 file to feature/docs**.
3. Switch to **main**, then select **Current Branch → Choose a branch to merge into main → feature/docs → Merge feature/docs into main**. Click **Push origin**.

**Verify** · Select `main` on GitHub and confirm the new commit appears in its history. [Git branching and merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) · [GitHub Desktop merges](https://docs.github.com/en/desktop/working-with-your-remote-repository-on-github-or-github-enterprise/syncing-your-branch-in-github-desktop)
