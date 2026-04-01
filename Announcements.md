The site includes a markdown-backed announcement system. You create `.md` files in a directory, and the site automatically generates listing pages, detail pages, and a homepage preview without any code changes.

## How it works

The pipeline has four stages:

### 1. Source files

Markdown files live in `content/announcements/`. Each file is one announcement. The filename (minus `.md`) becomes the URL slug.

Example: `content/announcements/call-for-papers-open.md` becomes `/announcements/call-for-papers-open`.

### 2. Server-side loading

The file `src/lib/announcements.js` reads all `.md` files from the `content/announcements/` directory at build time. It uses `gray-matter` to parse YAML frontmatter and extract the markdown body.

The loader exports two functions:

**`getAnnouncements()`**
- Reads all `.md` files in the announcements directory
- Parses each file's frontmatter and body
- Returns an array sorted by date (newest first)
- If no files exist or the directory is missing, returns an empty array

**`getAnnouncementBySlug(slug)`**
- Takes a slug string (the filename without `.md`)
- Sanitizes the slug by removing any characters that are not letters, numbers, hyphens, or underscores
- Reads and parses the specific file
- Returns the announcement object, or `null` if not found

### 3. Rendering

The announcement data flows to three places:

**Homepage preview** (`src/app/page.js` -> `src/components/home/announcements-preview.js`)
- The homepage server component calls `getAnnouncements()` and slices the first 4 items
- Passes them as a prop to `HomePageClient`
- `AnnouncementsPreview` renders them as cards

**Listing page** (`src/app/announcements/page.js`)
- Calls `getAnnouncements()` and renders all announcements as cards in a 2-column grid

**Detail page** (`src/app/announcements/[slug]/page.js`)
- Uses `generateStaticParams()` to get all slugs and pre-render pages at build time
- Uses `generateMetadata()` to set the page title from the announcement title
- Calls `getAnnouncementBySlug(slug)` to get the specific announcement
- Renders the body using `react-markdown`
- Calls `notFound()` if the slug does not match any file

### 4. Read-more behavior

Each announcement's "Read more" button can link to one of two places:

- **Default**: The announcement's own detail page at `/announcements/[slug]`
- **Override**: Any URL you specify in the `readMoreUrl` frontmatter field

The `resolveReadMore()` function in the loader determines this:
- If `readMoreUrl` is present, it uses that URL. If the URL starts with `http://` or `https://`, it marks it as external (opens in a new tab).
- If `readMoreUrl` is absent, it links to `/announcements/[slug]` as an internal link.

## Markdown format

```md
---
title: "Your Announcement Title"
date: "2026-04-15"
excerpt: "A short description shown on the card."
readMoreUrl: "/registration/fees"
---

Full markdown body here. This content is rendered on the detail page
using react-markdown. You can use headings, lists, links, code blocks,
and any other standard markdown syntax.
```

### Frontmatter fields

| Field | Required? | Default | Description |
|-------|----------|---------|-------------|
| `title` | Recommended | Falls back to the filename slug with hyphens/underscores replaced by spaces | The announcement title shown on cards and the detail page |
| `date` | Recommended | `null` | An ISO-like date string (e.g., "2026-04-15"). Used for sorting and display. Parsed by JavaScript's `Date` constructor. Invalid dates are treated as `null`. |
| `excerpt` | Recommended | Falls back to the first non-empty line of the markdown body | Short description shown on announcement cards |
| `readMoreUrl` | Optional | `/announcements/[slug]` | If set, the "Read more" button links to this URL instead of the detail page. Can be an internal path (like "/registration/fees") or an external URL (like "https://example.com"). |

### Body content

Everything below the frontmatter `---` is the markdown body. It is only rendered on the detail page. If you set `readMoreUrl` to redirect somewhere else, the body content is effectively unused (the user never sees the detail page), but it does not cause any harm.

## Adding an announcement

Step by step:

1. Create a new file in `content/announcements/` with a descriptive filename using hyphens:
   ```
   content/announcements/workshop-proposals-open.md
   ```

2. Add frontmatter at the top of the file:
   ```md
   ---
   title: "Workshop Proposals Now Open"
   date: "2026-05-01"
   excerpt: "We are accepting proposals for workshops and tutorials at ICAMI 2026."
   ---
   ```

3. Write the body content below the frontmatter:
   ```md
   We invite researchers and practitioners to submit workshop and tutorial
   proposals for ICAMI 2026.

   ## Important dates

   - Proposal submission: June 2026
   - Notification: July 2026

   ## How to submit

   Send your proposal to workshops@icami.net.
   ```

4. That is it. The announcement will automatically appear:
   - On the homepage preview (if it is one of the 4 most recent)
   - On the `/announcements` listing page
   - As its own detail page at `/announcements/workshop-proposals-open`

### Redirecting to an existing page

If you want the "Read more" button to go to an existing page instead of generating a detail page, add `readMoreUrl`:

```md
---
title: "Call for Papers is Open"
date: "2026-03-15"
excerpt: "ICAMI 2026 is now accepting paper submissions."
readMoreUrl: "/call-for-papers"
---

This body content won't be seen since the button redirects to /call-for-papers.
```

### Redirecting to an external URL

```md
---
title: "Submit via EasyChair"
date: "2026-06-01"
excerpt: "The submission portal is live on EasyChair."
readMoreUrl: "https://easychair.org/conferences/?conf=icami2026"
---
```

External URLs (starting with `http://` or `https://`) automatically open in a new tab with `target="_blank"` and `rel="noopener noreferrer"`.

## Implementation files

| File | Role |
|------|------|
| `content/announcements/*.md` | Source markdown files |
| `src/lib/announcements.js` | Server-side loader: reads files, parses frontmatter, sorts by date |
| `src/components/home/announcements-preview.js` | Homepage preview component: renders up to 4 cards |
| `src/app/page.js` | Homepage server component: fetches announcements, passes to client |
| `src/components/home/home-page-client.js` | Homepage client wrapper: receives announcements prop |
| `src/app/announcements/page.js` | Full listing page: fetches and renders all announcements |
| `src/app/announcements/[slug]/page.js` | Detail page: fetches by slug, renders body with react-markdown |

## Internal functions

### `normalizeDate(value)`

Takes a date value from frontmatter, attempts to parse it with `new Date()`, and returns an ISO string. Returns `null` if the value is falsy or produces an invalid date.

### `resolveReadMore(meta, slug)`

Determines the "Read more" link behavior:
- If `meta.readMoreUrl` exists, returns `{ href: readMoreUrl, external: true/false }`
- Otherwise, returns `{ href: "/announcements/{slug}", external: false }`

External detection: tests the URL string against the regex `/^https?:\/\//`.

### `toAnnouncement(fileName, source)`

Parses a single markdown file into an announcement object:
1. Extracts slug from filename (removes `.md`)
2. Parses frontmatter and body with `gray-matter`
3. Resolves title (frontmatter or slug fallback)
4. Resolves excerpt (frontmatter or first non-empty body line)
5. Normalizes date
6. Resolves read-more link
7. Returns `{ slug, title, excerpt, date, body, readMore }`

### Sorting

Announcements are sorted by date, newest first. If both have dates, the one with the later date comes first. If only one has a date, it comes first. If neither has a date, they are sorted alphabetically by slug in reverse order.

### Security

The `getAnnouncementBySlug` function sanitizes the slug by removing characters that are not `a-zA-Z0-9-_`. This prevents path traversal attacks when constructing the file path.
