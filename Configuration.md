# Configuration

So you’ve got the thing running – nice. Now it’s time to slap your name on it and make it feel *yours*.  
Everything important lives inside one file: `src/config.js`. This file basically controls the brain of your portfolio.

---

## 🧭 The Main Config

Here’s the default structure:

```
export const siteConfig = {
  name: "Your Name",
  title: "Your Title",
  email: "your@email.com",
  domain: "yourdomain.com",
  bio: "Your bio",
  avatar: "/images/profile.jpg",
  socials: [
    { name: "GitHub", url: "https://github.com/username", icon: "fa-brands fa-github" },
    // Add more social links
  ],
  navigation: [
    { name: "About", href: "#about" },
    // Add more nav items
  ]
}
```

---

## 🧑‍💼 Basic Info

- **name** – your display name (the one that appears in your header or meta tags)
- **title** – whatever you do: "Full Stack Dev", "Game Designer", "Professional Sleeper"
- **email** – used for the contact button (or spam, if you’re into that)
- **domain** – your website URL, without the trailing slash
- **bio** – short and sweet description; Markdown is supported
- **avatar** – path to your profile image, usually in `/public/images/`

---

## 🌐 Socials

Social links use [Font Awesome 6.7](https://fontawesome.com/icons).  
Here’s how to add more:

```
socials: [
  { name: "GitHub", url: "https://github.com/username", icon: "fa-brands fa-github" },
  { name: "Twitter", url: "https://twitter.com/username", icon: "fa-brands fa-twitter" },
  { name: "LinkedIn", url: "https://linkedin.com/in/username", icon: "fa-brands fa-linkedin" },
]
```

You can add any Font Awesome icon here – just make sure it’s a **brand** icon if it’s a platform, or **solid** if it’s something else.

---

## 🧭 Navigation

The navigation is defined as an array of objects:

```
navigation: [
  { name: "About", href: "#about" },
  { name: "Projects", href: "#projects" },
  { name: "Blog", href: "#blog" },
  { name: "Contact", href: "#contact" }
]
```

You can link to anchors on the homepage, or even entire pages if you create them in `/src/pages/`.

---

## 🧩 Advanced Settings

If you want to get fancy, you can extend this config to handle:

- **custom themes** (e.g. light/dark toggle)
- **API keys** (for GitHub, analytics, etc.)
- **meta descriptions** and **OpenGraph tags**
- **language/localization**

Just make sure you import and reference them in your Astro components or layouts.

---

## ✅ Final Tip

Don’t hardcode stuff in components if you can put it here instead.  
One file to rule them all. You’ll thank yourself later.
