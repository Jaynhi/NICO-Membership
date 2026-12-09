# NICO website

React 19 + TypeScript + Vite + Tailwind CSS v4 (via `@tailwindcss/vite`). Standalone — no Figma Make tooling.

## Commands
- `npm run dev` — dev server (http://localhost:5173)
- `npm run typecheck` — TypeScript check
- `npm run build` — typecheck + production build to `dist/`
- `npm run preview` — serve `dist/` locally

## Structure
- `src/main.tsx` mounts `src/App.tsx`; `src/styles/index.css` holds the design tokens (CSS variables) and all page styles.
- `src/App.tsx` — path-based router (`routes` map of `View` → URL). Pages receive `go(view)` to navigate.
- `src/pages/` public pages; `src/pages/portal/` member-portal demo pages.
- `src/components/{common,forms,layout,portal}/` shared UI. `src/data/` static content and demo data.
- Images in `public/` (`nico-logo.png`, `community.jpg`) are optional: `AssetImage` shows a fallback until they exist.

## Rules
- Do not redesign: keep the palette (maroon #741D2C, gold #C7983C …), DM Sans / Manrope, and layouts.
- Supabase client lives in `src/lib/`; schema + RLS in `supabase/schema.sql`. Never use the service_role key in the website.
- Use double quotes for strings containing apostrophes; export components by name from their own file.
