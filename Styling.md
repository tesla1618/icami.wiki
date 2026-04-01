The project uses Tailwind CSS v4 with a CSS-first configuration approach. There is no `tailwind.config.js` file. All design tokens and customizations are defined directly in `src/app/globals.css`.

## Tailwind v4 setup

### PostCSS

The file `postcss.config.mjs` loads a single plugin:

```js
export default {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};
```

### CSS entry point

The file `src/app/globals.css` starts with:

```css
@import "tailwindcss";
```

This imports all Tailwind utilities, components, and base styles.

### Theme configuration

Instead of a JavaScript config file, Tailwind v4 uses `@theme inline` blocks in CSS:

```css
@theme inline {
  --color-icami-blue: #0033a0;
  --color-icami-text: #1a1a2e;
  /* ... more tokens */
}
```

These CSS custom properties are automatically available as Tailwind utility classes (e.g., `text-icami-blue`, `bg-icami-text`).

## Design tokens

### Colors

| Token | Value | Usage |
|-------|-------|-------|
| `--color-icami-blue` | `#0033a0` | Primary brand blue, active link indicators, buttons, accents |
| `--color-icami-text` | `#1a1a2e` | Main body text color |

### Font families

| Token | Font | Usage |
|-------|------|-------|
| `--font-heading` / `--font-roboto-slab` | Roboto Slab | Headings, section titles, date values in hero |
| `--font-body` / `--font-bebas-neue` | Gelasio | Body text, decorative elements |
| `--font-bangers` | Bangers | Display text |

Fonts are loaded via `next/font/google` in `src/app/layout.js` and applied as CSS variables on the `<html>` element:

```jsx
<html className={`${robotoSlab.variable} ${bebasNeue.variable} ${bangers.variable} ...`}>
```

## Notable CSS classes

These are custom classes defined in `globals.css` that are used throughout the project.

### `icami-card`

Standard card component styling. Applies border, shadow, border-radius, and background. Used for announcement cards, keynote cards, date cards, fee calculator, and other card-like elements.

### `icami-inline-link`

Inline text link styling with hover effects. Used in page content for links within paragraphs (e.g., "See the [Venue](/venue) page").

### `icami-mono-eyebrow`

Monospace uppercase small label. Used for category labels on cards (e.g., "Announcement", "Interactive calculator"). Typically styled with `!text-slate-500` override when used.

### `font-heading`

Applies the heading font family (Roboto Slab). Used on headings, date values, and other prominent text.

### `font-mono`

Applies monospace font. Used for eyebrow labels, tiny date text, and technical elements.

## Responsive breakpoints

The project uses Tailwind's default breakpoints:

| Breakpoint | Width | Common usage |
|-----------|-------|-------------|
| `sm` | 640px | Adjust spacing, switch from column to row layouts |
| `md` | 768px | Grid column changes (e.g., 2-column card grids) |
| `lg` | 1024px | Show/hide desktop nav vs mobile dock, adjust hero padding |
| `xl` | 1280px | Max content width adjustments |

### Key responsive patterns

- **Mobile dock visibility**: `lg:hidden` on the dock, `hidden lg:flex` on the desktop nav
- **Hero height**: `h-[88svh]` on mobile, `lg:h-[720px]` on desktop
- **Hero top padding**: `pt-[calc(2rem+...)]` on mobile, `sm:pt-[calc(6rem+...)]` on desktop
- **Card grids**: `grid gap-6 md:grid-cols-2` for 2-column layouts on medium screens
- **Content padding**: `px-5 sm:px-8 lg:px-12` for progressive horizontal padding
- **Bottom dock clearance**: `pb-[calc(4.25rem+...)]` on mobile, `lg:pb-0` on desktop

## Animation-related CSS

### Keyframe animations

Custom `@keyframes` defined in `globals.css`:

- `komo-comic-pop` - pop-in animation for interactive elements
- `komo-reveal-left`, `komo-reveal-top`, `komo-reveal-bottom`, `komo-reveal-right` - directional reveal animations
- `animate-dropdown` - dropdown menu entrance animation

### Responsive animation media queries

At `max-width: 639px`, certain multi-element layouts switch to vertical stacking with dedicated CSS classes:
- `.komo-row-multi` - changes `flex-direction` to `column`
- `.komo-cell` - takes `width: 100%` and `max-height: 40vh`

## Prose styling

Inner document pages render content in a prose container. The prose styles in `globals.css` handle:

- Heading sizes and spacing (`h2`, `h3`)
- Paragraph spacing
- List styling (`ul`, `ol`, `li`)
- Link styling within prose content
- Code block formatting
- Table styling

## Safe area handling

The site accounts for device safe areas (notches, home indicators) in several places:

- **Header**: `pt-[env(safe-area-inset-top,0px)]`
- **Mobile dock**: `pb-[env(safe-area-inset-bottom,0px)]`
- **Hero content wrapper**: `paddingTop` includes `env(safe-area-inset-top, 0px)`
- **Main content wrapper**: `pb-[calc(4.25rem+env(safe-area-inset-bottom,0px))]`

## Z-index scale

| z-index | Element |
|---------|---------|
| 0 | Hero background image |
| 1 | Hero gradient overlays |
| 10 | Hero content |
| 50 | Dropdown menus (relative to header) |
| 140 | Mobile navigation dock |
| 300 | Sticky header |
| 400 | Traveling logo animation |
