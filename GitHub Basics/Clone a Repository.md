# Clone a repository

[Handbook](../README.md) / GitHub Basics

Clone when a repository exists on GitHub and you want **a separate working copy with history**. To upload files you already have, [connect your folder](Connect%20to%20an%20Existing%20Remote.md). To update an existing clone, use **Fetch origin** in Desktop or `git fetch origin` to see remote changes.

## Choose a location

Start in the [parent folder](../Using%20the%20Terminal.md) that should contain the copy. If the goal is `D:\Projects\My Project`, start in `D:\Projects`. Run `git rev-parse --show-toplevel` there. A “not a git repository” message is expected outside other projects. If a root prints, choose another parent to avoid [nesting repos](Fix%20an%20Embedded%20Repository.md).

On GitHub, select **Code → HTTPS** and copy the URL. HTTPS is convenient for a first setup. Choose **SSH** if you already have a key configured. Private repos require read access. If you only need the files once, **Download ZIP** skips Git history and the remote link.

## Command Prompt

With Git installed, replace the URL. Choose one command.

- **Use the repository name** for the new folder by running `git clone https://github.com/OWNER/REPO.git`. Enter it with `cd REPO`, replacing `REPO` with the actual name.
- **Pick a local folder name** by supplying it after the URL. It can differ from GitHub’s name. Choose a new or empty folder.

```bat
git clone https://github.com/OWNER/REPO.git "My Project"
```

After the second option succeeds, run `cd "My Project"`. If Git says the destination already exists and has files, stop and inspect it. Choose a different folder for a separate copy.

```bat
git rev-parse --show-toplevel
git remote get-url origin
git status --short --branch
```

**Verify** that the root and URL are what you chose. A normal clone sets up `origin` and tracks the remote’s default branch. An empty repository has no commits to check out yet.

## GitHub Desktop alternative

Select **File → Clone repository → URL**. Paste the URL, check that **Local path** shows the full destination including the new folder exactly once, then click **Clone**. Check **Repository → Show in Explorer** to confirm the location.

[Git clone](https://git-scm.com/docs/git-clone) · [GitHub Desktop cloning](https://docs.github.com/en/desktop/adding-and-cloning-repositories/cloning-a-repository-from-github-to-github-desktop)
