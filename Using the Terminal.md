# Using the terminal on Windows

[Handbook](README.md) / Getting started

## Do I need to type a path?

If the prompt already shows the right folder, **skip `cd`**. Otherwise, open that folder in File Explorer, click the address bar, type `cmd` and press **Enter**. This opens Command Prompt there. You can also change folders in a terminal you already have open.

Suppose the project is `D:\Projects\Developer Handbook`. Replace this example with your own path. Quote paths containing spaces. Run **one** of the following options.

| Situation | Command Prompt | PowerShell |
| --- | --- | --- |
| Show the current folder | `cd` | `Get-Location` |
| Go there from anywhere | `cd /d "D:\Projects\Developer Handbook"` | `Set-Location -LiteralPath "D:\Projects\Developer Handbook"` |
| Already in `D:\Projects` | `cd "Developer Handbook"` | `cd "Developer Handbook"` |
| Go up one level | `cd ..` | `cd ..` |
| List files including hidden items | `dir /a` | `Get-ChildItem -Force` |

In Command Prompt, `/d` changes drives too. If `cd` fails, stop and check the path. Later commands would still run in the previous folder.

## Which folder does a guide mean?

```text
D:\Projects\                      parent
    Developer Handbook\           project root
        .git\                     local Git history and settings
        README.md                 file in the root
        GitHub Basics\            subfolder
```

- **Parent** means the folder that will contain a new project. A command such as `git clone URL "Developer Handbook"` creates the child for you.
- **Project root** means the existing project folder. For npm, look for the app’s `package.json`. For Unity, look for `Assets`, `Packages` and `ProjectSettings` together. In a repository with multiple apps these can be below the Git root.
- **Relative paths** start where you are. `.` means here and `..` means the parent. From the root, `git add -- "GitHub Basics/Clone a Repository.md"` stages one file. The `--` separates Git options from file names.

For multiple commands, change folders once. For one Git command from elsewhere, use `-C` with a path. Your terminal stays where it was.

```bat
git -C "D:\Projects\Developer Handbook" status
```

## Reading the examples

Use Command Prompt for blocks marked `bat`. Most `git` and `npm` commands also work in PowerShell. If PowerShell blocks `npm.ps1` or `npx.ps1`, use `npm.cmd` or `npx.cmd`. Code blocks marked `css`, `js` or `tsx` belong in files. Replace example names, paths and URLs before running commands. Run one step at a time, read the output and stop on unexpected errors. Press **Q** to leave a Git diff or log viewer.

## Git setup, only as needed

Install [Git for Windows](https://git-scm.com/downloads/win) for terminal workflows. Check your identity inside the repository before committing.

```bat
git --version
git config --get user.name
git config --get user.email
```

If missing or incorrect, replace the examples below. These settings apply to the current repo. Add `--global` after `config` only if you want the same defaults for all your repositories. Commits record this email. For privacy, copy your GitHub-provided address from [email settings](https://github.com/settings/emails) before committing.

```bat
git config user.name "Your Name"
git config user.email "you@example.com"
```

Commit identity and GitHub sign-in are separate. For HTTPS, follow Git’s sign-in prompt when it needs access. If you choose a `gh` workflow, install [GitHub CLI](https://cli.github.com/), check `gh auth status` and run `gh auth login` if needed. Choose GitHub.com and browser login for a typical personal account. You can use Git and the GitHub website without installing `gh`.

[Command Prompt cd](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cd) · [PowerShell Set-Location](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/set-location) · [Git options](https://git-scm.com/docs/git) · [Commit email](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address)
