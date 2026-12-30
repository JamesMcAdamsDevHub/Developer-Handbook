# Developer Handbook

Windows quick references for GitHub, web development and Unity. **Pick the row that matches what you have.** These are separate tasks. You can skip steps you’ve already completed.

## GitHub Basics

| What do you have? | Where to start |
| --- | --- |
| An existing folder or local Git repo, nothing on GitHub yet | [Publish an existing folder](GitHub%20Basics/Publish%20an%20Existing%20Folder.md) |
| Local files **and** a GitHub repo, even if GitHub only has a README | [Connect to an existing remote](GitHub%20Basics/Connect%20to%20an%20Existing%20Remote.md) |
| A new idea, no folder and no repo | [Create a repository from scratch](GitHub%20Basics/Create%20and%20Publish%20a%20Repository.md) |
| A repo on GitHub and you need a local copy | [Clone a repository](GitHub%20Basics/Clone%20a%20Repository.md) |
| A connected repo with edits to upload | [Commit and push changes](GitHub%20Basics/Commit%20and%20Push%20Changes.md) |
| A change you want to develop separately or submit for review | [Create and merge a branch](GitHub%20Basics/Create%20and%20Merge%20a%20Branch.md) |
| A warning about an embedded Git repository | [Check and unstage a nested clone](GitHub%20Basics/Fix%20an%20Embedded%20Repository.md) |

**Already in your project?** Run `git rev-parse --show-toplevel` to check which folder Git considers the root. If it matches, `git remote -v` shows any linked repositories. Cloning creates a separate copy. Use it only when you want another folder.

## Where do I run a command?

[Windows terminal basics](Using%20the%20Terminal.md) covers Command Prompt, PowerShell, paths with spaces and Git setup. In brief, **start in the parent folder when creating a new folder**. **Start in the project itself when working on existing files**. Skip `cd` if you’re already there.

## Basic Website

| Goal | Guide |
| --- | --- |
| Start a website with routing and a development server | [Create a Next.js project](Basic%20Website/Create%20a%20Next.js%20Project.md) |
| Start a script, tool or backend package | [Create a Node.js project](Basic%20Website/Create%20a%20Node.js%20Project.md) |
| Work on a downloaded npm project or add a package | [Install dependencies](Basic%20Website/Install%20Dependencies.md) |
| Preview a site or test a production build | [Run and build a project](Basic%20Website/Run%20and%20Build%20a%20Project.md) |
| Add types to an existing JavaScript Next.js app | [Add TypeScript](Basic%20Website/Add%20TypeScript.md) |
| Add utility classes to a Next.js App Router project | [Add Tailwind CSS](Basic%20Website/Add%20Tailwind%20CSS.md) |

Next.js sets up its own Node.js package. Skip the separate Node.js project guide. Check your starter before adding TypeScript or Tailwind, since it may already include both.

## Unity Project

- [Create a Unity project](Unity%20Project/Create%20a%20Unity%20Project.md) or open an existing one with the right Editor.
- [Configure Git for Unity](Unity%20Project/Configure%20Git%20for%20Unity.md) before staging assets.
- [Install a Unity package](Unity%20Project/Install%20a%20Unity%20Package.md) when you need a feature.
- [Create a WebGL build](Unity%20Project/Create%20a%20WebGL%20Build.md) to test in a browser.
