# Architecture

This page covers the overall technical architecture of the ICAMI 2026 website: the tech stack, project structure, dependency list, and build configuration.

## Tech stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Framework | Next.js (App Router) | 16.2.1 |
| UI library | React | 19.2.4 |
| Styling | Tailwind CSS (CSS-first config) | v4 |
| PostCSS | `@tailwindcss/postcss` | v4 |
| Animation | Framer Motion | 12.38.0 |
| Markdown parsing | gray-matter | 4.0.3 |
| Markdown rendering | react-markdown | 10.1.0 |
| Linting | ESLint + eslint-config-next | 9 / 16.2.1 |
| Static deploy | gh-pages | 6.3.0 |

## Project structure

```
icami/
├── content/
│   └── announcements/              <- Markdown source files for announcements
│       ├── call-for-papers-open.md
│       └── registration-policy-update.md
├── public/
│   ├── hero.png                    <- Hero background image (1920x720)
│   ├── icami.png                   <- Favicon and light logo
│   ├── icami_dark.png              <- Dark logo variant (hero + traveling animation)
│   ├── CNAME                       <- Custom domain for GitHub Pages
│   └── komolakanto/                <- Internal image assets
├── src/
│   ├── app/                        <- Next.js App Router pages
│   │   ├── layout.js               <- Root layout (fonts, metadata, header, footer)
│   │   ├── not-found.js            <- Custom 404 page
│   │   ├── globals.css             <- Tailwind import, design tokens, component CSS
│   │   ├── page.js                 <- Homepage (async server component)
│   │   ├── announcements/
│   │   │   ├── page.js             <- All announcements listing
│   │   │   └── [slug]/page.js      <- Dynamic announcement detail page
│   │   ├── registration/
│   │   │   ├── page.js             <- Registration overview
│   │   │   ├── fees/page.js        <- Fees + interactive calculator
│   │   │   └── guidelines/page.js  <- Registration guidelines
│   │   ├── call-for-papers/page.js
│   │   ├── tracks/page.js
│   │   ├── submission/page.js
│   │   ├── camera-ready/page.js
│   │   ├── presentation-guidelines/page.js
│   │   ├── important-dates/page.js
│   │   ├── program/page.js
│   │   ├── keynotes/page.js
│   │   ├── organizing-committee/page.js
│   │   ├── venue/page.js
│   │   ├── sponsors/page.js
│   │   ├── contact/page.js
│   │   ├── faq/page.js
│   │   ├── awards/page.js
│   │   ├── accepted-papers/page.js
│   │   ├── workshops/page.js
│   │   └── code-of-conduct/page.js
│   ├── components/
│   │   ├── home/                   <- Homepage section components
│   │   ├── layout/                 <- Header, footer, nav, page shells
│   │   ├── page/                   <- Document page infrastructure (TOC, breadcrumbs)
│   │   ├── ui/                     <- Shared UI primitives
│   │   ├── registration/           <- Fee calculator
│   │   ├── committee/              <- Organizing committee interactive elements
│   │   ├── graphics/               <- Inline SVG illustrations
│   │   ├── motion/                 <- Shared Framer Motion presets
│   │   └── providers/              <- Context providers (MotionRoot)
│   ├── config/
│   │   └── site.js                 <- Single source of truth for ALL conference data
│   └── lib/
│       ├── announcements.js        <- Server-side markdown loader and parser
│       ├── doc-route-labels.js     <- Breadcrumb label resolver from nav config
│       └── slugify.js              <- Heading text to URL-safe anchor ID converter
├── next.config.js                  <- Next.js configuration (images, dev origins)
├── postcss.config.mjs              <- PostCSS with @tailwindcss/postcss
├── eslint.config.mjs               <- ESLint flat config
├── package.json
└── README.md
```

## Root layout

The root layout lives at `src/app/layout.js`. It is responsible for:

1. **Loading fonts** from Google Fonts via `next/font/google`:
   - `Roboto_Slab` (variable: `--font-roboto-slab`) for headings
   - `Gelasio` (variable: `--font-bebas-neue`) for body/decorative text
   - `Bangers` (variable: `--font-bangers`) for display text
2. **Setting metadata**: title template, description, and favicon
3. **Wrapping the app** in `MotionRoot` (Framer Motion configuration provider)
4. **Rendering structure**: `SiteHeader` at the top, then `children` + `SiteFooter` inside a flex column with bottom padding to clear the mobile nav dock

The bottom padding on the main content wrapper is `pb-[calc(4.25rem+env(safe-area-inset-bottom,0px))]` on mobile (below `lg` breakpoint) and `pb-0` on desktop. This clears the fixed-position mobile navigation dock without leaving a visible gap on desktop.

## Next.js configuration

The file `next.config.js` contains two settings:

1. **`allowedDevOrigins`**: Allows dev server access from `192.168.0.114` (LAN IP for mobile testing)
2. **`images.remotePatterns`**: Allows `next/image` to load optimized images from `https://cdn.icami.net/**`. This is used for speaker photos, organization logos, and venue images.

There is also a `next.config.mjs` file with an empty config. Next.js picks `next.config.js` (CommonJS) as the active config.

## PostCSS configuration

The file `postcss.config.mjs` only loads `@tailwindcss/postcss`. There is no separate Tailwind config file. All Tailwind configuration is done through CSS using `@theme inline` in `globals.css`. See the [Styling](Styling) page for details.

## ESLint configuration

The file `eslint.config.mjs` uses the flat config format and extends `eslint-config-next`.

## How data flows

### Static pages

Most pages are server components that import data directly from `src/config/site.js`. The data is baked into the HTML at build time. There is no API layer or database.

### Announcements

Announcement data flows from markdown files on disk through a server-side loader:

```
content/announcements/*.md
    |
    v
src/lib/announcements.js (reads files, parses frontmatter with gray-matter)
    |
    v
src/app/page.js (fetches announcements, slices first 4, passes to client)
    |
    v
src/components/home/announcements-preview.js (renders cards on homepage)
```

The full listing page (`/announcements`) and detail pages (`/announcements/[slug]`) also use `src/lib/announcements.js` to load data.

### Navigation

Navigation link data lives in `site.js` as several exports (`navPrimary`, `navMore`, `navGroups`, `navQuick`, `footerQuick`). These are imported by the header, footer, mobile dock, explore overlay, and breadcrumb resolver. See [Navigation](Navigation) for the full breakdown.

### Client vs Server

- **Server components** (default): All page files in `src/app/`, the announcement loader, and most layout wrappers
- **Client components** (marked with `"use client"`): Header, footer, mobile dock, navigation overlay, hero section, fee calculator, homepage client wrapper, inner document experience (TOC/find)

Client components are used where interactivity is needed: scroll listeners, click handlers, state management, or Framer Motion animations.
