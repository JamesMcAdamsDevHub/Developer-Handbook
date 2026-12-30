# Publish an existing folder

[Handbook](../README.md) / GitHub Basics

**Use this when the files are on your computer and the destination on GitHub does not exist yet.** If you already created the GitHub repo, even an empty one, [connect to that remote](Connect%20to%20an%20Existing%20Remote.md) instead.

## 1. Check the existing folder

Open [Command Prompt](../Using%20the%20Terminal.md) **inside the project**. If the prompt already ends in your project folder, skip `cd`. Otherwise use a command like `cd /d "D:\Projects\My Project"` with your actual path.

```bat
git rev-parse --show-toplevel
```

| Result | Next step |
| --- | --- |
| The folder you meant to publish | Git is already initialized. Keep its history and go to step 2. |
| `fatal: not a git repository` | For an independent project, run `git init -b main` here. This creates local history storage. You can choose a different starting branch name. |
| A folder above this one | Stop. Your files are inside another repository. Work from that root if the files belong together. For a separate project, use a location outside that repo. |

## 2. Check what will be published

```bat
git status --short --branch
git remote -v
git log -1 --oneline
```

If a remote already points to your destination, [commit and push](Commit%20and%20Push%20Changes.md). If `origin` points somewhere else, [check the remote](Connect%20to%20an%20Existing%20Remote.md) before changing it. If you arrived here to prepare files for an existing empty GitHub repo, finish the local commit below and [return to the connection steps](Connect%20to%20an%20Existing%20Remote.md#2-set-the-destination-once). Skip step 3.

A message about no commits yet is expected in a fresh repo. **If your files are already committed, skip to step 3.** Git pushes commits, so saved edits still need a commit if you want them included.

Before staging, review [your Git identity](../Using%20the%20Terminal.md#git-setup-only-as-needed) and add ignore rules for local secrets and generated files. For example, an npm project might ignore `node_modules/`, `.next/` and `.env.local`. For Unity, [configure Git first](../Unity%20Project/Configure%20Git%20for%20Unity.md). An ignore rule cannot remove a file from earlier commits. Check the history you’re about to share, especially for credentials.

```bat
git status --short --untracked-files=all
```

If you intend to include everything shown, run the following from the root. For a smaller selection, replace `git add .` with a specific command such as `git add -- "README.md"`.

```bat
git add .
git diff --cached --stat
git diff --cached
```

Stop on an [embedded repository warning](Fix%20an%20Embedded%20Repository.md) or unexpected files. Once the staged changes look right, give the commit a descriptive message.

```bat
git commit -m "Add project files"
```

## 3. Choose who can see it

**Public** suits work you want anyone to read or clone. **Private** suits restricted work or a project you’re still checking. With an organization, check its available visibility choices and access rules. Neither option makes it safe to commit passwords.

Choose **one** publishing method below. Keep the local folder name if you like. A GitHub name such as `my-project` can differ from `My Project`.

### GitHub website and Git

On GitHub, choose **New repository**, set the owner, name and visibility, then leave README, license and .gitignore initialization off. This keeps the destination empty so your local commits can go first. Create the repository and [connect the empty remote](Connect%20to%20an%20Existing%20Remote.md).

### GitHub CLI

With [`gh` signed in](../Using%20the%20Terminal.md#git-setup-only-as-needed) and no existing `origin`, replace `my-project`. This example publishes publicly. Change `--public` to `--private` before running for restricted access.

```bat
gh repo create my-project --source=. --remote=origin --public --push
```

`--source=.` uses this folder, `--remote=origin` saves the destination and `--push` uploads commits. Omit `--push` to review before uploading. Use `OWNER/my-project` to select an organization you can publish to. Skip `--clone` because you already have the files.

### GitHub Desktop

Choose **File → Add local repository**, select the existing root and click **Add repository**. If Desktop already lists it, select it. Click **Publish repository**, check the owner and name, then clear **Keep this code private** for public access or leave it checked for private access. Confirm **Publish repository**. Adding a local repo to Desktop alone only lists it in the app.

**Verify** on GitHub that the visibility, branch, files and latest commit match your intent. For later edits, use [Commit and push](Commit%20and%20Push%20Changes.md).

[GitHub’s import guide](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github) · [CLI options](https://cli.github.com/manual/gh_repo_create) · [Desktop publishing](https://docs.github.com/en/desktop/adding-and-cloning-repositories/adding-an-existing-project-to-github-using-github-desktop)
