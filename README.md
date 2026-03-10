# NTF Gradbeništvo — Astro Landing Page

## Quick start

```bash
# 1. Install dependencies
npm install

# 2. Start dev server (open http://localhost:4321)
npm run dev

# 3. Build for production
npm run build

# 4. Preview production build
npm run preview
```

## Project structure

```
src/
├── components/
│   ├── Nav.astro          ← Fixed navigation bar
│   ├── ServiceCard.astro  ← Reusable service card (accepts title/desc/icon props)
│   └── ContactForm.astro  ← Contact form with success state
├── layouts/
│   └── Layout.astro       ← Page shell: <head>, fonts, footer, scroll-reveal JS
├── pages/
│   └── index.astro        ← Homepage — all data arrays live here
└── styles/
    └── global.css         ← CSS variables, resets, shared utilities

public/
└── logo.png               ← Your logo — served as /logo.png
```

## How to edit content

All text content is in **`src/pages/index.astro`** at the top in the `---` frontmatter:

```js
const services = [
  { title: 'Adaptacije stanovanj', desc: '...', icon: 'home' },
  // add/remove/edit entries here
];
```

Available icons: `home`, `grid`, `layers`, `shield`, `pin`, `dollar`

## How to change colors

Edit the CSS variables in **`src/styles/global.css`**:

```css
:root {
  --orange: #e8700a;  /* accent color */
  --navy:   #1e2b4a;  /* headings */
  --panel:  #1c2132;  /* dark sections */
}
```

## Deploy to Netlify

1. Push this folder to a GitHub repo
2. Go to netlify.com → "Add new site" → "Import from Git"
3. Build command: `npm run build`
4. Publish directory: `dist`
5. Done — auto-deploys on every push ✅
