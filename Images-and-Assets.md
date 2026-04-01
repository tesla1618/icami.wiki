The site uses both local assets (in the `public/` directory) and remote images (from a CDN). This page documents every asset, how remote images are configured, and how they are used.

## Local assets (`public/`)

Files in the `public/` directory are served statically at the root URL. For example, `public/hero.png` is accessible at `/hero.png`.

### Core assets

| File | Dimensions | Format | Usage |
|------|-----------|--------|-------|
| `hero.png` | 1920 x 720 | PNG | Hero section background image. Rendered with `next/image` using `fill` and `object-cover`. The hero section height on desktop is set to 720px to match this image exactly. |
| `icami.png` | - | PNG | Favicon (set in `layout.js` metadata as `icons.icon`). Also used as the light logo variant. |
| `icami_dark.png` | 480 x 240 | PNG | Dark logo variant. Used in the hero section and as the traveling logo animation clone. The aspect ratio is 2:1. |
| `CNAME` | - | Text | Contains the custom domain for GitHub Pages deployment. This file is automatically included in the static export. |

### Internal assets (`public/komolakanto/`)

The `komolakanto/` directory contains internal image assets. These are JPG files at various dimensions.

## Remote images (CDN)

Remote images are hosted on `cdn.icami.net` and loaded via Next.js `<Image>` component with optimization.

### Configuration

In `next.config.js`:

```js
module.exports = {
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "cdn.icami.net",
        pathname: "/**",
      },
    ],
  },
};
```

This allows `next/image` to optimize and serve images from any path under `https://cdn.icami.net/`.

### What is on the CDN

| Path pattern | Content | Used by |
|-------------|---------|---------|
| `cdn.icami.net/icami.png` | Conference logo | Navbar logo (`site-header.js`) |
| `cdn.icami.net/speakers/*.png` | Speaker photos | Keynotes page, keynotes preview |
| `cdn.icami.net/speakers/*.jpg` | Speaker photos | Keynotes page, keynotes preview |
| `cdn.icami.net/speakers/*.jpeg` | Speaker photos | Keynotes page, keynotes preview |
| `cdn.icami.net/orgs/*.png` | Organization logos | Sponsor groups (AMIR Lab, IEEE, Academist, IEEE Xplore) |

### Speaker images

Currently defined in `site.js` under the `keynotes` array:

| Speaker | CDN path |
|---------|---------|
| Prof. Dr. Mohammad Firoz Mridha | `cdn.icami.net/speakers/dmfm.png` |
| Prof. Dr. Jungpil Shin | `cdn.icami.net/speakers/shin.jpg` |
| Prof. Dr. Muhammad Mostofa Monwar | `cdn.icami.net/speakers/mostofa.jpeg` |
| Prof. Dr. Md. Abdul Hamid | (no image) |
| Dr. Nilanjan Dey | (no image) |

Note: The keynotes page currently shows TBA placeholders and does not render these images.

### Organization logos

Defined in `site.js` under `sponsorGroups`:

| Organization | CDN path |
|-------------|---------|
| AMIR Lab | `cdn.icami.net/orgs/amirlab.png` |
| IEEE | `cdn.icami.net/orgs/ieee.png` |
| Academist | `cdn.icami.net/orgs/academist.png` |
| IEEE Xplore | `cdn.icami.net/orgs/ieeex.png` |

Note: The sponsors page currently shows a TBA placeholder and does not render these logos.

## Logo usage across the site

The conference logo appears in several places with different sources and sizes:

| Location | Source | Size | Notes |
|----------|--------|------|-------|
| Hero section | `/icami_dark.png` (local) | `w-[clamp(9rem,28vw,26rem)]` on desktop, full width on mobile | Dark variant, has `id="hero-logo"` for the traveling animation |
| Traveling logo | `/icami_dark.png` (local) | Dynamically sized via JS | Fixed-position clone that animates from hero to navbar |
| Navbar (solid) | `cdn.icami.net/icami.png` (CDN) | `h-24 w-24` | Shown when header is solid (scrolled or non-homepage) |
| Favicon | `/icami.png` (local) | Browser-determined | Set in `layout.js` metadata |

## Adding new images

### Local images

1. Place the file in `public/`
2. Reference it as `src="/filename.ext"` in your component
3. For optimized images, use the Next.js `<Image>` component with explicit `width` and `height`

### Remote images

1. Upload the image to `cdn.icami.net`
2. Reference it as `src="https://cdn.icami.net/path/to/image.ext"` in your component
3. The `remotePatterns` configuration already allows this domain
4. If you need to add a different CDN domain, update `next.config.js`

### Image optimization

Next.js `<Image>` component provides:
- Automatic format conversion (WebP/AVIF where supported)
- Responsive sizes via the `sizes` prop
- Lazy loading by default (unless `priority` is set)
- Blur placeholder generation for local images

For the hero background, `priority` is set to `true` to prevent layout shift and ensure it loads immediately.
