# Create a Node.js project

[Handbook](../README.md) · For scripts or backends. Building a [Next.js site](Create%20a%20Next.js%20Project.md)? Skip this guide.

## 1. Open the project folder

With [Node.js LTS](https://nodejs.org/en/download) installed, start [Command Prompt](../Using%20the%20Terminal.md) in the **parent folder**. Skip this block if your folder already exists and you’re inside it.

```bat
mkdir my-node-project && cd my-node-project
```

## 2. Create package.json

Already have `package.json`? [Install dependencies](Install%20Dependencies.md) instead. Otherwise use defaults below or omit `-y` for prompts.

```bat
npm init -y
```

<details>
<summary>Optional — enable ES modules or prevent accidental npm publication</summary>

For new code using `import` and `export`, use ES modules. Keep CommonJS for `require`.

```bat
npm pkg set type=module
```

For an app you won’t publish to npm, block npm publication. **GitHub visibility is separate.**

```bat
npm pkg set private=true --json
```

</details>

## 3. Test a script

Create `index.js` beside `package.json`. Paste into the **file**.

```js
console.log("Hello from Node");
```

Back in the **terminal**, run the script.

```bat
node index.js
```

**Check** for `Hello from Node`.

[npm init](https://docs.npmjs.com/cli/v11/commands/npm-init) · [Package settings](https://docs.npmjs.com/cli/v11/configuring-npm/package-json) · [Node.js modules](https://nodejs.org/api/packages.html)
