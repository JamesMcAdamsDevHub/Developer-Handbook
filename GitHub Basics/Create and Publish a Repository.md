# Create a repository from scratch

[Handbook](../README.md) · Start with **no local folder and no GitHub repo**.

Already have files? [Publish the existing folder](Publish%20an%20Existing%20Folder.md). Already on GitHub? [Clone a copy](Clone%20a%20Repository.md).

## 1. Choose the settings

| Choice | When to use it |
| --- | --- |
| Public | Anyone can read and clone |
| Private | Limit who can access it |
| README | Recommended first commit for a new project |
| .gitignore | Exclude generated files for your tools |
| License | Specify how others can reuse your work |

## 2. Pick one method

**GitHub CLI** — [sign in](../Using%20the%20Terminal.md#git-setup-only-as-needed). Start in the **parent folder**, outside another repo. Replace the path and choose an unused name.

```bat
cd /d "D:\Projects" && dir
```

This creates a **public** repo and downloads it. Replace `--public` with `--private` for restricted access.

```bat
gh repo create my-project --public --add-readme --clone
```

Skip `--add-readme` for an empty repo. For GitHub only, omit `--clone` and skip this next block.

```bat
cd my-project && git remote -v
```

<details>
<summary>GitHub website</summary>

1. Choose **New repository** → owner, name and visibility.
2. Pick starter files → **Create repository**.
3. [Clone once](Clone%20a%20Repository.md) if you need a local copy.

</details>

<details>
<summary>GitHub Desktop</summary>

1. **File → New repository** → enter name and select the **parent** for **Local path**.
2. Pick starter files → **Create repository**. Stop here for local only.
3. **Publish repository** → clear **Keep this code private** for public access or leave checked for private. Confirm publication.

</details>

**Check** the owner, visibility and starter files on GitHub.

[GitHub CLI options](https://cli.github.com/manual/gh_repo_create) · [GitHub Desktop setup](https://docs.github.com/en/desktop/overview/creating-your-first-repository-using-github-desktop) · [Licensing a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)
