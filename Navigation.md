The site has three navigation systems that work together: the desktop navbar, the mobile bottom dock, and the explore overlay. This page documents each in detail, including the dynamic label feature, active link logic, and the transparent-to-solid header transition.

## Desktop navbar

**File**: `src/components/layout/site-header.js`
**Visible**: `lg` breakpoint and above (1024px+)

The desktop navbar is a horizontal bar inside the sticky header. It contains:

1. **Logo** - links to `/`. On the homepage, the logo is hidden when the header is transparent and appears via the traveling logo animation when the user scrolls (see [Hero Section](Hero-Section)).

2. **Home link** - standalone link, always visible. Uses `navLinkClass()` for styling.

3. **Category dropdowns** - one for each group in `navGroups` from `site.js`. Currently four dropdowns:
   - Authors (from "Authors & submissions")
   - Program (from "Program & experience")
   - Attend (from "Attend & venue")
   - Organization (from "Organization & policies")

4. **Contact link** - standalone link at the end. Uses `navLinkClass()` for styling.

### Dropdown behavior

Each dropdown is rendered by the `NavDropdown` component. It consists of:
- A `<button>` that shows the group label and a chevron icon
- A `<div>` containing the dropdown menu that appears on hover

The dropdown menu uses CSS `group-hover:` to show/hide. On hover, the menu transitions from `opacity-0 pointer-events-none` to `opacity-100 pointer-events-auto` with a 200ms duration. The menu is positioned `absolute right-0 top-full` with `z-50`.

The dropdown content is a white card with `backdrop-blur-xl`, border, and shadow. Each link inside uses the `isLinkActive()` function to determine if it should be highlighted.

### Dynamic label feature

When you are visiting a page that belongs to a dropdown group, the dropdown button label changes to show the name of that specific page instead of the group name.

For example:
- Default: The button shows "Authors"
- If you are on `/call-for-papers`: The button shows "Call for Papers"
- If you are on `/tracks`: The button shows "Tracks"
- If you navigate away: The button reverts to "Authors"

This is implemented by finding the active link in the group:

```js
const activeLink = links.find((l) => isLinkActive(pathname, l.href));
const displayLabel = activeLink ? activeLink.label : label;
```

The label is wrapped in a `<span className="truncate">` and the button has `max-w-[11rem]` to prevent long page names from blowing out the navbar layout. If the name is too long, it gets truncated with an ellipsis.

### Active link indicators

**Standalone links (Home, Contact)**: When active, they get a blue text underline using `text-decoration`:
```
underline decoration-icami-blue decoration-2 underline-offset-[6px]
```

**Dropdown buttons**: When active, they get a blue `::after` pseudo-element line at the bottom:
```
after:absolute after:bottom-0 after:left-2 after:right-2 after:h-[2px] after:rounded-full after:bg-icami-blue after:content-['']
```

The pseudo-element approach is used instead of `text-decoration` because the `truncate` class on the inner span (which adds `overflow: hidden`) would clip a regular underline with `underline-offset-[6px]`.

**Dropdown menu items**: Active items get `bg-icami-blue/6 font-semibold text-icami-blue`. Inactive items get `text-slate-700 hover:bg-slate-50`.

### Transparent vs solid header

On the homepage before scrolling, the header is fully transparent with white text. As the user scrolls and the traveling logo arrives, the header transitions to a solid white background with dark text.

**Transparent state** (homepage, not scrolled):
- Header: `bg-transparent`, no border, no shadow, no backdrop blur
- Inactive links: `text-white/80` with `hover:text-white hover:bg-white/10`
- Active links: `text-white` with blue underline/indicator
- Logo: hidden (the hero shows the big logo)

**Solid state** (scrolled or non-homepage):
- Header: `bg-white/95`, `border-slate-200/80`, `shadow-sm`, `backdrop-blur-xl`
- Inactive links: `text-slate-600` with `hover:bg-slate-100 hover:text-slate-900`
- Active links: `text-slate-900` with blue underline/indicator
- Logo: visible

The transition between states uses CSS `transition-[background-color,backdrop-filter,border-color,box-shadow] duration-300 ease-out`.

The `transparent` state is computed as:
```js
const homeBarSolid = !isHome || homeScrolled || open;
const transparent = isHome && !homeBarSolid;
```

Where `homeScrolled` is set to `true` when the traveling logo reaches ~92% of its journey (see [Hero Section](Hero-Section)), and `open` is `true` when the explore overlay is open.

## Active link logic

The `isLinkActive(pathname, href)` function handles three cases:

1. **Root `/`**: Only matches if `pathname` is exactly `"/"`
2. **`/registration`**: Only matches if `pathname` is exactly `"/registration"` (not its children like `/registration/fees`). This prevents the parent and child from both showing as active simultaneously.
3. **Everything else**: Matches if `pathname` equals `href` exactly, or if `pathname` starts with `href/` (prefix match for sub-pages)

This function is used by all navigation components: desktop navbar links, dropdown buttons, dropdown menu items, and the mobile dock.

## Mobile bottom dock

**File**: `src/components/layout/mobile-nav-dock.js`
**Visible**: Below `lg` breakpoint (less than 1024px)

A fixed-position bar at the very bottom of the viewport. It provides quick access to the most important pages without needing to scroll to the top or open the explore overlay.

### Dock items

| Icon | Label | Link | Active color |
|------|-------|------|-------------|
| House | Home | `/` | `text-sky-700` |
| Document | CfP | `/call-for-papers` | `text-sky-700` |
| Calendar | Dates | `/important-dates` | `text-sky-700` |
| Grid | Menu | (button) | `text-amber-700` |

The first three are `<Link>` components. The last one is a `<button>` that calls `onOpenExplore` to open the explore overlay.

### Styling

- Position: `fixed bottom-0 left-0 right-0`
- Z-index: `z-[140]`
- Background: `bg-white/95` with `backdrop-blur-xl`
- Border: `border-t border-slate-200/90`
- Shadow: `shadow-[0_-8px_30px_-12px_rgba(15,23,42,0.12)]`
- Safe area: `pb-[env(safe-area-inset-bottom,0px)]` for devices with home indicators

Each dock link has a minimum height of `52px` and minimum tap target for accessibility. The icons are `24x24px` SVGs.

### Space clearance

Because the dock is fixed at the bottom, it would overlap page content. The root layout (`layout.js`) adds `pb-[calc(4.25rem+env(safe-area-inset-bottom,0px))]` to the main content wrapper on mobile (below `lg`), which provides enough clearance. On desktop (`lg` and above), this padding is removed with `lg:pb-0` since the dock is hidden.

## Explore overlay

**File**: `src/components/layout/navigation-overlay.js`
**Triggered by**: The "Menu" button in the mobile dock

A full-screen modal overlay implemented as a native `<dialog>` element (opened via `el.showModal()`). It provides comprehensive navigation organized by groups from `navGroups` in `site.js`.

### Opening and closing

- The overlay is opened by calling `exploreDialogRef.current.showModal()` and setting `open` state to `true`
- When `open` is `true`, `useLockBody(open)` sets `document.body.style.overflow = "hidden"` to prevent background scrolling
- Closing resets the overflow and sets `open` to `false`

### Content

The overlay renders all `navGroups` as cards. Each group shows:
- Group title
- Group description
- All links in the group

The overlay supports search/filter functionality to quickly find specific pages.

### Theme

The overlay always uses the `"light"` theme (white card background) regardless of whether the header is transparent or solid. This is set by `const exploreTheme = "light"` in `SiteHeaderInner`.

## z-index layering

The navigation elements use the following z-index values:

| Element | z-index | Notes |
|---------|---------|-------|
| Mobile dock | `140` | Below header, above page content |
| Header | `300` | Above mobile dock and all page content |
| Traveling logo | `400` | Above header during scroll animation |
| Dropdown menus | `50` (within header) | Relative to the header's stacking context |
