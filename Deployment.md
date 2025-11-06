# Deployment

Your site is done, it looks clean, it’s fast – now let’s show it off to the world.

---

## 🌩 Vercel

Easiest way to deploy Astro.

1. Install Vercel CLI:
   ```
   npm install -g vercel
   ```

2. Deploy:
   ```
   vercel
   ```

It’ll detect Astro automatically and handle everything.  
If not, yell at Vercel on Twitter – that usually works.

---

## 🏗 Netlify

1. Build locally:
   ```
   npm run build
   ```

2. In Netlify dashboard, create a new site from Git and set:
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`

3. Click Deploy and pretend it was hard work.

---

## 🌍 Cloudflare Pages

For Cloudflare nerds like me.

1. Connect your GitHub repo  
2. Build command:
   ```
   npm run build
   ```
3. Output directory:
   ```
   dist
   ```
4. Done. Instant CDN, SSL, and bragging rights.

---

## 🧠 Manual Hosting

If you’ve got your own server (like a true dev):

1. Build your site:
   ```
   npm run build
   ```
2. Upload the `dist/` folder to your web root (`/var/www/yourdomain.com`)
3. Point your domain in DNS
4. Done.

Bonus tip: host on **CloudPanel**, it’s lightweight and supports Astro builds perfectly.

---

## 🧹 Maintenance

- Rebuild when you update content
- Use GitHub Actions for auto-deploys
- Keep Node.js updated (security patches matter)
- Back up `src/content` if you care about your posts

---

## ✅ Final Thoughts

You now have a blazing-fast portfolio that’s easy to deploy anywhere.  
Enjoy the dopamine rush of your first successful push to production.
