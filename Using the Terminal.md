# Windows terminal basics

[Handbook](README.md)

**Fastest way** — Open the folder in File Explorer. Type `cmd` in the address bar and press **Enter**. You’re already there. Skip `cd`.

## 1. Pick the folder

| Task | Open |
| --- | --- |
| Create or clone a new project | Parent, e.g. `D:\Projects` |
| Publish or edit an existing project | Project itself, e.g. `D:\Projects\My Project` |
| Run npm | Folder with `package.json` |
| Configure Unity | Folder with `Assets`, `Packages` and `ProjectSettings` |

## 2. Already have a terminal open?

Replace the example path. Quotes handle spaces. Choose one block.

**Command Prompt** — `/d` also switches drives.

```bat
cd /d "D:\Projects\My Project" && dir /a
```

**PowerShell**

```powershell
Set-Location -LiteralPath "D:\Projects\My Project"
Get-ChildItem -Force
```

**One Git command from anywhere** — `-C` leaves your terminal where it is.

```bat
git -C "D:\Projects\My Project" status
```

| Shortcut | Meaning |
| --- | --- |
| `cd "My Project"` | Enter a child folder |
| `cd ..` | Go up one level |
| `.` | Current folder |
| `Q` | Exit Git’s log or diff viewer |
| **Ctrl+C** | Stop a running server |

**Stop if a command fails.** In Command Prompt, `&&` runs the next command only after success. In Windows PowerShell, run those commands separately. If PowerShell blocks npm scripts, use `npm.cmd` or `npx.cmd`.

## Git setup, only as needed

<details>
<summary>Check Git and set your commit name or email</summary>

Install [Git for Windows](https://git-scm.com/downloads/win). In your repo, check your settings.

```bat
git --version
git config --get user.name
git config --get user.email
```

Only change missing or incorrect values. Replace both examples. Commits expose your email, so consider a [GitHub no-reply address](https://github.com/settings/emails).

```bat
git config user.name "Your Name"
git config user.email "you@example.com"
```

These settings apply to this repo. Add `--global` after `config` for account-wide defaults.

</details>

<details>
<summary>Sign in to GitHub</summary>

For HTTPS, follow Git’s sign-in prompt. Only `gh` commands need [GitHub CLI](https://cli.github.com/).

```bat
gh auth status
```

If signed out, run this and choose GitHub.com and browser login.

```bat
gh auth login
```

</details>


[Command Prompt cd](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cd) · [PowerShell Set-Location](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/set-location) · [Git options](https://git-scm.com/docs/git) · [Commit email](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address)
