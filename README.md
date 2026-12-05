# portfolio

Personal portfolio site built with React, TypeScript, and Vite.

A project-showcase site with a custom landing experience: hero section, projects grid, about, contact, terminal-style and matrix-style visual touches, and a command palette for quick navigation.

## What it does

- Shows projects, experience, and contact info in one scrollable site.
- Has interactive UI flourishes (cursor effects, marquee, terminal-style elements).
- Includes an admin/work section for internal-ish pages.

## Stack

- React + TypeScript + Vite.
- Custom components for the main sections.
- CSS-driven visuals and a few audio FX helpers.

## Get started

```bash
npm install
npm run dev
```

Open the dev URL and navigate with the navbar or command palette.

## Project layout

- `src/components/` — page sections and interactive pieces.
- `src/pages/` — AdminPage and WorkPage.
- `src/context/` — small React contexts for nav/lenis-style behavior.
- `src/utils/` — audio FX helpers.

## Notes

- This is a personal portfolio, not a template. The flare is intentional, not generic.
- Some components have backup copies in the source; clean those up if they're no longer needed.