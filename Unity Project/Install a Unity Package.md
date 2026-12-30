# Install a Unity package

[Handbook](../README.md) · Open the target project in Unity 6.

## 1. Install from Unity Registry

1. **Window → Package Management → Package Manager**.
2. Search **In Project** first. Already have the right version? Stop here.
3. Select **Unity Registry**. Search by name, e.g. `Cinemachine`.
4. Choose the version required by your project or the recommended compatible release.
5. Click **Install**. Wait for compilation. Import samples only if you need examples.

## 2. Verify

Check the version under **In Project** and look for Console errors. For Git, review changes to `Packages/manifest.json` and `Packages/packages-lock.json` together.

<details>
<summary>Change or remove a registry package</summary>

Select the package under **In Project**. Check dependencies first.

- [Switch versions](https://docs.unity3d.com/6000.4/Documentation/Manual/upm-ui-update.html) — **Version History** → find the version → **Update**.
- [Remove a direct dependency](https://docs.unity3d.com/6000.4/Documentation/Manual/upm-ui-remove.html) — **Remove** → confirm if prompted.

Wait for compilation and check the Console again.

</details>

### Other sources

| Need | Choose |
| --- | --- |
| Asset Store purchase | **My Assets** → download and import |
| Configured third-party registry | **My Registries** |
| Trusted Git URL or local package | **+** → matching install option |
| Web Build Support | [Unity Hub modules](Create%20a%20WebGL%20Build.md) |

[Package Manager](https://docs.unity3d.com/6000.4/Documentation/Manual/upm-ui.html) · [Registry installation](https://docs.unity3d.com/6000.3/Documentation/Manual/upm-ui-install.html)
