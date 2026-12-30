# Create a Next.js project

[Handbook](../README.md) / Basic Website

Start here for a new site. Next.js creates `package.json` and installs dependencies for you. For an existing app, [install dependencies](Install%20Dependencies.md) and [run it](Run%20and%20Build%20a%20Project.md).

## 1. Check the parent folder

Install a supported [Node.js LTS](https://nodejs.org/en/download) release with npm. In [Command Prompt](../Using%20the%20Terminal.md), go to the folder that will **contain** the site. For `D:\Projects\my-site`, use `cd /d "D:\Projects"` if you’re elsewhere. Check `node --version` and `npm --version`. For a standalone repo, choose a parent outside other Git projects.

## 2. Choose one setup

Replace `my-site` with an unused lowercase folder name. To use an existing **empty** folder, open it first, replace `my-site` with `.` and skip `cd my-site` later.

**Guided setup** lets you pick the options. Choose customization at the prompt if you want individual choices.

```bat
npx create-next-app@latest my-site --use-npm
```

**Quick setup** selects a common stack for a new project. Use this instead of the guided command if the choices below fit.

```bat
npx create-next-app@latest my-site --use-npm --ts --eslint --tailwind --app --yes
```

If npm asks to download `create-next-app`, check the name and accept to proceed. `@latest` uses the current generator. For a course or team with a pinned version, follow that version instead.

| Choice | What it does and when to change it |
| --- | --- |
| `--use-npm` | Uses npm and its lockfile. Follow the team’s package manager for a shared project. |
| `--ts` | Enables TypeScript checks. Use `--js` for plain JavaScript. |
| `--eslint` | Checks code for common mistakes. Choose a different linter in guided setup if your team uses one. |
| `--tailwind` | Adds CSS utility classes. Skip in guided setup if you prefer plain CSS or CSS Modules. |
| `--app` | Uses the App Router, a good starting point for new apps. Choose Pages Router if matching an older project. |
| `--yes` | Uses saved choices or defaults for remaining prompts. Omit it to review them, including whether code belongs in `src/`. |
| Optional `--disable-git` | Skips initializing Git. Useful when a larger repo already tracks this app or you plan to set up Git later. |

## 3. Run the site

After creation succeeds, enter the folder once. Look for `package.json`, then start development.

```bat
cd my-site
npm run dev
```

**Verify** by opening the exact local URL printed in the terminal. Keep the terminal open while editing. Find the home page in `app/page.tsx` or `src/app/page.tsx` for a TypeScript App Router project. Press **Ctrl+C** to stop.

To share the site’s **source**, check `git status` first. The generator may have made the first commit. [Publish the existing project](../GitHub%20Basics/Publish%20an%20Existing%20Folder.md) without cloning another repo inside it. Hosting the running site is a separate step.

[Next.js installation](https://nextjs.org/docs/app/getting-started/installation) · [Generator options](https://nextjs.org/docs/app/api-reference/cli/create-next-app)
