# Mostafa Mahmoud — Portfolio

A premium, cinematic 3D portfolio for a hospitality professional — built with React, Vite, TypeScript, Tailwind CSS, Three.js (via React Three Fiber), and Framer Motion.

## Tech stack

- **React 19** + **Vite** + **TypeScript**
- **Tailwind CSS v4** (CSS-first config, no `tailwind.config.js` needed)
- **Three.js** + **@react-three/fiber** + **@react-three/drei** for the 3D hero scene
- **Framer Motion** for scroll reveals and micro-interactions
- **Lenis** for buttery smooth-scroll
- All 3D content is procedural geometry (rings, particles, spheres) — no external model files, so there's nothing heavy to load and nothing that can 404.

## Project structure

```
src/
  components/   Reusable UI: Navbar, Button, Loader, Reveal, CursorGlow, HeroScene, SectionHeading
  sections/     One file per page section: Hero, About, Experience, Skills, Projects, Certificates, Contact, Footer
  data/         content.ts — all text content lives here. Edit this file to update copy without touching components.
  hooks/        useSmoothScroll (Lenis), useCursorGlow
  App.tsx       Wires the loader + all sections together
  main.tsx      React entry point
  index.css     Tailwind import, design tokens (colors/fonts), global styles
```

## Editing your content

Almost everything you'll want to change — your name, bio, experience, skills, projects, certificates, and contact links — lives in **`src/data/content.ts`**. Open that file, edit the text, save, and the site updates instantly in dev mode.

To swap in your real CV file: drop your PDF into the `public/` folder (e.g. `public/Mostafa-Mahmoud-CV.pdf`) and make sure `cvUrl` in `content.ts` matches the filename.

## Installation

Requires **Node.js 18+**.

```bash
npm install
```

## Run locally

```bash
npm run dev
```

This starts Vite's dev server (default `http://localhost:5173`) with hot-reload. Open it in your browser.

## Build for production

```bash
npm run build
```

Outputs a static, optimized bundle to `dist/`. The 3D library (Three.js) is automatically code-split into its own chunk and lazy-loaded, so the page text and buttons appear instantly while the 3D scene loads in the background.

To preview the production build locally:

```bash
npm run preview
```

## Deploying on Vercel

**Option A — Vercel CLI**
```bash
npm install -g vercel
vercel
```
Follow the prompts. Vercel auto-detects Vite and configures the build (`npm run build`) and output directory (`dist`) for you.

**Option B — Git integration (recommended)**
1. Push this project to a GitHub/GitLab/Bitbucket repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repository.
3. Framework preset: **Vite**. Build command: `npm run build`. Output directory: `dist`.
4. Click **Deploy**.

Every push to your main branch will then auto-deploy.

## Browser support & performance notes

- The 3D hero scene uses simple procedural geometry (torus rings, a sphere, a particle field) rather than imported 3D models, kept deliberately light for fast load and smooth performance even on mid-range laptops and phones.
- `prefers-reduced-motion` is respected: Lenis smooth-scroll and CSS animations both fall back to instant/no motion for visitors who've asked their OS to reduce motion.
- All images are SVG/procedural — no external image hosting to manage.

## Ideas for later

- Swap the placeholder email, phone, LinkedIn, and WhatsApp links in `content.ts` for your real ones.
- Wire the contact form to a real backend (e.g. Formspree, Resend, or a small serverless function) instead of the current `mailto:` fallback.
- Add real screenshots or short screen-recordings of the four projects (Mostafa Hospitality Academy, RoomSync, Smart Front Office Hub, Guest Concierge Chatbot) as case-study pages.
- Add a downloadable PDF version of each certificate, linked from the Certificates cards.
- Add light/dark theme toggle if you ever want a daytime-friendly variant.
- Add multilingual support (Arabic/English toggle) — fitting, given the Guest Concierge Chatbot project and the brief's "Arabic luxury feeling" direction.
