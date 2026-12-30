# Run and build a project

[Handbook](../README.md) / Basic Website

Open [Command Prompt](../Using%20the%20Terminal.md) in the app folder containing `package.json`. [Install dependencies](Install%20Dependencies.md) if needed. Check the README for required environment variables and keep local credentials out of Git.

## Check which commands exist

Run `npm run` to list the project’s scripts. Read their definitions in `package.json` before running an unfamiliar project. Script names are chosen by the project. Use only the ones it provides.

| Goal | Common npm command | Standard Next.js script |
| --- | --- | --- |
| Edit with live updates | `npm run dev` | `next dev` |
| Check for lint issues if configured | `npm run lint` | Often `eslint` |
| Produce optimized output | `npm run build` | `next build` |
| Serve a completed production build locally | `npm start` | `next start` |

A simple Node.js script may only need `node index.js`. For a project with a `preview` script, check whether its instructions call for `npm run preview` after a build. A missing script is a reason to check the folder and README.

## Work on a Next.js site

Run `npm run dev`. Open the URL printed in the terminal, edit a page and save it. The browser should update. Keep the server running while you work. Use **Ctrl+C** in that terminal to stop it. If the port is busy, use the alternate URL shown or choose one with `npm run dev -- --port 3001`.

## Test a production build when needed

Stop the dev server first. Run `npm run build` and read the first error if it fails. Only after a successful build, run `npm start` if the project uses `next start`. A static export uses a static file server for its output instead.

**Verify** that the expected pages load at the printed address. Rebuild after changes to test new production output. Press **Ctrl+C** to stop. Building locally doesn’t publish the site.

[npm scripts](https://docs.npmjs.com/cli/v11/commands/npm-run) · [Next.js commands](https://nextjs.org/docs/app/api-reference/cli/next) · [Static exports](https://nextjs.org/docs/app/guides/static-exports)
