# Routes

Every page in the application lives under `src/app/` following Next.js App Router conventions. Each route has a `page.js` file that exports a default React component.

## Route table

### Homepage

| Route | File | Type | Description |
|-------|------|------|-------------|
| `/` | `src/app/page.js` | Async server component | The homepage. Fetches the latest 4 announcements from disk, then renders `HomePageClient` which stacks all homepage sections: hero, highlights, about, dates, announcements preview, tracks, keynotes, venue, and sponsors. |

### Submission and authoring

| Route | File | Description |
|-------|------|-------------|
| `/call-for-papers` | `src/app/call-for-papers/page.js` | The call for papers page. Contains the conference scope, topic areas, formatting requirements, and links to the tracks page. |
| `/tracks` | `src/app/tracks/page.js` | Lists all four thematic tracks from the `tracks` array in `site.js`. Each track shows its title, summary, and full bullet list of focus areas. The introductory text says "Four thematic tracks." |
| `/submission` | `src/app/submission/page.js` | Submission instructions page. Contains placeholder text for the submission portal URL and formatting guidelines. |
| `/camera-ready` | `src/app/camera-ready/page.js` | Camera-ready preparation page. Describes what authors of accepted papers need to do: incorporate reviewer feedback, follow IEEE formatting, submit by the camera-ready deadline. |
| `/presentation-guidelines` | `src/app/presentation-guidelines/page.js` | Presentation rules for oral, poster, and virtual sessions. |
| `/accepted-papers` | `src/app/accepted-papers/page.js` | Placeholder page for the accepted papers list. Will be populated after the review process. |

### Program and experience

| Route | File | Description |
|-------|------|-------------|
| `/program` | `src/app/program/page.js` | Conference program placeholder. The schedule will be added after acceptance notifications. |
| `/keynotes` | `src/app/keynotes/page.js` | Keynote speakers grid. Currently renders TBA placeholder cards. The real speaker data exists in `site.js` but the page shows placeholders until confirmed. |
| `/workshops` | `src/app/workshops/page.js` | Workshops and tutorials call placeholder. |
| `/awards` | `src/app/awards/page.js` | Awards overview: best paper, best presentation, etc. |

### Registration

| Route | File | Description |
|-------|------|-------------|
| `/registration` | `src/app/registration/page.js` | Registration overview. Describes registration categories and links to fees and guidelines sub-pages. |
| `/registration/fees` | `src/app/registration/fees/page.js` | Fee policy page. Contains the base fee (USD 500), discount tiers (Research4Life Category A: 80%, Category B: 50%, IEEE member: 25%), the max-single-discount rule, and an interactive `RegistrationFeeCalculator` component. |
| `/registration/guidelines` | `src/app/registration/guidelines/page.js` | Registration guidelines. Who should register, cancellation/substitution policies, visa/travel pointers. |

### Venue and logistics

| Route | File | Description |
|-------|------|-------------|
| `/venue` | `src/app/venue/page.js` | Venue page for Multimedia University (MMU), Malaysia. Shows CDN-hosted venue images, location details, travel information, and area notes. |
| `/contact` | `src/app/contact/page.js` | Contact information page. Lists four email channels: general (contact@icami.net), technical (tech@icami.net), registration (reg@icami.net), and information (info@icami.net). Also shows MMU venue location details from `site.location`. |
| `/sponsors` | `src/app/sponsors/page.js` | Sponsors page. Currently shows a "TBA" placeholder card. The sponsor data exists in `site.js` (`sponsorGroups`) but the page renders a static placeholder. |

### Announcements

| Route | File | Description |
|-------|------|-------------|
| `/announcements` | `src/app/announcements/page.js` | Full listing of all markdown-backed announcements. Fetches all announcements using `getAnnouncements()`, renders them as cards in a 2-column grid. Each card shows the title (line-clamped to 2 lines), date, excerpt (line-clamped to 3 lines), and a "Read more" button pinned to the bottom. |
| `/announcements/[slug]` | `src/app/announcements/[slug]/page.js` | Dynamic detail page for a single announcement. Uses `generateStaticParams()` to pre-render all announcement slugs at build time. Uses `generateMetadata()` to set the page title. Renders the announcement body using `react-markdown`. Includes a "Back to all announcements" link. If the slug does not match any file, calls `notFound()`. |

### Organization and policies

| Route | File | Description |
|-------|------|-------------|
| `/organizing-committee` | `src/app/organizing-committee/page.js` | Committee roster page. Renders member cards with photos, names, affiliations, and roles. Includes interactive avatar elements for certain members. |
| `/faq` | `src/app/faq/page.js` | Comprehensive FAQ page. Organized into six sections: General, Submission, Registration, Venue and Travel, Publication, and Contact. Each question links to the relevant page for deeper information. |
| `/code-of-conduct` | `src/app/code-of-conduct/page.js` | Inclusion and harassment policy. Contains reporting guidance. |
| `/important-dates` | `src/app/important-dates/page.js` | Timeline page showing all dates from the `importantDates` array in `site.js`: submission deadline (July 2026), notification (October 2026), camera-ready (November 2026), conference (December 2026). |

### Error pages

| Route | File | Description |
|-------|------|-------------|
| 404 | `src/app/not-found.js` | Custom 404 page. Client component with Framer Motion entrance animation. Shows "Page not found" with a link back to the homepage. |

## Page wrapper pattern

Almost every inner page (everything except `/` and the 404) uses the `DocumentPage` component:

```jsx
import { DocumentPage } from "@/components/page/document-page";

export default function SomePage() {
  return (
    <DocumentPage title="Page Title" eyebrow="Category Label">
      <h2>Section</h2>
      <p>Content here...</p>
    </DocumentPage>
  );
}
```

`DocumentPage` wraps the content in:
1. `PageShell` - max-width container with chamfered panel and HUD corner decorations
2. `InnerDocExperience` - breadcrumb, auto-generated table of contents, in-page find, scroll sync, animated title

See the [Inner Pages](Inner-Pages) wiki page for the full breakdown of how this works.

## Adding a new route

1. Create `src/app/your-route/page.js`
2. Import `DocumentPage` and wrap your content
3. Export `metadata` with at least a `title`
4. Add the route to the appropriate navigation array(s) in `src/config/site.js`:
   - `navPrimary` for primary links
   - `navMore` for secondary links
   - `navGroups` for explore overlay and desktop dropdowns
   - `footerQuick` if it should appear in the footer quick links
5. The breadcrumb label will automatically resolve from the nav config via `doc-route-labels.js`
