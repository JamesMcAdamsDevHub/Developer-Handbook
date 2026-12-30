# Create a WebGL Build

Open a Unity 6.3 project and the scene you want to launch. Save it under `Assets` with **File → Save**.

1. Open **File → Build Profiles → Add Build Profile**. In **Platform Browser**, select **Web**.
2. If the Web module is missing, click **Install with Unity Hub**, install **Web Build Support** for the same Editor version, then restart the Editor and repeat step 1.
3. Click **Add Build Profile**, select the new Web profile, then click **Switch Profile**. Wait for the **Active** badge.
4. In the profile, choose **Add Settings → Scene List**. Click **Add Open Scenes** if your scene is missing. Check it and drag it to the top so it launches first.
5. For a release build, clear **Development Build**. Use the default **Auto Graphics API** setting for WebGL 2.
6. Click **Build And Run**. Choose an empty output folder such as `Builds/Web` under the project root.

**Verify** · Unity opens a local server in your browser. Confirm the first scene loads and the output folder contains `index.html` and `Build/`.

[Unity Web build settings](https://docs.unity.com/en-us/engine/6000.3/manual/platform-specific/webgl/building-distribution/web-build-settings) · [Scene list](https://docs.unity3d.com/6000.3/Documentation/Manual/build-profile-scene-list.html) · [Web build output](https://docs.unity3d.com/6000.3/Documentation/Manual/webgl-building.html)
