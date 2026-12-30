# Create a Node.js project

[Handbook](../README.md) / Basic Website

Use this for a script, command-line tool or backend package. For a website with pages and routing, [create a Next.js app](Create%20a%20Next.js%20Project.md) directly. If `package.json` already exists, [install dependencies](Install%20Dependencies.md) instead of initializing again.

## Choose a folder

Install [Node.js](https://nodejs.org/en/download) with npm. An LTS release is a good starting point for a new project. For existing code, follow its version requirements. In [Command Prompt](../Using%20the%20Terminal.md), check `node --version` and `npm --version`.

- **New folder** — Start in the parent, for example `D:\Projects`. Replace `my-node-project` with an unused lowercase name. If the folder already exists, check its contents first.
- **Existing folder without a package** — Open it directly and skip the next block.

```bat
mkdir my-node-project
cd my-node-project
```

## Create the package

Run `npm init` to choose the name, entry point and other settings interactively. For a quick start use `npm init -y` instead, then review the defaults in `package.json`. This creates the package description. It doesn’t create an app or start a server.

| Optional choice | When to use it |
| --- | --- |
| `npm pkg set type=module` | Use ES module syntax such as `import` and `export` in `.js` files. A good choice for new code. |
| `npm pkg set type=commonjs` | Use `require` and `module.exports` for a CommonJS project. Pick one module style for the package. |
| `npm pkg set private=true --json` | Block accidental publication to the npm registry for an app or personal tool. Skip for a package you plan to publish. This setting has **no effect on GitHub visibility**. |

If a new package reports a module format mismatch, compare the `type` field with your code. For example, `npm init -y` can create a CommonJS package, while a Next.js layout uses `import` and `export`. For a new package written entirely as ES modules, choose `type=module`. In an existing project, check the other scripts before changing the package-wide setting.

## Run a first script

Create `index.js` alongside `package.json`, or use another unused filename and adjust the command. Put this line in the file.

```js
console.log("Hello from Node");
```

```bat
npm pkg get name type private
node index.js
```

**Verify** the package settings and the printed greeting. A missing optional property is fine. To run with `npm start`, optionally add a start script with `npm pkg set "scripts.start=node index.js"` if one doesn’t exist.

[npm init](https://docs.npmjs.com/cli/v11/commands/npm-init) · [Package settings](https://docs.npmjs.com/cli/v11/configuring-npm/package-json) · [Node.js modules](https://nodejs.org/api/packages.html)
