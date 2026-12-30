# Add TypeScript

Start in an existing JavaScript Next.js project with npm dependencies installed and the `dev` and `build` scripts in `package.json`.

1. In VS Code **Explorer**, select a JavaScript page, press **F2**, and change its extension to `.tsx` for JSX or `.ts` for plain TypeScript. Keep its basename.
2. From the folder containing `package.json`, start Next.js. It installs missing TypeScript packages and generates `tsconfig.json` and `next-env.d.ts`.

```sh
npm run dev
```

3. Open the renamed page at the local URL and press **Ctrl+C** in the terminal. If you used `jsconfig.json`, move its path aliases and any required base path into `tsconfig.json`, then remove `jsconfig.json`.
4. Run the production build with the default type checks enabled. Fix any reported type errors and rerun.

```sh
npm run build
```

**Verify** · The build completes and `tsconfig.json` exists at the project root.

[Next.js TypeScript setup](https://nextjs.org/docs/app/api-reference/config/typescript)
