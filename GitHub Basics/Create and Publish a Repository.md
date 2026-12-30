# Create and publish a repository from scratch

[Handbook](../README.md) / GitHub Basics

Use this when **neither a local project nor a GitHub repo exists**. Already have a folder, including one created by Unity or Next.js? [Publish that folder](Publish%20an%20Existing%20Folder.md). Already have a GitHub repo? [Clone it](Clone%20a%20Repository.md) if you need a copy, or [connect existing files](Connect%20to%20an%20Existing%20Remote.md).

## Choose your settings

| Choice | When to use it |
| --- | --- |
| Public or private | Choose **public** for a portfolio or shared reference anyone can see. Choose **private** to restrict access. Check the owner before publishing. |
| README | Recommended for a new project. It explains the project and gives GitHub a first commit. Skip it if you want an empty destination for a local first commit. |
| .gitignore | Choose a matching template if you know the tools you’ll use, or add rules before staging generated files. |
| License | Add one if you want to specify how others can use your work. Public visibility alone doesn’t grant a general license to reuse it. |

Choose **one** method. Use an unused name in place of `my-project`. For a local copy, choose a [parent folder](../Using%20the%20Terminal.md) outside other repositories, such as `D:\Projects`. The new project will live at `D:\Projects\my-project`.

## GitHub website

1. Sign in, select **New repository**, and choose the owner and name.
2. Choose visibility and optional files from the table, then click **Create repository**.
3. If you want a local copy, [clone it once](Clone%20a%20Repository.md). For GitHub-only editing, you’re done.

## GitHub CLI

With Git installed and [GitHub CLI signed in](../Using%20the%20Terminal.md#git-setup-only-as-needed), open Command Prompt in the parent folder. The example creates a **public** repo, adds a README and downloads a local copy. Replace `--public` with `--private` for private access.

```bat
gh repo create my-project --public --add-readme --clone
```

Skip `--add-readme` for an empty repo. Skip `--clone` for GitHub only, and then skip the next block too. For guided prompts instead of flags, run `gh repo create` and choose creation from scratch.

If cloning succeeded, enter the new folder and check its destination.

```bat
cd my-project
git remote -v
```

## GitHub Desktop

1. Select **File → New repository**. Enter a name and choose the **parent** under **Local path**. Check the final path shown before creating it.
2. Choose the starter files and click **Create repository**. Stop here if you only want local version control.
3. To upload, click **Publish repository**. Clear **Keep this code private** for a public repo or leave it checked for a private one. Check the owner and confirm **Publish repository**.

**Verify** on GitHub that the owner, name and visibility match your choices. Expect your starter files or an empty setup screen. After editing locally, [commit and push](Commit%20and%20Push%20Changes.md).

[GitHub CLI options](https://cli.github.com/manual/gh_repo_create) · [GitHub Desktop setup](https://docs.github.com/en/desktop/overview/creating-your-first-repository-using-github-desktop) · [Licensing a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)
