# Run and build a project

[Handbook](../README.md) · Open [Command Prompt](../Using%20the%20Terminal.md) beside **package.json**. [Install dependencies](Install%20Dependencies.md) if needed.

## 1. Check available scripts

```bat
npm run
```

Use only scripts listed by your project. The examples below use standard Next.js scripts. A simple Node.js script may only need `node index.js`.

## 2. Develop locally

```bat
npm run dev
```

Open the printed URL. Save an edit and check the page updates. **Ctrl+C** stops the server.

<details>
<summary>Next.js port already in use?</summary>

Choose another port.

```bat
npm run dev -- --port 3001
```

</details>

## 3. Optional production test

Stop the dev server first.

```bat
npm run build
```

After a successful build, run this if `start` uses `next start`.

```bat
npm start
```

**Check** the printed URL. Rebuild after edits. This runs locally. For a static export, serve the output folder instead.

[npm scripts](https://docs.npmjs.com/cli/v11/commands/npm-run) · [Next.js commands](https://nextjs.org/docs/app/api-reference/cli/next) · [Static exports](https://nextjs.org/docs/app/guides/static-exports)
