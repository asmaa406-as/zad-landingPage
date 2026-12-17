# Zad Al-Muslim | Landing Page

A responsive, Arabic (RTL) landing page for **Zad Al-Muslim**, a free and open-source Islamic Android app. The page introduces the app, shows its features and screenshots, answers common questions, and sends visitors to the Google Play Store.

Built as a freelance project for a client.

**Live site:** https://zad-al-muslim.adnandev.cloud/

## Features

- Full landing page sections: hero, stats, introduction, features, screenshots, why Zad, mission, privacy, GitHub, FAQ, and download.
- Light and dark mode. It follows the visitor's device setting and remembers their choice.
- App screenshots that switch automatically between light and dark versions.
- Smooth animations using Framer Motion.
- SEO ready: `robots.txt` and `sitemap.xml` are generated automatically from the site URL.
- All content (features, FAQ, stats, links, colors) is kept in one data file, so it is easy to update.

## Tech Stack

- React
- Tailwind CSS
- Framer Motion
- Lucide React and React Icons

## Getting Started

**Requirements:** Node.js and npm.

```bash
# 1. Install dependencies
npm install

# 2. Create a .env file in the project root
REACT_APP_SITE_URL=https://your-domain.com

# 3. Run the development server
npm start
```

The app opens at http://localhost:3000.

## Scripts

| Command | Description |
|---|---|
| `npm start` | Runs the app in development mode |
| `npm run build` | Creates an optimized production build in `build/` |
| `npm run seo:generate` | Regenerates `robots.txt` and `sitemap.xml` |

`seo:generate` runs automatically before `start` and `build`.

## Environment Variables

| Variable | Description |
|---|---|
| `REACT_APP_SITE_URL` | The official site URL, without a trailing slash. Used for the sitemap, robots file, and social preview tags. |

## Project Structure

```
├── public/            # Images, icons, manifest, SEO files
├── scripts/           # SEO file generator
└── src/
    ├── components/    # Page sections (Hero, Features, FAQ, ...)
    ├── context/       # Theme (light/dark) provider
    ├── data/          # Site content, colors, and links
    └── App.js
```

## Customizing Content

Edit `src/data/siteData.js` to change the stats, features, screenshots, FAQ, colors, and links without touching the components.
