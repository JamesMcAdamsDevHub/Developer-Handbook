# Create a Next.js site

[Handbook](../README.md) · Install [Node.js LTS](https://nodejs.org/en/download). Use [Command Prompt](../Using%20the%20Terminal.md). Replace paths and use lowercase app names.

## 1. Choose where the app goes

Choose **one** setup. Both examples use npm, TypeScript, ESLint, Tailwind and App Router. `--yes` accepts saved choices or defaults.

<details>
<summary>Existing repo? Use this instead of the standalone setup</summary>

Open the repo root. Check that the printed path matches and `web` is unused.

```bat
cd /d "D:\Projects\My Project" && git rev-parse --show-toplevel && dir
```

```bat
npx create-next-app@latest web --use-npm --ts --eslint --tailwind --app --disable-git --yes
```

Enter the app folder, then skip to step 2. Git stays at the repo root.

```bat
cd web
```

</details>

**Standalone site** — choose an unused name in the parent folder. For manual setup, expand the option below before running `npx`.

```bat
cd /d "D:\Projects" && dir
```

```bat
npx create-next-app@latest my-site --use-npm --ts --eslint --tailwind --app --yes
```

```bat
cd my-site
```

<details>
<summary>Choose features yourself or use an empty folder</summary>

Run this **instead** from the parent folder. Choose customization, then enter the created folder.

```bat
npx create-next-app@latest my-site --use-npm
```

- **TypeScript** for type checks, **JavaScript** for plain JS.
- **ESLint** catches common mistakes. **Tailwind** adds utility classes.
- **App Router** suits new sites. Match the existing router for shared work.
- In an empty project folder, replace `my-site` with `.` and skip `cd my-site`.
- Inside a parent repo, include `--disable-git`.

</details>

## 2. Run it

Run npm from the app folder.

```bat
dir package.json && npm run dev
```

**Check** the printed URL. Press **Ctrl+C** to stop. [Missing package.json?](Run%20and%20Build%20a%20Project.md#1-check-available-scripts)

## 3. Save your work

- **Standalone** — [publish this folder](../GitHub%20Basics/Publish%20an%20Existing%20Folder.md). The starter may already have a local commit.
- **App in a connected repo** — from `web`, run `cd ..` and [commit the app from the repo root](../GitHub%20Basics/Commit%20and%20Push%20Changes.md). Return to `web` for npm commands.

[Next.js installation](https://nextjs.org/docs/app/getting-started/installation) · [Generator options](https://nextjs.org/docs/app/api-reference/cli/create-next-app)
