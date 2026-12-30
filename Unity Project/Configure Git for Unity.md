# Configure Git for Unity

Use a new Unity 6.3 project with no Git repository or `.gitignore` yet. Install Git and configure your Git author name and email.

1. In **Edit → Project Settings → Version Control**, set **Mode** to **Visible meta files**.
2. In **Edit → Project Settings → Editor → Asset Serialization**, set **Mode** to **Force Text**. Save the project with **File → Save Project**.
3. Open PowerShell in the project root (the folder containing `Assets`, `Packages`, and `ProjectSettings`). Initialize Git and download GitHub's Unity ignore rules.

```powershell
git init -b main
Invoke-WebRequest -UseBasicParsing -Uri 'https://raw.githubusercontent.com/github/gitignore/main/Unity.gitignore' -OutFile .gitignore
git check-ignore -v Library/ Temp/
```

4. Confirm both generated folders match ignore rules. Stage the project sources, including their `.meta` files, and make the first commit.

```sh
git add -- .gitignore Assets Packages ProjectSettings
git commit -m "Track Unity project files"
git ls-files -- "Assets/*.meta"
```

**Verify** · The last command lists tracked metadata for your assets.

[Unity version control settings](https://docs.unity3d.com/6000.3/Documentation/Manual/class-VersionControlSettings.html) · [Unity serialization settings](https://docs.unity3d.com/6000.3/Documentation/Manual/class-EditorManager.html) · [GitHub Unity ignore rules](https://github.com/github/gitignore/blob/main/Unity.gitignore)
