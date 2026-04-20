@AGENTS.md

# Project: [site name]

## Brand
- Voice: [fill in]
- Tokens: see src/app/globals.css and tailwind.config.ts
- References: [paste URLs / attach screenshots in /references]

## Architecture
- Single-page site, App Router
- Server Components by default; 'use client' only for interactivity
- One route (`/`) with sectioned components in `src/components/sections/`

## Conventions
- Components: PascalCase files, named exports, co-located with their CSS modules if needed
- Sections: self-contained, ~150-300 lines max; extract subcomponents when larger
- Import alias `@/` maps to `src/`

## Workflow
- Before deploy, run `pnpm check` and invoke the `a11y-and-perf-gate` skill
- For animations, invoke `animation-director` skill
- For brand reference imports, invoke `brand-extractor` skill

## Deploy
- GitHub: auto-push on main triggers Vercel production deploy
- Preview: every PR gets a Vercel preview URL
