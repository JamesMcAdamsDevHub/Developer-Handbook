# Create a Next.js Project

Use a current Node.js LTS release with npm. Start in the parent folder. Replace `my-site` with an unused lowercase project name, or use it as written.

```sh
npx create-next-app@latest my-site --use-npm --ts --eslint --tailwind --app --yes
cd my-site
npm run dev
```

If npm asks to install `create-next-app`, enter `y`.

**Recommended** · The flags select npm, TypeScript, ESLint, Tailwind CSS, and the App Router. `--yes` accepts saved preferences or defaults for the remaining options.

**Verify** · Open the local URL printed in the terminal (usually `http://localhost:3000`). The starter page should load. Press **Ctrl+C** to stop.

[Next.js project creation options](https://nextjs.org/docs/app/api-reference/cli/create-next-app)
