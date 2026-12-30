# Publish an existing folder

[Handbook](../README.md) · [Command Prompt](../Using%20the%20Terminal.md) · Replace the path with your project folder.

**GitHub repo already exists?** [Connect to it](Connect%20to%20an%20Existing%20Remote.md). Here for a first commit only? Follow steps 1–2.

## 1. Check the existing folder

```bat
cd /d "D:\Projects\My Project" && git rev-parse --show-toplevel
```

- **This folder** — skip initialization.
- **A parent folder** — stop. If it owns your app, [commit from that root](Commit%20and%20Push%20Changes.md).
- **“Not a git repository”** — initialize here.

```bat
git init -b main
```

## 2. Commit your files

```bat
git status -sb
git remote -v
```

**Already committed?** Skip to step 3 for a new GitHub repo. Otherwise [connect](Connect%20to%20an%20Existing%20Remote.md#2-set-the-destination-once) or [push if connected](Commit%20and%20Push%20Changes.md).

**First commit** — check [Git identity](../Using%20the%20Terminal.md#git-setup-only-as-needed) and exclude secrets and generated files. For Unity, [follow the Unity guide](../Unity%20Project/Configure%20Git%20for%20Unity.md#4-ignore-generated-files) from step 4.

<details>
<summary>Create or check .gitignore</summary>

Create a plain text file named `.gitignore` in the repo root, without a `.txt` extension. Preserve existing entries. Add one pattern per line, e.g. `node_modules/` or `.env.local`. [Pick a template](https://github.com/github/gitignore) for your tools.

```bat
git check-ignore -v node_modules/ .env.local
git status --short
```

Replace both paths with yours. Expect a rule per ignored path and no generated files in status. Already tracked files stay tracked.

</details>

To include everything shown, stage and review. For one file, replace `git add .` with `git add -- "README.md"`.

```bat
git add . && git diff --cached
```

Stop on [embedded repo warnings](Fix%20an%20Embedded%20Repository.md). Press **Q** to exit the diff. If it looks right, commit.

```bat
git commit -m "Add project files"
```

**Existing GitHub repo?** [Connect it](Connect%20to%20an%20Existing%20Remote.md#2-set-the-destination-once) or [push if already connected](Commit%20and%20Push%20Changes.md#4-upload-when-ready). Stop here.

## 3. Publish once

**Choose one method.** Check earlier commits for secrets before sharing.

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

1. **File → Add local repository** → select this folder if missing from Desktop.
2. **Publish repository** → verify owner and name.
3. Clear **Keep this code private** for public access or leave it checked for private. Confirm **Publish repository**.

</details>

**Check** the files, latest commit and visibility on GitHub.

[GitHub’s import guide](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github) · [CLI options](https://cli.github.com/manual/gh_repo_create) · [Desktop publishing](https://docs.github.com/en/desktop/adding-and-cloning-repositories/adding-an-existing-project-to-github-using-github-desktop)
