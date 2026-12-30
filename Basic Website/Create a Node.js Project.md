# Create a Node.js Project

Install Node.js LTS with npm. Open a terminal in the parent folder. Use `my-node-project` as written or replace it with a new lowercase package name.

```sh
mkdir my-node-project
cd my-node-project
npm init -y
npm pkg set type=module
npm pkg set private=true --json
npm pkg get name type private
```

**Recommended** · Use ES modules (`import` / `export`) and mark a personal project private to prevent accidental npm publication.

**Verify** · The last command prints the package name, `"type": "module"`, and the boolean `"private": true` from `package.json`.

[npm init](https://docs.npmjs.com/cli/v11/commands/npm-init) · [npm pkg](https://docs.npmjs.com/cli/v11/commands/npm-pkg)
