# Getting Started

Welcome to the **Astro Portfolio** – your new home for showing off everything you’ve ever built, designed, or stayed up until 3 AM debugging.  
This guide will walk you through how to get your site up and running in minutes (well, unless your Wi-Fi sucks).

---

## 🚀 Requirements

Before you start flexing your skills, make sure your setup isn’t stuck in 2012.

- Node.js **v18 or higher** (v22 recommended)
- npm or yarn (whichever side of that war you’re on)
- Git (because we’re civilized)
- A text editor (VS Code, Vim, or Notepad if you’re feeling chaotic)

---

## 💻 Installation

Clone the repository:

```
git clone https://github.com/yourusername/astro-portfolio.git
cd astro-portfolio
```

Install the dependencies:

```
npm install
```

Or if you’re a yarn person:

```
yarn
```

Start the development server:

```
npm run dev
```

Now open your browser and go to **http://localhost:4321** (or whatever port Astro picked this time).  
You should see your portfolio looking sleek and empty – just waiting for your personal touch.

---

## 🧱 Project Structure

Here’s how everything’s laid out so you don’t panic when you open the project folder:

```
/
├── public/
│   └── images/          # Static images
├── src/
│   ├── components/      # Astro components
│   ├── content/         # Blog posts and projects
│   │   ├── blog/
│   │   └── projects/
│   ├── layouts/         # Page layouts
│   ├── lib/             # Utilities
│   ├── pages/           # Routes
│   ├── styles/          # Global styles
│   └── config.js        # Site configuration
├── astro.config.mjs     # Astro config
└── tailwind.config.mjs  # Tailwind config
```

---

## 🧠 Tips for First-Time Users

- Don’t mess with the `astro.config.mjs` unless you actually know what you’re doing.  
- If you break the site, blame npm, not yourself.  
- Change the data in `src/config.js` first – that’s where the magic lives.  
- Keep your content organized; it’s 2025, chaos isn’t a personality trait anymore.

---

## 🔥 Ready to Build?

When you’re done playing around and ready to deploy:

```
npm run build
```

To preview the final production build locally:

```
npm run preview
```

---

Congrats! You’ve survived setup.  
Now move on to [Configuration](Configuration.md) to actually make this thing *yours*.
