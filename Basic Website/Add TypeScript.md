# Add TypeScript to Next.js

[Handbook](../README.md) · Open [Command Prompt](../Using%20the%20Terminal.md) in your app folder. Replace the path. Already have working `.tsx` pages and `tsconfig.json`? Skip setup.

```bat
cd /d "D:\Projects\my-site" && dir package.json
```

## 1. Rename one file

Stop the dev server. Rename in place using your editor.

| File contains | Example |
| --- | --- |
| JSX | `app/page.jsx` → `app/page.tsx` |
| Plain code | `lib/format.js` → `lib/format.ts` |

## 2. Start Next.js

```bat
npm run dev
```

Open the changed page. Check for `tsconfig.json`, then press **Ctrl+C**.

<details>
<summary>Missing TypeScript packages or existing jsconfig.json?</summary>

If Next.js couldn’t install the required packages, install them and retry.

```bat
npm install --save-dev typescript @types/react @types/node
```

If using `jsconfig.json`, transfer `compilerOptions.paths` and any required base path to `tsconfig.json`. Check imports before removing the old config.

</details>

## 3. Check types

```bat
npm run build
```

Fix reported errors. If the build skips type checks, run the project’s type-check script or `npx tsc --noEmit` with TypeScript installed. Leave generated `next-env.d.ts` ignored.

<details>
<summary>Quick editor check</summary>

In the renamed file, temporarily enter `const count: number = "one"`. Expect a type error. Change `"one"` to `1` to clear the type mismatch, then remove the test line.

</details>

[Next.js TypeScript setup](https://nextjs.org/docs/app/api-reference/config/typescript)
