# Sabura Mariyam J. — Portfolio

A personal developer portfolio built with React 19, TypeScript, Vite, and
Framer Motion. It uses a pastel bento-style layout with a light/dark theme,
animated route transitions, project and design galleries, and a contact flow.

## Requirements

- Node.js 20+ (Node 22 recommended)
- npm 10+

## Commands

```bash
npm install       # install dependencies
npm run dev       # start the dev server (http://localhost:5173)
npm run build     # type-check and build to dist/
npm run typecheck # type-check only
npm run preview   # preview the production build
npm run lint      # run ESLint
```

## Project structure

```text
src/
├── main.tsx              # React entry: StrictMode, Router, ErrorBoundary
├── App.tsx               # Shell: header, nav, theme, routes, collab modal
├── data.ts               # Profile, links, and the featured project
├── errorCodes.ts         # Typed error codes and inquiry validation
├── index.css             # Design tokens, reset, global accessibility
├── components/
│   ├── ErrorBoundary.tsx # Global error boundary
│   ├── ErrorPanel.tsx    # Error / 404 panel
│   ├── Footer.tsx        # Site footer
│   └── ParticleBackground.tsx
├── hooks/
│   └── useDialog.ts      # Focus trap, scroll lock, Escape, focus restore
├── lib/
│   └── contact.ts        # Validation + mailto draft builder
└── pages/
    ├── Hero.tsx          # One-time welcome intro
    ├── Home.tsx          # Bento landing page
    ├── About.tsx         # Profile, experience, education
    ├── Tools.tsx         # Tools and skills
    ├── Projects.tsx      # Projects, design gallery, lightbox
    ├── Contact.tsx       # Contact methods
    └── NotFound.tsx
```

## Editing content

- Profile and contact links live in `src/data.ts`.
- Per-page content lives with its page: `About.tsx` (experience, education),
  `Tools.tsx` (skills), and `Projects.tsx` (project cards, design gallery).
- Media is served from `public/`. Project screenshots are in
  `public/projects/` and the graphic-design gallery is in
  `public/designs/`.

## Accessibility & performance notes

- Every modal uses `useDialog` for focus trapping, scroll locking, Escape,
  and focus restoration.
- Reduced-motion preferences are respected by the intro, particles, and CSS.
- The welcome intro plays once per browser session and can be skipped.
- Images use lazy loading and async decoding where they are below the fold.

## Deployment

`npm run build` produces a static site in `dist/`. Deploy it to any static host
(Netlify, Vercel, GitHub Pages, Cloudflare Pages). Because the app uses
`BrowserRouter`, configure the host to rewrite unknown paths to `index.html`.
