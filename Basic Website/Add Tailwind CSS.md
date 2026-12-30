# Add Tailwind CSS to Next.js

[Handbook](../README.md) / Basic Website

Use this for a Next.js **App Router** site where you want utility classes such as `underline`. Plain CSS and CSS Modules work without Tailwind. New sites can [select Tailwind during creation](Create%20a%20Next.js%20Project.md).

## Check before installing

From [Command Prompt](../Using%20the%20Terminal.md) in the folder containing `package.json`, [install existing dependencies](Install%20Dependencies.md) if needed. Then inspect the installed packages.

```bat
npm ls --depth=0 tailwindcss @tailwindcss/postcss @tailwindcss/turbopack
```

- **Tailwind already installed** — Try the visual check below first. Some starters configure `@tailwindcss/turbopack` in `next.config.*`, others use PostCSS. If classes work, keep the existing setup. Avoid adding a second integration.
- **Tailwind v3** — Keep the existing configuration or follow the [v4 upgrade guide](https://tailwindcss.com/docs/upgrade-guide). The v4 steps below are for a fresh setup.
- **No Tailwind** — If you want v4, use the PostCSS route below. Stop the dev server before changing build configuration.

## Install v4 using PostCSS

```bat
npm install tailwindcss@4 @tailwindcss/postcss@4 postcss
```

At the app root, check for an existing PostCSS configuration. If present, add `"@tailwindcss/postcss": {}` to its plugins object using the existing file’s syntax. Keep other plugins. Only create `postcss.config.mjs` if no config exists.

```js
export default {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};
```

Find the root layout in `app/` or `src/app/`. Add this import once at the top of its global stylesheet, usually `globals.css`.

```css
@import "tailwindcss";
```

Make sure the root layout, such as `layout.tsx` or `layout.js`, imports that stylesheet once with `import "./globals.css";` if they’re in the same folder. Keep existing styles and use the real path if it differs.

## Verify in the browser

Temporarily add `<p className="text-fuchsia-600 underline">Tailwind check</p>` inside a visible page’s JSX. Run `npm run dev` and open the printed URL. Look for colored, underlined text. If it looks unstyled, check the active CSS integration, stylesheet import and server errors before installing anything else. Remove the test paragraph and stop the server with **Ctrl+C**.

[Tailwind CSS with Next.js](https://tailwindcss.com/docs/installation/framework-guides/nextjs) · [Next.js CSS](https://nextjs.org/docs/app/getting-started/css)
