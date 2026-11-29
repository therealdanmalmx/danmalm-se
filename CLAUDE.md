# CLAUDE.md

## Commands

```bash
npm run dev     # http://localhost:3000
npm run build   # static export to out/
npm run lint
```

There is no test suite.

## Architecture

Bilingual (Swedish/English) personal portfolio. Next.js App Router with `output: "export"` and `trailingSlash: true` (fully static, served by Caddy; see `deploy/` and `.github/workflows/deploy.yml`). Tailwind CSS v4.

- Swedish is served at `/` (`src/app/(sv)`), English at `/en/` (`src/app/(en)/en`). Each route group has its own root layout. Both render the shared `src/components/HomePage.tsx` with a locale.
- On a first visit to `/`, browsers without Swedish in their preferred languages are redirected to `/en/`. Choosing SE/EN in the header (`LanguageToggle.tsx`) is remembered and overrides that.
- OG image is generated via `src/components/OgImage.tsx` (route at `src/app/(sv)/og`).

## Content model

All copy lives in `src/content/`, not in components:

- `sv.ts` is the source of truth: experience, skills, languages, projects, availability, about text.
- `en.ts` is wording only. Stacks, links and flags are taken from the Swedish entries by `id`, so new entries must be added to `sv.ts` first and matched by `id` in `en.ts`.
- `types.ts` defines `Content`; `content.ts` exports `content: Record<Locale, Content>` and `usedAt()`.
- The Skills section derives "where used" from experience `stack` entries via `usedAt()` (matching on `skill.match ?? [skill.name]`, or `everywhere`). Experience entries marked `hidden` or `education` are excluded.
- The projects section renders only when `projects` is non-empty.
- `src/site.config.ts` holds contact details, booking/profile links and CV path, shared by both languages.
