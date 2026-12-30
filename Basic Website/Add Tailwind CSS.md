# Add Tailwind CSS to Next.js

[Handbook](../README.md) · Next.js App Router with npm. Start [Command Prompt](../Using%20the%20Terminal.md) in your app folder. Replace the path.

```bat
cd /d "D:\Projects\my-site" && dir package.json
```

## 1. Check first

```bat
npm ls --depth=0 tailwindcss @tailwindcss/postcss @tailwindcss/turbopack
```

- **Working v4 setup** — skip to step 4. Keep the existing Turbopack or PostCSS integration.
- **Version 3** — use the [upgrade guide](https://tailwindcss.com/docs/upgrade-guide) if moving to v4.
- **Missing or `(empty)`** — stop the dev server and continue. For an incomplete v4 PostCSS setup, check steps 2–3.

## 2. Install v4

```bat
npm install tailwindcss@4 @tailwindcss/postcss@4 postcss
```

## 3. Connect the styles

**Existing PostCSS config?** Add only `"@tailwindcss/postcss": {}` to its plugins object. Otherwise create **postcss.config.mjs** in the app root.

```js
export default {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};
```

At the top of **app/globals.css** or **src/app/globals.css**, add once.

```css
@import "tailwindcss";
```

In the adjacent **layout.tsx** or **layout.js**, add this only if missing.

```js
import "./globals.css";
```

## 4. Test a page

Inside a page’s JSX, temporarily add this paragraph.

```jsx
<p className="text-fuchsia-600 underline">Tailwind check</p>
```

Start the server if needed.

```bat
npm run dev
```

**Check** the printed URL for colored, underlined text. Remove the test paragraph.

<details>
<summary>Text appears without styling?</summary>

Confirm the layout imports the CSS file you edited and it imports Tailwind. Check your existing plugin configuration, restart the dev server and inspect the first terminal error. Avoid adding a second integration.

</details>

[Tailwind CSS with Next.js](https://tailwindcss.com/docs/installation/framework-guides/nextjs) · [Next.js CSS](https://nextjs.org/docs/app/getting-started/css)
