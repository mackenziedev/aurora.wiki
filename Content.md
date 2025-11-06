# Adding Content

Now for the fun part – filling your portfolio with actual stuff instead of lorem ipsum.

---

## 📝 Blog Posts

Your blog lives in `src/content/blog/`.

To create a new post, make a `.mdx` file:

```
src/content/blog/my-first-post.mdx
```

Frontmatter example:

```
---
title: "My First Post"
description: "What I learned from breaking production at 2 AM"
publishDate: 2025-02-12
tags: ["astro", "devlife"]
image: "/images/blog/post1.jpg"
---
```

Then write your content in Markdown or MDX (meaning you can use components too).

Example MDX block:

```
import { CodeBlock } from "../../components/CodeBlock.astro";

<CodeBlock lang="js">
console.log("Hello World");
</CodeBlock>
```

Astro automatically pulls these posts into the blog page.  
Sorting, pagination, and tagging are all handled dynamically.

---

## 💼 Projects

Projects live in `src/content/projects/`.

Same deal – each one is a `.mdx` file:

```
---
title: "Cool App"
description: "A React-free web app built with Astro."
tags: ["astro", "tailwind", "api"]
image: "/images/projects/app.jpg"
github: "https://github.com/user/cool-app"
demo: "https://coolapp.com"
order: 1
---

I built this project because I could, and because dark mode is mandatory.
```

The `order` value decides display order – smaller numbers come first.  
If you forget to add it, your project might end up at the bottom of the page. Oops.

---

## 🧠 Tags

Tags are auto-collected and rendered as filters on your blog and projects pages.  
You don’t need to configure anything – just include them in frontmatter.

---

## 🧹 Content Guidelines

- Keep filenames lowercase and hyphenated (`cool-app.mdx`, not `Cool App.md`)
- Use relative image paths (no external CDNs if you can avoid it)
- Compress images before uploading (nobody likes a 5MB PNG)
- Don’t go wild with tags – 3–4 is enough.

---

## ✅ Pro Tip

If something doesn’t show up, make sure the `.mdx` file has proper frontmatter and you restarted the dev server.  
Astro’s pretty chill, but it doesn’t read your mind.
