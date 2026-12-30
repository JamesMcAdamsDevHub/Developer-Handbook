# Commit and Push Changes

## Terminal

Start in a cloned repository with saved changes, a Git author name and email, and write access to the current branch on `origin`. Replace `path/to/file` with a changed file and `Describe the change` with your summary. Run the first block and review the staged diff before committing.

```sh
git status --short --branch
git add -- "path/to/file"
git diff --cached
```

```sh
git commit -m "Describe the change"
git push --set-upstream origin HEAD
git status --short --branch
```

**Verify** · The branch status shows its upstream with no ahead/behind count.

## GitHub Desktop

Under **Changes**, check the files to include and inspect their diffs. Enter a **Summary**, click **Commit 1 file to main** (the count and branch reflect your selection), then **Push origin** (**Publish branch** on its first push).

[GitHub Desktop commits and pushes](https://docs.github.com/en/desktop/making-changes-in-a-branch/committing-and-reviewing-changes-to-your-project-in-github-desktop)
