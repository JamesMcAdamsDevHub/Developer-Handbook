# Install dependencies

[Handbook](../README.md) · Open [Command Prompt](../Using%20the%20Terminal.md) in your app folder. Replace the path. Use these commands for trusted npm projects. Follow the project README for pnpm, Yarn or Bun.

```bat
cd /d "D:\Projects\my-site" && dir package.json
```

## 1. Restore a project

Choose **one**, then verify in step 3. For a new package, skip to step 2.

**Matching package-lock.json** — best for a fresh clone. Replaces `node_modules` with locked versions.

```bat
npm ci
```

**No lockfile or an intentional update** — resolves dependencies and can change the lockfile.

```bat
npm install
```

If `npm ci` reports a mismatch, check the branch and project settings before updating the lockfile.

## 2. Add a package

Replace `PACKAGE_NAME`. Choose **one**.

**Runtime library** — imported by your app.

```bat
npm install PACKAGE_NAME
```

**Development tool** — used for builds, linting or tests.

```bat
npm install --save-dev PACKAGE_NAME
```

For a specific version, use `PACKAGE_NAME@1.2.3`. Add `--save-exact` to pin it.

## 3. Verify

```bat
npm ls --depth=0
```

**Check** for the expected packages and versions. Review `npm warn` messages even if installation finished. For `npm error`, resolve the reported problem before continuing.

[Run the project](Run%20and%20Build%20a%20Project.md). Commit intentional changes to `package.json` and `package-lock.json` together. Ignore `node_modules/`.

[npm install](https://docs.npmjs.com/cli/v11/commands/npm-install) · [npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci)
