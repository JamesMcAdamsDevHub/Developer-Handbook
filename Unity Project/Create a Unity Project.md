# Create or open a Unity project

[Handbook](../README.md) · Use Unity Hub with an active license and an installed Editor.

## Existing project

1. [Clone the repo](../GitHub%20Basics/Clone%20a%20Repository.md) if you need a local copy.
2. Check `m_EditorVersion` in `ProjectSettings/ProjectVersion.txt`. Use the matching Editor to avoid an accidental upgrade.
3. **Hub → Projects → Add** → select the folder containing `Assets`, `Packages` and `ProjectSettings`. Already listed? Open it directly.

## New project

1. **Hub → Projects → New project**.
2. Choose the team’s Editor version or a supported LTS release for new work.
3. Select **Universal 2D** for sprites or **Universal 3D** for 3D scenes.
4. Enter a name. For **Location**, pick the **parent**. `D:\Games` plus `Orbit` creates `D:\Games\Orbit`.
5. Leave source control unset for local work or [manual Git setup](Configure%20Git%20for%20Unity.md). If Hub creates a remote, check its visibility.
6. Click **Create project** and wait for imports.

**Check** the Console for errors. Press **Play** to test, then again to stop.

**Next** — For a new local project, [configure Git and save the first commit](Configure%20Git%20for%20Unity.md) before editing scenes. Open `D:\Games\Orbit`, the folder with `Assets`, `Packages` and `ProjectSettings`.

[Unity Hub project creation](https://docs.unity.com/en-us/hub/project-create) · [Unity releases](https://unity.com/releases)
