# Configure Git for Unity

[Handbook](../README.md) · Start in the folder with **Assets**, **Packages** and **ProjectSettings**.

## 1. Check Unity and Git

In **Edit → Project Settings**, check these common Unity 6 defaults. Keep existing team settings unless changing them intentionally.

| Setting | Recommended | Why |
| --- | --- | --- |
| Version Control → Mode | Visible Meta Files | Preserve asset references |
| Editor → Asset Serialization | Force Text | Make scenes and prefabs easier to compare |

In [Command Prompt](../Using%20the%20Terminal.md), check the root.

```bat
git rev-parse --show-toplevel
```

- **This folder** — skip initialization.
- **Parent folder** — confirm the project belongs in that repo. Avoid nesting.
- **No repo** — initialize an independent project here.

```bat
git init -b main
```

## 2. Ignore generated files

Save [Unity’s ignore template](https://raw.githubusercontent.com/github/gitignore/main/Unity.gitignore) as `.gitignore` in the Unity root. **Already have one?** Merge missing rules, preserving your entries.

<details>
<summary>PowerShell alternative — download only if missing</summary>

```powershell
if (Test-Path -LiteralPath '.gitignore') {
    Write-Host 'Existing .gitignore found. Review before merging rules.'
} else {
    Invoke-WebRequest -UseBasicParsing -Uri 'https://raw.githubusercontent.com/github/gitignore/main/Unity.gitignore' -OutFile '.gitignore'
}
```

</details>

Check for matching rules and no tracked cache or build files.

```bat
git check-ignore -v Library/ Temp/ Builds/
git ls-files -- Library Temp Builds
```

If the second command lists files, review them first. Ignore rules don’t untrack existing files.

## 3. Review the first commit

```bat
git add -- .gitignore Assets Packages ProjectSettings
git diff --cached --stat
git ls-files -- "Assets/*.meta"
```

Check asset metadata, package files and settings. Review large files and third-party assets before sharing.

```bat
git commit -m "Track Unity project files"
```

[Publish this folder](../GitHub%20Basics/Publish%20an%20Existing%20Folder.md) or [push existing commits](../GitHub%20Basics/Commit%20and%20Push%20Changes.md#4-upload-when-ready).

[Version control settings](https://docs.unity3d.com/6000.3/Documentation/Manual/class-VersionControlSettings.html) · [Serialization settings](https://docs.unity3d.com/6000.3/Documentation/Manual/class-EditorManager.html)
