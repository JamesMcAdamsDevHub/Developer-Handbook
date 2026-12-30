# Clone a repository

[Handbook](../README.md) · Use this for **a new local copy**. Have your files already? [Connect the folder](Connect%20to%20an%20Existing%20Remote.md).

## 1. Open the parent folder

For `D:\Projects\My Project`, open [Command Prompt](../Using%20the%20Terminal.md) in `D:\Projects`.

```bat
cd /d "D:\Projects" && git rev-parse --show-toplevel
```

**“Not a git repository” is expected** after changing folders. If the path is missing, correct it first. If a path prints, choose a parent outside that repo to avoid nesting.

## 2. Clone once

Copy **GitHub → Code → HTTPS**. Replace the URL and choose a new or empty folder. Private repos require read access.

```bat
git clone https://github.com/OWNER/REPO.git "My Project"
```

Omit `"My Project"` to use the repo name instead. Adjust the next path to match. If cloning fails, inspect the destination before retrying.

## 3. Verify the copy

```bat
cd "My Project" && git remote get-url origin && git status -sb
```

Check the URL and branch. An empty repo has no commits yet. For a website, [install dependencies](../Basic%20Website/Install%20Dependencies.md) in the app folder.

<details>
<summary>GitHub Desktop or ZIP</summary>

- **Desktop** — **File → Clone repository → URL**. Paste the URL. Check **Local path** includes the new folder exactly once. Click **Clone**.
- **Code → Download ZIP** — just the files, without Git history or a remote connection.

</details>

[Git clone](https://git-scm.com/docs/git-clone) · [GitHub Desktop cloning](https://docs.github.com/en/desktop/adding-and-cloning-repositories/cloning-a-repository-from-github-to-github-desktop)
