# Create a Next.js site

[Handbook](../README.md) · Install [Node.js LTS](https://nodejs.org/en/download). Open [Command Prompt](../Using%20the%20Terminal.md) in the **parent folder**.

## 1. Create the site

Replace `my-site` with an unused lowercase folder name. Next.js sets up npm for you.

```bat
npx create-next-app@latest my-site --use-npm --ts --eslint --tailwind --app --yes
```

This selects npm, TypeScript, ESLint, Tailwind and App Router. `--yes` uses saved choices or defaults for the rest.

<details>
<summary>Choose features yourself or use an empty folder</summary>

Run this **instead** and choose customization.

```bat
npx create-next-app@latest my-site --use-npm
```

- **TypeScript** for type checks, **JavaScript** for plain JS.
- **ESLint** catches common mistakes. **Tailwind** adds utility classes.
- **App Router** suits new sites. Match the existing router for shared work.
- In an empty project folder, replace `my-site` with `.` and skip `cd` below.
- Add `--disable-git` if a parent repo already tracks this site.

</details>

## 2. Run it

After creation succeeds, use the same folder name. If you’re already inside it, run only `npm run dev`.

```bat
cd my-site && npm run dev
```

**Check** the printed URL. Press **Ctrl+C** to stop. The starter may already have Git initialized. [Publish this folder](../GitHub%20Basics/Publish%20an%20Existing%20Folder.md) to share the code.

[Next.js installation](https://nextjs.org/docs/app/getting-started/installation) · [Generator options](https://nextjs.org/docs/app/api-reference/cli/create-next-app)
