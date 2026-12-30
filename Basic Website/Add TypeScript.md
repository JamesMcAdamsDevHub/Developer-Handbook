# Add TypeScript to Next.js

[Handbook](../README.md) / Basic Website

TypeScript catches many mistakes before you run a page. Keep JavaScript if that’s what the project needs. For a new site, select TypeScript [during creation](Create%20a%20Next.js%20Project.md). For an existing Next.js app, you can migrate one file at a time.

## Check the current setup

In [Command Prompt](../Using%20the%20Terminal.md), open the folder containing the app’s `package.json`. [Install dependencies](Install%20Dependencies.md) if needed. Run `npm run` to check for `dev` and `build`. If you already have `tsconfig.json` and working `.tsx` pages, skip setup.

## Convert one file

1. Save or commit current work so you can review the generated changes. Stop any running dev server.
2. In your editor, rename a single component or page. Use `.tsx` for files containing JSX, such as `src/app/page.jsx` → `src/app/page.tsx`. Use `.ts` for code without JSX, such as `lib/format.js` → `lib/format.ts`. Rename the file in place to avoid duplicate routes.
3. Run `npm run dev`. Next.js detects TypeScript and can install missing packages and generate `tsconfig.json` and `next-env.d.ts`. Open the affected route. Stop with **Ctrl+C**.
4. If you had `jsconfig.json`, merge its `compilerOptions.paths` and any required base path into `tsconfig.json`. Check that imports still resolve before removing the old config. Keep existing TypeScript settings you rely on.

## Verify the change

If Next.js reports missing TypeScript packages instead of installing them, run `npm install --save-dev typescript @types/react @types/node` in the app folder and retry. This can happen in an automated build. Commit the resulting manifest and lockfile changes so the build can install them next time.

Run `npm run build` if configured. With standard Next.js settings this checks types. If the build skips type checks, use the project’s type-check script or `npx tsc --noEmit` with TypeScript installed locally. Fix errors before converting more files.

Review the rename, `tsconfig.json`, package and lockfile changes in Git. Next.js regenerates `next-env.d.ts`. Leave it unedited and ignored.

[Next.js TypeScript setup](https://nextjs.org/docs/app/api-reference/config/typescript)
