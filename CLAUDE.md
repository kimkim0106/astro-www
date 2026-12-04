# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

### Development
- `npm run dev` - Start development server at localhost:4321
- `npm run build` - Build production site with type checking to ./dist/
- `npm run preview` - Preview built site locally
- `npm run update-articles` - Fetch latest 3 blog posts from Hatena Blog RSS feed
- `npm run update-slides` - Fetch latest slides from SpeakerDeck Atom feed

### Type Checking
- `astro check` - Run TypeScript type checking (included in build command)

### Testing
- `npm run test` - Run visual regression tests with Playwright
- `npm run update-snapshots` - Update visual regression snapshots
- `npm run test:ui` - Run tests with Playwright UI mode
- The visual regression tests replace Noto Sans JP with pinned `@fontsource/noto-sans-jp` files (`tests/test-fonts.ts`), while the site itself keeps loading it from Google Fonts. Google Fonts randomly returns one of two CSS variants that point at different variable font files, which changed the rendered headings by 100–250 pixels between runs in every browser. Keep the weights in `tests/test-fonts.ts` in sync with the `wght@` values in the pages' Google Fonts URL
## Architecture

This is an Astro-based personal website that serves as a portfolio/homepage. The architecture is data-driven with automated content updates.

### Key Components
- **Single Page Application**: All content is rendered on `/src/pages/index.astro`
- **Data-Driven Content**: JSON files in `/src/data/` contain dynamic content
- **Automated Blog Integration**: RSS feed from Hatena Blog auto-updates recent articles
- **Markdown Version**: `/index.md` mirrors the top page as plain Markdown for text browsers, terminals and machine readers

### Markdown Version of the Top Page
`/src/pages/index.md.ts` is a static file endpoint that emits `dist/index.md` at build time.
The document itself is built by `buildIndexMarkdown()` in `/src/lib/index-markdown.ts`, which
reads the same JSON files as `index.astro`.

- It is generated at build time rather than committed, so it never goes stale when the
  `update-articles` / `update-slides` workflows rewrite `/src/data/`
- Internal links are expanded to absolute URLs via `Astro.site`, so the document stays
  usable when read outside the site
- Section headings and the number of feed entries must stay in sync with `index.astro`
- The HTML version advertises it with `<link rel="alternate" type="text/markdown">`, emitted by
  `PageMeta.astro` when the `markdown` prop is set

### Data Sources
- `/src/data/profiles.json` - Personal profile information
- `/src/data/links.json` - Social media and platform links  
- `/src/data/articles.json` - Recent blog posts (auto-generated from RSS)
- `/src/data/slides.json` - Presentation slides (auto-generated from SpeakerDeck Atom feed)
- `/src/data/projects.json` - Personal projects (top page shows up to 3; the link to `/projects/` appears once there are 3 or more)

### Blog Article Updates
The `scripts/update-articles.ts` script:
- Fetches RSS feed from `https://kimkim0106.hatenablog.com/feed/author/kimkim0106`
- Parses XML using fast-xml-parser
- Extracts latest 3 articles with title, URL, and publication date
- Uses Temporal API for date handling in Asia/Tokyo timezone
- Updates `/src/data/articles.json` automatically

### Slide Deck Updates
The `scripts/update-slides.ts` script:
- Fetches Atom feed from `https://speakerdeck.com/kimkim0106.atom`
- Parses XML using fast-xml-parser
- Extracts slide title, URL, event name (from content field), and publication date
- Uses Temporal API for date handling in Asia/Tokyo timezone
- Updates `/src/data/slides.json` automatically

### Styling and Theming
- Custom CSS with CSS variables in `/public/css/common.css`
- Automatic light/dark mode via prefers-color-scheme
- Japanese language support with Noto Sans JP
- Responsive design

### Analytics
- Google Analytics integration via environment variable configuration
- Component: `/src/components/GoogleAnalytics.astro`

## Development Notes

- TypeScript strict mode enabled with Astro preset
- All content updates should modify JSON data files rather than hardcoding in components
- When adding new blog sources, update the `fetchFeedConfigs` array in `update-articles.ts`
- Static assets go in `/public/` directory
## Deployment

- Served by Cloudflare Workers Static Assets (`wrangler.jsonc`), not Cloudflare Pages. There is no Worker script; `dist/` is uploaded as-is
- Workers Builds (GitHub integration) runs `npm run build` and `npx wrangler deploy`
- Unknown paths return `dist/404.html` (from `src/pages/404.astro`) with status 404 (`not_found_handling: "404-page"`)
- The custom domain and DNS are managed in the separate `terraform-kimkim0106-net` repository
