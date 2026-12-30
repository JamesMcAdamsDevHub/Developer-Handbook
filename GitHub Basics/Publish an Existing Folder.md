# Publish an existing folder

[Handbook](../README.md) · Open [Command Prompt](../Using%20the%20Terminal.md) **inside the folder**.

**Already created the GitHub repo?** [Connect to it](Connect%20to%20an%20Existing%20Remote.md). Don’t clone inside this folder.

## 1. Check the existing folder

```bat
git rev-parse --show-toplevel
```

- **This folder** — skip initialization.
- **A parent folder** — stop. You’re inside another repo.
- **“Not a git repository”** — initialize here.

```bat
git init -b main
```

## 2. Commit your files

```bat
git status -sb
git remote -v
```

Already connected? [Commit and push](Commit%20and%20Push%20Changes.md). Already committed? Skip to step 3. If you created the GitHub repo separately, [connect it](Connect%20to%20an%20Existing%20Remote.md#2-set-the-destination-once) after committing and skip step 3.

Exclude secrets and generated files with `.gitignore` first. [Unity setup](../Unity%20Project/Configure%20Git%20for%20Unity.md) · [Git identity](../Using%20the%20Terminal.md#git-setup-only-as-needed)

To include everything shown, stage and review. For one file, replace `git add .` with `git add -- "README.md"`.

```bat
git add . && git diff --cached
```

Stop on [embedded repo warnings](Fix%20an%20Embedded%20Repository.md). Press **Q** to exit the diff. If it looks right, commit.

```bat
git commit -m "Add project files"
```

## 3. Publish once

**Public** lets anyone read and clone. **Private** restricts access. Check earlier commits for secrets too.

**GitHub CLI** — [sign in](../Using%20the%20Terminal.md#git-setup-only-as-needed), replace `my-project` and choose visibility. This example publishes **publicly**. Swap `--public` for `--private` to restrict access.

```bat
gh repo create my-project --source=. --remote=origin --public --push
```

`--source=.` uses this folder. `--remote=origin` saves the URL. Omit `--push` to upload later.

<details>
<summary>Instead, use the GitHub website</summary>

1. **New repository** → choose owner, name and visibility.
2. Leave README, license and .gitignore off so the remote starts empty.
3. **Create repository** → [connect the remote](Connect%20to%20an%20Existing%20Remote.md#2-set-the-destination-once).

</details>

<details>
<summary>Instead, use GitHub Desktop</summary>

1. **File → Add local repository** → select this folder.
2. **Publish repository** → verify owner and name.
3. Clear **Keep this code private** for public access or leave it checked for private. Confirm **Publish repository**.

</details>

**Check** the files, latest commit and visibility on GitHub.


[GitHub’s import guide](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github) · [CLI options](https://cli.github.com/manual/gh_repo_create) · [Desktop publishing](https://docs.github.com/en/desktop/adding-and-cloning-repositories/adding-an-existing-project-to-github-using-github-desktop)
