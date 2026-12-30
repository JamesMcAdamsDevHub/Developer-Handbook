# Add Tailwind CSS

Use a Next.js App Router project with npm. From the folder containing `package.json`, install Tailwind CSS v4 and its PostCSS integration.

```sh
npm install tailwindcss@4 @tailwindcss/postcss@4 postcss
```
Create `postcss.config.mjs` in the project root. If a PostCSS config already exists, add the plugin to its `plugins` object.

```js
export default { plugins: { "@tailwindcss/postcss": {} } };
```
At the top of `app/globals.css` (or `src/app/globals.css`), add the import below. In the adjacent root `layout.tsx` or `layout.js`, include `import "./globals.css";` once.

```css
@import "tailwindcss";
```

Add `className="underline"` to a visible heading in a page, then start the dev server.

```sh
npm run dev
```

**Verify** · Open the printed local URL and confirm the heading is underlined. [Tailwind CSS with Next.js](https://tailwindcss.com/docs/installation/framework-guides/nextjs)
