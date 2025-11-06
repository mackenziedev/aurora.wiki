# Customization

Alright, so the default theme is cool, but it’s *your* portfolio. Let’s make it actually look like you.

---

## 🎨 Colors

All the colors live in `src/styles/globals.css`.  
The site uses CSS variables so you can tweak them easily.

Default scheme:

```
:root {
  --background: #121212;
  --primary: #f5f5f5;
  --secondary: #a6a6a6;
  --accent: #3d3d3d;
  --surface: #1e1e1e;
}
```

Change `--accent` for a quick rebrand.  
Want to go blue-pink gradient? You can set it like this:

```
.hero {
  background: linear-gradient(135deg, #0072ff, #ff0072);
}
```

If it hurts your eyes, congrats — it’s trendy.

---

## 🖋 Fonts

Fonts are managed in `src/layouts/BaseLayout.astro`.  
By default, the site uses **Google Fonts** – clean, easy, and free.

You can swap them with your own like so:

```
<link href="https://fonts.googleapis.com/css2?family=Lexend:wght@400;600&display=swap" rel="stylesheet">
```

Then update in your CSS:

```
body {
  font-family: "Lexend", sans-serif;
}
```

You can mix fonts for headings and text if you want personality, just don’t go Comic Sans. Please.

---

## 🧱 Layouts & Components

All page layouts live in `src/layouts/`.  
If you want to tweak page structure, edit these files.

- `BaseLayout.astro` – the main wrapper with header, footer, etc.
- `PostLayout.astro` – used for blog posts.
- `ProjectLayout.astro` – used for project pages.

Components like `Header.astro` or `Footer.astro` live in `/src/components/`.

Want to add a new widget or section? Just copy one of these components, rename it, and import it into your layout.

---

## 🔄 Animations

Animations use CSS transitions and keyframes (no JS bloat here).  
You can find them inside `/src/styles/animations.css`.

Example fade-in:

```
.fade-in {
  animation: fade 0.8s ease-in-out;
}

@keyframes fade {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
```

Astro ships zero JavaScript by default, so keep animations CSS-only for that sweet Lighthouse 100.

---

## 💡 Icons

Font Awesome 6.7 is used across the site.  
Add them anywhere like this:

```
<i class="fa-solid fa-star"></i>
```

Or replace existing ones in your config or components.  
You can also add your own SVGs into `/public/icons/` and embed them directly.

---

## ✅ Pro Tip

Keep your styles modular. Don’t touch the global file for every small tweak.  
Make new component-level CSS files instead. You’ll look more professional when people stalk your repo.
