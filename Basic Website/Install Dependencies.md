# Install Dependencies

With Node.js and npm installed, run commands in the folder containing `package.json`.

**Restore existing dependencies** · With a matching `package-lock.json`, use a clean install. This replaces `node_modules` and preserves the locked versions.

```sh
npm ci
```
**Without a lockfile** · Resolve the manifest and write `package-lock.json`.

```sh
npm install
```
**Add one package** · Replace `PACKAGE_NAME` with the npm package name. Choose the command for the type of dependency you need.

```sh
npm install PACKAGE_NAME
```
For a development tool, use this instead.
```sh
npm install --save-dev PACKAGE_NAME
```

**Verify** · Confirm the package and version appear in `package-lock.json`. [npm install](https://docs.npmjs.com/cli/v11/commands/npm-install) · [npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci)
