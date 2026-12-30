# Install a Unity package

[Handbook](../README.md) / Unity Project

Open the target project in its matching Editor. Use the Editor’s Package Manager to add a feature to this project. For platform support such as **Web Build Support**, use [Unity Hub’s Editor modules](Create%20a%20WebGL%20Build.md) instead.

## Choose the source

Open **Window → Package Management → Package Manager** in Unity 6. Start with **In Project** and search by name. If the package is already installed at a compatible version, you’re done.

| Where the package comes from | Choose |
| --- | --- |
| A Unity feature such as Cinemachine | **Unity Registry** |
| A configured third-party registry | **My Registries** |
| An Asset Store purchase | **My Assets**, then download and import the required assets |
| An external package supplied by a trusted maintainer | Use the **+** menu and the maintainer’s instructions for a Git URL or local package. Prefer a pinned release for shared work. |

## Install from Unity Registry

1. With internet access, select **Unity Registry** and search for the display name, for example `Cinemachine`.
2. Select the package. Read the description and check compatibility with your Editor. Prefer the recommended compatible version for new work. Match the required version for an existing project or tutorial. A major update may change how scripts work.
3. Click **Install**. Wait for dependencies, imports and script compilation to finish. Import optional samples only if you want the example content.

**Verify** under **In Project** that the name and version match. Check the Console for new errors and test the feature. If a package is missing, clear search filters and check the selected source, network and Editor compatibility.

For a Git project, review changes to `Packages/manifest.json` and `Packages/packages-lock.json`. Commit applicable changes together so other contributors can restore the same packages. Check for machine-specific local paths before sharing.

[Package Manager](https://docs.unity3d.com/6000.4/Documentation/Manual/upm-ui.html) · [Registry installation](https://docs.unity3d.com/6000.3/Documentation/Manual/upm-ui-install.html)
