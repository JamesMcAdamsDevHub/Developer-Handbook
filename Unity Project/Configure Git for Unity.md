# Configure Git for Unity

[Handbook](../README.md) / Unity Project

The goal is to track assets, metadata, packages and project settings while leaving out files Unity can regenerate. Use this before the first commit, or use the checks to audit an existing setup.

## 1. Check the project

In the Editor, open **Edit → Project Settings**. For a typical Git project, check **Version Control → Mode → Visible Meta Files** and **Editor → Asset Serialization → Mode → Force Text**. These are common Unity 6 defaults. Metadata preserves references to assets. Text serialization makes scene and prefab changes easier to compare. Keep a shared project’s conventions unless a change is intentional, since switching formats can produce large diffs.

Save your work. Open [Command Prompt](../Using%20the%20Terminal.md) in the Unity root containing `Assets`, `Packages` and `ProjectSettings`. Run `git rev-parse --show-toplevel`.

- **Same folder** — Git is ready. Check `git remote -v` for a connection created by Hub or a previous clone.
- **No Git repository** — For an independent project run `git init -b main` here. Check your [Git identity](../Using%20the%20Terminal.md#git-setup-only-as-needed).
- **A parent folder** — Check whether this is an intentional multi-project repository. If so, keep using it and put Unity-specific ignore rules in the Unity folder. Otherwise resolve the location before initializing another repo.

## 2. Ignore generated files

Use `dir /a` to check for `.gitignore`. If one exists, compare it with [GitHub’s Unity template](https://github.com/github/gitignore/blob/main/Unity.gitignore) and merge only the rules you need. Keep the project’s existing entries.

For a new file, save the [raw template](https://raw.githubusercontent.com/github/gitignore/main/Unity.gitignore) as `.gitignore` in the Unity root, without a `.txt` extension. Alternatively, open **PowerShell** there and run this guarded download.

```powershell
if (Test-Path -LiteralPath '.gitignore') {
    Write-Host 'Existing .gitignore found. Review it before merging rules.'
} else {
    Invoke-WebRequest -UseBasicParsing -Uri 'https://raw.githubusercontent.com/github/gitignore/main/Unity.gitignore' -OutFile '.gitignore'
}
```

Check the result in either terminal.

```bat
git check-ignore -v Library/ Temp/ Builds/
git ls-files -- Library Temp Builds
git status --short
```

Expect matching rules in the first output and no tracked generated files in the second. Ignore rules don’t untrack existing files. If the second command lists files, review those paths separately before changing what the repo tracks.

## 3. Review and commit

For an initial commit, include the project sources and their `.meta` files. For an existing project, stage only the changes you intend to share. Review third-party asset permissions and large binaries before uploading to a public repo.

```bat
git add -- .gitignore Assets Packages ProjectSettings
git diff --cached --stat
git ls-files -- "Assets/*.meta"
```

**Verify** that assets with metadata have their matching `.meta` files, that package manifests and project settings are included, and that caches and build output are absent. Check the staged diff for unrelated edits. When ready, run `git commit -m "Track Unity project files"`. Commit any additional project-specific source files intentionally.

Next, [publish this folder](../GitHub%20Basics/Publish%20an%20Existing%20Folder.md) or [push to an existing connection](../GitHub%20Basics/Commit%20and%20Push%20Changes.md#4-upload-when-ready).

[Version control settings](https://docs.unity3d.com/6000.3/Documentation/Manual/class-VersionControlSettings.html) · [Serialization settings](https://docs.unity3d.com/6000.3/Documentation/Manual/class-EditorManager.html)
