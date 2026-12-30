# Create a WebGL build

[Handbook](../README.md) · In Unity 6, save the startup scene under `Assets`. Fix Console errors first.

## 1. Select Web

1. **File → Build Profiles**.
2. Select an existing **Web** profile or choose **Add Build Profile → Web → Add Build Profile**.
3. Click **Switch Profile** if needed. Wait for imports.

<details>
<summary>Web support missing?</summary>

In **Unity Hub → Installs**, find the project’s exact Editor version. Choose **Add modules → Web Build Support**. Reopen Unity and select Web again.

</details>

## 2. Set the startup scene

1. Open **Scene List**. Use the shared list unless Web needs different scenes. For a separate list, use **Add Settings → Scene List** where available.
2. Choose **Add Open Scenes** or drag scenes into the list.
3. Enable the scenes you need. Move the starting scene to the first enabled position.

## 3. Build and test

- **Build And Run** — recommended first test. Starts a local server.
- **Build** — writes files for hosting.
- **Development Build** — enable for debugging, clear for release.

Choose an empty output folder such as `Builds\Web` outside `Assets`. Keep the entire output together.

**Check** that `index.html` and `Build/` were created. With **Build And Run**, confirm the first scene loads and responds in the browser.

<details>
<summary>Blank page or loading error?</summary>

1. Use the server URL from **Build And Run**. Opening `index.html` directly can fail.
2. Open **F12 → Console** and check the first error.
3. **404** — verify the requested file exists at that path. **Compression error on a host** — [match the server settings to the build](https://docs.unity3d.com/6000.4/Documentation/Manual/webgl-deploying.html).

</details>

[Web build settings](https://docs.unity.com/en-us/engine/6000.3/manual/platform-specific/webgl/building-distribution/web-build-settings) · [Unity 6.2 scene list](https://docs.unity3d.com/6000.2/Documentation/Manual/build-profile-scene-list.html) · [Unity 6.4 scene list](https://docs.unity3d.com/6000.4/Documentation/Manual/build-profile-scene-list.html) · [Build output](https://docs.unity3d.com/6000.3/Documentation/Manual/webgl-building.html)
