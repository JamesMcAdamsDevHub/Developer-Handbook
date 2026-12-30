# Add Tailwind CSS to Next.js

[Handbook](../README.md) · Next.js App Router with npm. Start [Command Prompt](../Using%20the%20Terminal.md) beside **package.json**.

## 1. Check first

```bat
npm ls --depth=0 tailwindcss @tailwindcss/postcss @tailwindcss/turbopack
```

- **Already installed** — jump to step 4. Keep a working Turbopack or PostCSS setup.
- **Version 3** — use the [upgrade guide](https://tailwindcss.com/docs/upgrade-guide) if moving to v4.
- **Missing** — stop the dev server and continue.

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

Back in the terminal, start the server.

```bat
npm run dev
```

**Check** the printed URL for colored, underlined text. Remove the test paragraph.

[Tailwind CSS with Next.js](https://tailwindcss.com/docs/installation/framework-guides/nextjs) · [Next.js CSS](https://nextjs.org/docs/app/getting-started/css)
