The homepage hero is a full-viewport section with a background image, gradient overlays, animated content, and a scroll-driven logo animation that connects the hero to the navbar.

## Layout structure

**File**: `src/components/home/hero-section.js`

The section has three layers:

### Layer 1: Background

1. **Hero image** (`/hero.png`) - rendered with `next/image` using `fill` and `object-cover`. The image is 1920x720px.
2. **Diagonal gradient overlay** - a `linear-gradient(135deg)` from dark (82% opacity) to light (22% opacity), creating a dramatic darkening effect on the left side for text readability.
3. **Bottom gradient overlay** - a `linear-gradient(to top)` from dark (85% opacity) to transparent, darkening the bottom third of the hero to make the info strip readable.

### Layer 2: Content wrapper

An absolutely positioned div (`absolute inset-0 z-10`) with:
- `flex flex-col justify-between` to vertically distribute content
- Responsive top padding: `calc(2rem + safe-area)` on mobile, `calc(6rem + safe-area)` on desktop
- Bottom padding: `calc(1rem + 56px)` to clear the mobile nav dock

### Layer 3: Content

Inside a `max-w-7xl` container with horizontal padding, three vertical sections are distributed with `justify-between`:

1. **Logo** (top) - the conference logo image with `id="hero-logo"` for the traveling animation
2. **Main content** (middle) - location/date, full title, tagline, and CTA buttons
3. **Info strip** (bottom) - deadline cards and venue link

## Section sizing

- **Mobile**: `h-[88svh]` with `min-h-[36rem]`. Uses `svh` (small viewport height) which accounts for mobile browser chrome.
- **Desktop**: `h-[720px]` with `min-h-[720px]` (fixed to match the hero image height).
- **Overflow**: `overflow-hidden` prevents any content from spilling outside the section bounds.

## Entrance animations

All content elements use staggered Framer Motion fade-in animations:

```js
const fade = (delay = 0) =>
  reduce
    ? { initial: {}, animate: {} }
    : {
        initial: { opacity: 0, y: 18 },
        animate: { opacity: 1, y: 0 },
        transition: { duration: 0.7, delay, ease: [0.22, 1, 0.36, 1] },
      };
```

Each element gets a different delay:
- Logo: 0s
- Location/date: 0.12s
- Full title: 0.22s
- Tagline: 0.3s
- CTA buttons: 0.38s
- Info strip: 0.5s

If `useReducedMotion()` returns true (user prefers reduced motion), all animations are disabled and elements appear instantly.

## Logo and traveling animation

The hero logo is an `<Image>` component with `id="hero-logo"`:

```jsx
<Image
  id="hero-logo"
  src="/icami_dark.png"
  width={480}
  height={240}
  className="h-full w-full sm:h-auto sm:w-[clamp(9rem,28vw,26rem)]"
/>
```

- **Mobile**: `h-full w-full` makes the logo fill its container width
- **Desktop**: `h-auto w-[clamp(9rem,28vw,26rem)]` constrains the width with a responsive clamp

The `id="hero-logo"` attribute is critical. The `SiteHeader` component uses `document.getElementById("hero-logo")` to read the logo's position and dimensions for the traveling animation.

### How the traveling logo works

**File**: `src/components/layout/site-header.js` (scroll effect in `useEffect`)

When the homepage loads, the header component:

1. **Captures** the hero logo's bounding rect using `getBoundingClientRect()`. It stores the absolute top position (`rect.top + window.scrollY`), left position, width, and height in a ref. This capture happens immediately on mount, and then again after 900ms to account for the Framer Motion entrance animation (which shifts the logo by 18px on the y-axis over 0.7s).

2. **On scroll**, computes a `raw` progress value from 0 to 1:
   ```js
   const threshold = Math.max(hero.absTop - navSlot.top, 60);
   const raw = Math.min(1, Math.max(0, scrollY / threshold));
   ```
   The `threshold` is the vertical distance between the hero logo's absolute top position and the nav logo slot's viewport top position. This is typically around 70-90px depending on viewport and padding.

3. **Applies an easeOutCubic curve** to the progress for natural motion:
   ```js
   const t = 1 - Math.pow(1 - raw, 3);
   ```
   This makes the logo decelerate as it approaches the navbar, giving a "settling into place" feel.

4. **Interpolates position and size** of a fixed-position "traveling logo" element:
   ```js
   const y = heroViewY + (targetY - heroViewY) * t;
   const x = hero.left + (navSlot.left - hero.left) * t;
   const w = hero.width + (navSlot.width - hero.width) * t;
   ```
   The traveling logo moves from the hero position to the navbar slot position, shrinking along the way.

5. **Controls opacity** of three elements:
   - **Hero logo**: Fades out early (`opacity = 1 - raw * 2.5`, fully invisible by 40% scroll progress)
   - **Traveling logo**: Invisible at rest (`raw <= 0`), fully visible during travel, fades out past arrival (`raw > 1`)
   - **Nav logo**: Controlled by CSS class based on `transparent` state, transitions in as the header goes solid

6. **Fades the drop shadow**: The hero logo has a blue glow (`drop-shadow(0 2px 24px rgba(30,92,255,0.4))`). The traveling logo's drop shadow intensity decreases proportionally with the eased progress: `0.4 * (1 - t)`.

7. **Triggers header state change** at 92% progress:
   ```js
   const arrived = raw >= 0.92;
   if (arrived !== prevArrived) {
     prevArrived = arrived;
     setHomeScrolled(arrived);
   }
   ```
   This makes the header transition to solid slightly before the logo fully arrives, creating a smooth cross-fade.

### The traveling logo element

A fixed-position `<div>` rendered only on the homepage:

```jsx
{isHome && (
  <div
    ref={travelingLogoRef}
    className="pointer-events-none fixed z-[400]"
    style={{ opacity: 0, willChange: "top, left, width, opacity, filter" }}
  >
    <img src="/icami_dark.png" width={480} height={240} className="h-auto w-full object-contain" />
  </div>
)}
```

- Uses a regular `<img>` (not Next.js `<Image>`) because its size is controlled dynamically via JavaScript
- `z-[400]` places it above the header (`z-[300]`)
- `pointer-events-none` prevents it from intercepting clicks
- `willChange` hint for browser optimization
- Initial `opacity: 0` prevents flash before the first scroll calculation

### The nav logo slot

In the header, a `<div ref={navLogoRef}>` wraps the navbar logo link. This div:
- Always occupies its natural space in the header layout (does not collapse)
- Has `opacity-0 pointer-events-none` when `transparent` is true
- Has `opacity-100` when the header is solid
- Transitions opacity over 150ms

This ensures the traveling logo has a valid bounding rect target to interpolate toward, even when the nav logo is visually hidden.

### Resize handling

A `resize` event listener recaptures the hero logo position and re-runs the scroll calculation. This handles viewport changes (orientation change, window resize) that would shift the hero logo's position.

### Cleanup

When the component unmounts:
- The recapture timer is cleared
- Scroll and resize listeners are removed
- The hero logo's opacity is reset to `"1"` (prevents it from staying invisible if the user navigates away mid-scroll)

## CTA buttons

Two buttons below the tagline:

1. **Call for Papers** - solid white button, links to `/call-for-papers`
2. **Submit Paper** - outlined button with white border, links to `/submission`

Both have `min-h-[44px]` for mobile tap target compliance.

## Info strip

At the bottom of the hero, a responsive strip shows:

- **Date cards** (left side): Three frosted-glass cards showing submission deadline, notification, and conference dates. Each card has a monospace eyebrow label and the date in heading font.

- **Venue link** (right side): A clickable card linking to `/venue` with a map pin icon and the location text. Has hover effects for border and background.

On mobile, the cards stack vertically (`flex-col`). On `sm` and above, they flow horizontally (`flex-row`).
