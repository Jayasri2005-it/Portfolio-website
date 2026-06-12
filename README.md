# Alex Rivera — Portfolio Website

A fully accessible, semantic, SEO-optimised single-page portfolio.  
Zero dependencies. No build step required.

---

## 📁 File Structure

```
portfolio/
├── index.html          ← Main page (all sections)
├── css/
│   └── style.css       ← All styles + design tokens
├── js/
│   └── main.js         ← Nav, form validation, animations
└── assets/             ← Put your images here
    └── og-image.jpg    ← Social share preview (1200×630)
```

---

## 🚀 Quick Start

1. Open `index.html` in any browser — it works without a server.
2. For best font loading, serve locally:
   ```bash
   npx serve .
   # or
   python3 -m http.server 3000
   ```

---

## ✏️ Customisation Guide

### 1. Personal details
Open `index.html` and replace:
- `Alex Rivera` → your name (also in `<title>`, og-tags, JSON-LD)
- `hello@alexrivera.dev` → your email
- `@alexrivera` → your social handles
- `San Francisco, CA` → your location
- All `#` href links → real URLs for your projects / socials

### 2. Profile photo
Replace the placeholder `<div>` inside `.hero-image-frame`:
```html
<img
  src="assets/photo.jpg"
  alt="Alex Rivera, smiling in front of a whiteboard"
  width="420"
  height="560"
  loading="eager"
  decoding="async"
/>
```

### 3. Colours & fonts
Edit the CSS custom properties at the top of `css/style.css`:
```css
:root {
  --color-accent: #F5A623;   /* change to your brand colour */
  --font-display: 'Syne', sans-serif;
}
```

### 4. Projects
Each project is an `<li>` inside `.projects-grid`. Copy-paste a card
block and update the title, description, tags, and links.

### 5. OG Image
Create a 1200×630 image at `assets/og-image.jpg`, then update the
`og:image` meta tag in `<head>`.

---

## ♿ Accessibility Checklist

| WCAG Criterion | Implementation |
|---|---|
| 1.1.1 Non-text content | All images have `alt`, decorative elements use `aria-hidden` |
| 1.3.1 Info & relationships | Semantic HTML5 elements throughout |
| 1.4.3 Contrast (AA) | Navy bg + white text ≥ 7:1; accent on dark ≥ 4.5:1 |
| 2.1.1 Keyboard | All interactive elements tab-navigable |
| 2.4.1 Bypass blocks | Skip-to-main link at page top |
| 2.4.7 Focus visible | Custom high-contrast focus ring on all focusable elements |
| 3.1.1 Language of page | `lang="en"` on `<html>` |
| 3.3.1 Error identification | Form errors identified via `aria-invalid` + `role="alert"` |
| 3.3.2 Labels/instructions | All form inputs have `<label>` elements |
| 2.3.3 Animation from interactions | `prefers-reduced-motion` respected |

---

## 🔍 SEO Features

- Semantic `<h1>` → `<h2>` → `<h3>` hierarchy
- Descriptive `<title>` and `<meta name="description">`
- Open Graph + Twitter Card tags
- JSON-LD structured data (`Person` schema)
- Canonical URL
- `robots` meta tag

---

## 📦 Deployment

Upload the entire `portfolio/` folder to any static host:

- **Netlify**: drag & drop the folder at netlify.com/drop
- **GitHub Pages**: push to a repo → Settings → Pages → main branch
- **Vercel**: `vercel deploy` from the folder

---

## License

MIT — use freely, attribution appreciated.
