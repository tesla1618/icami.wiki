Every page except the homepage and the 404 page uses the `DocumentPage` wrapper component. This page documents how the inner page system works, including the table of contents, breadcrumbs, in-page find, and scroll synchronization.

## The DocumentPage component

**File**: `src/components/page/document-page.js`

```jsx
export function DocumentPage({ title, eyebrow, children, className = "" }) {
  return (
    <PageShell className={className}>
      <InnerDocExperience title={title} eyebrow={eyebrow}>
        {children}
      </InnerDocExperience>
    </PageShell>
  );
}
```

It composes two layers:

### PageShell

**File**: `src/components/layout/page-shell.js`

The outer wrapper. Provides:
- Max-width container
- Chamfered panel background (the light card that the content sits in)
- `LightHudCorners` decorative L-bracket elements at the corners

### InnerDocExperience

**File**: `src/components/page/inner-doc-experience.js`

The "document experience" layer. This is a client component that provides all the interactive features.

## Breadcrumb

At the top of every inner page, a breadcrumb shows the path:

```
Home / Current Page Name
```

The current page name is resolved by `docPageLabel(pathname)` from `src/lib/doc-route-labels.js`. This function:

1. Builds a `Map<href, label>` from all navigation arrays (`navPrimary`, `navMore`, `navGroups`) in `site.js`
2. Looks up the current pathname in the map
3. If found, returns the label (e.g., "/call-for-papers" returns "Call for Papers")
4. If not found, extracts the last segment of the pathname, replaces hyphens with spaces, and title-cases each word (e.g., "/my-custom-page" returns "My Custom Page")

The "Home" link uses `text-icami-blue` color and links to `/`.

## Table of contents (TOC)

The TOC is auto-generated from the headings in the page content.

### How headings are scanned

The `useHeadingScan` hook scans the prose container for all `h2` and `h3` elements:

1. It runs after the component mounts (using `useLayoutEffect` with `queueMicrotask`)
2. For each heading, it:
   - Extracts the text content
   - Generates a slug using `slugify()` from `src/lib/slugify.js`
   - Handles duplicate slugs by appending a counter (e.g., `section`, `section-2`, `section-3`)
   - Sets the element's `id` attribute to the generated slug
   - Records the heading in the TOC array with `{ id, text, level }` (level 2 for h2, level 3 for h3)

### TOC display

The TOC is rendered as a sidebar list. Each item is a clickable link that scrolls to the corresponding heading:
- `h2` headings are shown at the top level
- `h3` headings are indented (nested under their parent h2)

### Scroll synchronization

An `IntersectionObserver` watches all headings. When a heading enters the viewport, the corresponding TOC item is highlighted. This gives users a sense of where they are in the document as they scroll.

## In-page find

A search panel that allows users to find text within the current page.

### Activation

The find panel is activated by pressing the `/` key (forward slash). This is a keyboard shortcut that focuses the search input.

### How it works

1. User types in the search input
2. The component searches through the text content of the prose container
3. Matching text is highlighted
4. Users can navigate between matches

### Deactivation

The panel closes when the user presses Escape or clicks outside.

## MotionDocument

**File**: `src/components/page/motion-document.js`

The animated content wrapper used inside `InnerDocExperience`. It renders:

1. **Eyebrow** - the small category label above the title (e.g., "Help", "Attend", "Updates"). Animated with a fade-in.
2. **Title rail** - the page title in heading font. Animated with a fade-in and slight upward slide.
3. **Prose container** - the actual page content (the `children` passed to `DocumentPage`). Wrapped in a container with prose-specific styling.

All three elements use Framer Motion entrance animations with staggered delays.

## Usage pattern

When creating a new page:

```jsx
import { DocumentPage } from "@/components/page/document-page";

export const metadata = {
  title: "My Page Title",
};

export default function MyPage() {
  return (
    <DocumentPage title="My Page Title" eyebrow="Category">
      <p>Introduction paragraph.</p>

      <h2>First Section</h2>
      <p>Content for the first section.</p>

      <h3>Subsection</h3>
      <p>More detailed content.</p>

      <h2>Second Section</h2>
      <p>Content for the second section.</p>

      <ul>
        <li>List item one</li>
        <li>List item two</li>
      </ul>
    </DocumentPage>
  );
}
```

This automatically generates:
- A breadcrumb: "Home / My Page Title"
- A TOC with entries: "First Section", "Subsection" (indented), "Second Section"
- Scroll sync that highlights the current section in the TOC
- In-page find functionality via the `/` shortcut
- Animated entrance for the eyebrow, title, and content

## Prose content conventions

Inside `DocumentPage`, you can use standard HTML elements:

- `<h2>` and `<h3>` for section headings (these generate TOC entries)
- `<p>` for paragraphs
- `<ul>` and `<ol>` for lists
- `<a className="icami-inline-link" href="...">` for inline links
- `<strong>` for bold text
- Standard HTML tables

Avoid using `<h1>` (the title is already rendered by `MotionDocument`) or `<h4>`/`<h5>`/`<h6>` (not scanned for TOC).

The `not-prose` class can be used on wrapper elements to opt out of prose styling for custom layouts (like the fee calculator card).
