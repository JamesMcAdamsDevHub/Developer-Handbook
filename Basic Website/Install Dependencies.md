# Install dependencies

[Handbook](../README.md) / Basic Website

In [Command Prompt](../Using%20the%20Terminal.md), open the app folder containing `package.json`. In a workspace, follow the repo’s setup instructions, often from the root containing the shared lockfile. Run `dir` to check. If you have just created an app and the generator already installed packages, you can usually skip this page.

## Check the package manager

Look at the README, the `packageManager` field in `package.json` and the lockfile. `package-lock.json` points to npm, `pnpm-lock.yaml` to pnpm, `yarn.lock` to Yarn and `bun.lock` to Bun. If they disagree, check the project instructions before generating another lockfile. The examples below use **npm** with a compatible Node.js version.

## Restore an existing project

Choose one command. Install only from projects and packages you trust because install scripts can run code.

| Situation | Command | What happens |
| --- | --- | --- |
| Fresh clone or a clean rebuild with a matching npm lockfile | `npm ci` | Replaces `node_modules` and installs locked versions. Leaves the manifest and lockfile unchanged. |
| No npm lockfile, or you intend to update it to match `package.json` | `npm install` | Resolves dependencies and normally creates or updates `package-lock.json`. Review any changes. |

If `npm ci` reports a mismatch, check the branch, npm version and project settings. For an intentional dependency change, use `npm install` and review the lockfile. Avoid deleting the lockfile just to bypass an error.

## Add a new package

Replace `PACKAGE_NAME` with a verified package name. Run just the command matching its use.

- **Application dependency** — `npm install PACKAGE_NAME` for a library the running app imports.
- **Development dependency** — `npm install --save-dev PACKAGE_NAME` for tooling such as a test runner. Make sure your build environment installs development dependencies if it uses them.
- **Specific version** — append a version, for example `npm install PACKAGE_NAME@1.2.3`. Add `--save-exact` to save that exact version instead of a compatible range.

**Verify** with `npm ls --depth=0` and [run the app or its tests](Run%20and%20Build%20a%20Project.md). In Git, inspect `git status --short`. For an npm app, commit intentional changes to `package.json` and `package-lock.json` together. Ignore `node_modules/` since it can be recreated.

[npm install](https://docs.npmjs.com/cli/v11/commands/npm-install) · [npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci)
