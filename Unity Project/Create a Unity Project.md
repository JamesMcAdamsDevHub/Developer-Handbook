# Create or open a Unity project

[Handbook](../README.md) / Unity Project

Use Unity Hub with an active license and an installed Editor. These examples use Unity 6. Menu labels can vary between releases. You don’t need a particular minor version for every project.

## Already have project files?

Find the folder containing `Assets`, `Packages` and `ProjectSettings`. If the project is on GitHub only, [clone it](../GitHub%20Basics/Clone%20a%20Repository.md) first. In Hub, open **Projects → Add** and choose the option to add a project from disk. Select that folder. If Hub already lists the project, open it from the list.

Check `ProjectSettings/ProjectVersion.txt` for `m_EditorVersion`. Use the matching Editor when possible, especially on a team. Install it through Hub if needed. Opening with a newer version can upgrade project files. Back up or commit before an intentional upgrade.

## Starting from scratch?

1. Open **Projects → New project**. Pick an installed Editor that supports your target platform and packages. An LTS release is a good default for longer projects. Use a course or team’s specified version when matching their setup.
2. Choose a template. **Universal 2D** suits sprites and 2D lighting. **Universal 3D** suits 3D scenes using the Universal Render Pipeline. Pick a matching render pipeline if you already have assets or shaders that depend on one. Download the template if prompted.
3. Enter the project name and choose a **parent** under **Location**. For example, `D:\Games` plus `Orbit` creates `D:\Games\Orbit`. Check the final path. Avoid nesting it in an unrelated Git repo.
4. Choose source control if offered. Leave the provider unset for a local start or if you plan to [configure Git yourself](Configure%20Git%20for%20Unity.md). If Hub creates a remote, check the account and visibility before confirming. Use that connection later instead of creating another one.
5. Click **Create project** and let the initial import finish.

**Verify** that the Project window shows **Assets** and the Console has no compilation errors. Press **Play**, then press it again to exit. Save your scene under `Assets` before building.

[Unity Hub project creation](https://docs.unity.com/en-us/hub/project-create) · [Unity releases](https://unity.com/releases)
