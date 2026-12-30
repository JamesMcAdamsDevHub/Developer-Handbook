# Configure Git for Unity

[Handbook](../README.md) · For a standalone Unity repo. Replace `D:\Games\Orbit` with your project path.

## 1. Check Unity settings

Check **Edit → Project Settings**. Keep intentional team settings.

| Setting | Recommended | Why |
| --- | --- | --- |
| Version Control → Mode | Visible Meta Files | Preserve asset references |
| Editor → Asset Serialization | Force Text | Make scenes and prefabs easier to compare |

## 2. Open the project folder

In [Command Prompt](../Using%20the%20Terminal.md), use the folder Unity created.

```bat
cd /d "D:\Games\Orbit" && dir
```

**Check** for `Assets`, `Packages` and `ProjectSettings` before continuing.

## 3. Check for a repo

```bat
git rev-parse --show-toplevel
```

- **This folder** — skip `git init`.
- **A parent folder** — stop and check which repo should track this project.
- **“Not a git repository”** — expected for a new project. Run this once.

```bat
git init -b main
```

## 4. Ignore generated files

Download [Unity’s ignore template](https://raw.githubusercontent.com/github/gitignore/main/Unity.gitignore) only if missing.

```bat
if not exist .gitignore curl.exe -fL https://raw.githubusercontent.com/github/gitignore/main/Unity.gitignore -o .gitignore
```

Already have a `.gitignore`? Keep your rules and merge any missing Unity entries.

## 5. Verify

```bat
git status --short
git check-ignore -v Library/ Temp/ Logs/ Builds/ UserSettings/
git ls-files -- Library Temp Logs Builds UserSettings
```

**New project** — expect `?? .gitignore`, `?? Assets/`, `?? Packages/` and `?? ProjectSettings/`. `??` means untracked.

**Check** for one rule per folder and no output from `git ls-files`. Stop if files are tracked. Ignore rules won’t untrack them.

## 6. Review and commit

<details>
<summary>Use GitHub Desktop instead of the commands in step 6</summary>

1. **File → Add local repository** → choose the Unity folder → **Add repository**.
2. Under **Changes**, review the files from step 5, including `.meta` files.
3. Enter a summary → **Commit to main** (or your current branch).

</details>

Include `.meta` files. Check large files and third-party assets before sharing.

```bat
git add -- .gitignore Assets Packages ProjectSettings
git diff --cached --stat
git ls-files -- "Assets/*.meta"
```

Press **Q** to exit a long list. Review everything staged, then commit.

```bat
git commit -m "Track Unity project files"
```

## 7. Publish

**New on GitHub** — [publish this commit](../GitHub%20Basics/Publish%20an%20Existing%20Folder.md#3-publish-once).

**Already on GitHub** — [connect the remote](../GitHub%20Basics/Connect%20to%20an%20Existing%20Remote.md) or [push if connected](../GitHub%20Basics/Commit%20and%20Push%20Changes.md#4-upload-when-ready).

[Version control settings](https://docs.unity3d.com/6000.3/Documentation/Manual/class-VersionControlSettings.html) · [Serialization settings](https://docs.unity3d.com/6000.3/Documentation/Manual/class-EditorManager.html)
