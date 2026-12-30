# Commit and push changes

[Handbook](../README.md) · [Command Prompt](../Using%20the%20Terminal.md) inside your **connected repo**.

## 1. Check the branch and files

```bat
git status -sb
git remote -v
```

Check the push URL. No remote? [Publish a folder](Publish%20an%20Existing%20Folder.md) or [connect an existing repo](Connect%20to%20an%20Existing%20Remote.md).

## 2. Choose what to stage

**One file** — replace the path.

```bat
git add -- "README.md"
```

**Or everything under this folder**, including deletions. Check for secrets, generated files and [nested repos](Fix%20an%20Embedded%20Repository.md) first.

```bat
git add .
```

## 3. Review and commit

```bat
git diff --cached
```

Press **Q** to exit. If the selection looks right, replace the message and save locally.

```bat
git commit -m "Clarify the installation steps"
```

## 4. Upload when ready

**Already tracking the right branch** (e.g. `main...origin/main`)

```bat
git push
```

**First push of a new branch** — remember the upstream.

```bat
git push -u origin HEAD
```

**Check** the commit on GitHub. Unstaged edits stay local.

<details>
<summary>Stage part of a file, undo staging or handle a rejected push</summary>

- Pick individual edits with `git add -p -- "README.md"`.
- After the first commit, `git restore --staged -- "README.md"` unstages a file and keeps your edits.
- Push rejected? [Compare histories](Connect%20to%20an%20Existing%20Remote.md#3-check-the-remote) or [open a pull request](Create%20and%20Merge%20a%20Branch.md) for a protected branch.

</details>

<details>
<summary>GitHub Desktop</summary>

1. Check **Current repository** and **Current branch**.
2. Under **Changes**, select files and review the diff.
3. Enter a summary → **Commit** → **Push origin** or **Publish branch**.

</details>


[Review changes](https://git-scm.com/docs/git-diff) · [Git push](https://git-scm.com/docs/git-push) · [Desktop commits](https://docs.github.com/en/desktop/making-changes-in-a-branch/committing-and-reviewing-changes-to-your-project-in-github-desktop)
