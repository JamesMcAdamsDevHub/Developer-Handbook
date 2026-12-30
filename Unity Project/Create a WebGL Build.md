# Create a WebGL build

[Handbook](../README.md) / Unity Project

Unity 6 calls the browser target **Web**. Start in the Editor with the project open. Save the startup scene under `Assets` with **File → Save**. Resolve Console compilation errors before building.

## 1. Select the Web target

Open **File → Build Profiles**. Reuse an existing **Web** profile if available. Otherwise choose **Add Build Profile → Web** in the Platform Browser, then **Add Build Profile**. Select the profile and click **Switch Profile** if it’s not already active. Allow time for assets to reimport.

If Web support is missing, use **Install with Unity Hub** or open **Hub → Installs** and find the **same Editor version** used by this project. Choose **Add modules** from its management menu and install **Web Build Support**. Reopen the Editor and select Web again. Other installed Editor versions have their own modules.

## 2. Choose the scenes

Use the shared **Scene List** in Build Profiles if all targets launch the same scenes. In versions that show **Add Settings → Scene List** on a custom profile, add that override only if this build needs a different list. If your profile already has its own list, edit that one.

Drag scenes from the Project window or use **Add Open Scenes**. Check the scenes to include and move the starting scene to the first enabled position. Confirm there are no unintended test scenes ahead of it.

## 3. Choose the output

| Goal | Setting |
| --- | --- |
| Play locally in a browser | **Build And Run** builds and starts a local server. Best for a first test. |
| Generate files for a host | **Build** writes the output for you to serve later. |
| Debug or profile a problem | Enable **Development Build** for extra diagnostics. Clear it for a release build. |

Choose a dedicated empty folder such as `Builds\Web` under the Unity project root, outside `Assets`. Use a different folder if you need to preserve a previous build. The standard Unity ignore template excludes `Builds/`.

**Verify** that the output includes `index.html` and a `Build` folder. Open the local server URL and check the opening scene, input and browser console. If you chose **Build** only, serve the output over HTTP or use **Build And Run** to preview. Double-clicking `index.html` can fail because of browser restrictions.

A local build doesn’t put the game online. For hosting, upload the complete output together and check that the server supports the build’s compression settings.

[Web build settings](https://docs.unity.com/en-us/engine/6000.3/manual/platform-specific/webgl/building-distribution/web-build-settings) · [Unity 6.2 scene list](https://docs.unity3d.com/6000.2/Documentation/Manual/build-profile-scene-list.html) · [Unity 6.4 scene list](https://docs.unity3d.com/6000.4/Documentation/Manual/build-profile-scene-list.html) · [Build output](https://docs.unity3d.com/6000.3/Documentation/Manual/webgl-building.html)
