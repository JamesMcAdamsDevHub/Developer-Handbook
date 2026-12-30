# Developer Handbook

[Windows terminal basics](Using%20the%20Terminal.md) · Use **Command Prompt** unless labeled otherwise. Replace example names and paths. Copy one block at a time. Stop on unexpected errors.

**First time here?** [Check your tools](Using%20the%20Terminal.md#first-time-setup) → [open the right folder](Using%20the%20Terminal.md#1-pick-the-folder).

## GitHub

| I have… | Start here |
| --- | --- |
| Edits in a connected repo | [Commit and push](GitHub%20Basics/Commit%20and%20Push%20Changes.md) |
| Local files only | [Publish an existing folder](GitHub%20Basics/Publish%20an%20Existing%20Folder.md) |
| Local files **and** a GitHub repo, even an empty one | [Connect to an existing remote](GitHub%20Basics/Connect%20to%20an%20Existing%20Remote.md) |
| A GitHub repo only | [Clone a local copy](GitHub%20Basics/Clone%20a%20Repository.md) |
| No files or repo yet | [Start from scratch](GitHub%20Basics/Create%20and%20Publish%20a%20Repository.md) |
| A project I want to show or share | [Choose a license](GitHub%20Basics/Choose%20a%20License.md) |
| A change to develop separately | [Create and merge a branch](GitHub%20Basics/Create%20and%20Merge%20a%20Branch.md) |
| An embedded repository warning | [Undo a nested clone](GitHub%20Basics/Fix%20an%20Embedded%20Repository.md) |

**Unsure which repo you’re in?** Run this in your project folder. Check the root, branch and remote URL before uploading.

```bat
git rev-parse --show-toplevel
git status -sb
git remote -v
```

**“Not a git repository”** — start with the local files row that applies. No remote output means none is configured.

## Web development

- **New project** — [Next.js website](Basic%20Website/Create%20a%20Next.js%20Project.md) or [Node.js script or backend](Basic%20Website/Create%20a%20Node.js%20Project.md). Pick one.
- **Existing project** — [Install dependencies](Basic%20Website/Install%20Dependencies.md) → [Run and build](Basic%20Website/Run%20and%20Build%20a%20Project.md)
- **Optional Next.js features** — [TypeScript](Basic%20Website/Add%20TypeScript.md) · [Tailwind CSS](Basic%20Website/Add%20Tailwind%20CSS.md)

**Missing `package.json`?** [Find the app folder](Basic%20Website/Run%20and%20Build%20a%20Project.md#1-check-available-scripts).

## Unity

1. [Create or open a project](Unity%20Project/Create%20a%20Unity%20Project.md)
2. [Configure Git for Unity](Unity%20Project/Configure%20Git%20for%20Unity.md)
3. [Install a package](Unity%20Project/Install%20a%20Unity%20Package.md) if needed
4. [Build for the browser](Unity%20Project/Create%20a%20WebGL%20Build.md)
