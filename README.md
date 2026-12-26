# Emploist website

The marketing site for [Emploist](https://www.emploist.com): a single landing page
with a blog, in the app's ten languages. It's built with
[Astro](https://astro.build) as static HTML and CSS, with no client-side
framework, so pages load fast and are easy for search engines to read.

## Tech stack

- **Astro 7**, static output, with the Fonts API (self-hosted Geist and Geist
  Mono) and `astro:assets` (AVIF and WebP screenshots at several widths)
- **Tailwind CSS 4**, configured in `src/styles/global.css`, with the
  typography plugin for blog posts
- **Markdown and MDX** blog posts in a content collection, with RSS and a
  sitemap
- **Ten languages**, the same as the app's: English, French, German, Spanish,
  Italian, Japanese, Korean, Polish, Turkish, and Indonesian (see
  [Languages](#languages))

## Getting started

Requires Node 24 (see `.nvmrc`).

```bash
npm install
npm run dev
```

Open http://localhost:4321.

## Scripts

| Command           | Description                                            |
| ----------------- | ------------------------------------------------------ |
| `npm run dev`     | Start the dev server on port 4321                      |
| `npm run build`   | Type-check, then build the site into `dist/`           |
| `npm run preview` | Serve the built site from `dist/`                      |
| `npm run check`   | Type-check Astro and TypeScript files                  |

## Project structure

```
public/                  Favicons, and og.png (the link preview image)
scripts/
  screenshots.mjs        Takes the app screenshots from a local Emploist app
  textures.mjs           Draws the gradient backgrounds in src/assets/textures/
  og-image.mjs           Draws public/og.png
src/
  assets/screenshots/    App screenshots
  assets/textures/       Gradient backgrounds for the dark boxes and panels
  components/            Header, footer, SEO tags, screenshots, buttons,
                         section headers, bands, gradient boxes, the language
                         switcher
    pages/               The home page, blog, post, Listed on, and 404, in any
                         language
    sections/            The landing page's sections, in page order
  content/blog/          Blog posts (Markdown or MDX), and their
                         translations in a folder per language
  content.config.ts      The blog post frontmatter schema
  i18n/
    locales.ts           The languages, and their addresses
    messages/            The site's words: en.ts, and one file per language
    format.ts            Numbers, prices, dates, and plurals per language
  layouts/               The base layout, and the legal pages' layout
  legal/                 The Terms and Privacy Policy, translated
  lib/
    site.ts              URLs, prices, credits, and the trial
    legal.ts             The English Terms' and Privacy Policy's dates
    blog.ts              Post helpers: sorting, translations, reading time
    directories.ts       The directories on /listed-on/, with their badges
  pages/                 Routes: home, blog, posts, listed-on, terms, privacy,
                         404, rss.xml, robots.txt; [lang]/ has the same for
                         the other languages
  styles/global.css      Design tokens and shared styles
```

## Design

The site is a light gray page in a frame: two hatched rails a gutter in from
each side of the window, with the content between them divided into cells by
hairlines that run the window's full width. Text is Geist at a regular weight,
labels and buttons are Geist Mono in capitals, and the accent is the app's
indigo. The pieces are in `src/styles/global.css`:

- `.container-page` is the column between the rails, and `.rails` draws them.
- `.rule-t` and `.rule-b` draw a full-width hairline at the top or bottom of
  an element. `.cells` is a grid with hairlines between its columns (its rows
  must be full); `.cells-open` takes any number of cells.
- `Band.astro` is the band of fine lines between sections, and
  `SectionHeader.astro` a section's tag, title, and lead.
- `.grid-stage` is a box with a fine grid of hairlines behind its content,
  `--grid-size` apart. A script in `BaseLayout.astro` places the grid so no
  line runs just beside the box's edges or a framed picture's (`.shot`).
- `.texture` with `Texture.astro` is a box with a gradient behind its content,
  and a dot grid and grain on top. The gradients are drawn by
  `node scripts/textures.mjs`; the dot grid and grain are CSS, so they stay
  sharp at any size.

### Motion

Like the rest of the look, the motion follows the PayFlow template the
design is based on. It's all in the "Motion" part of `global.css` and the
script at the end of `BaseLayout.astro`, and it's extra: without JavaScript,
or for people who prefer less motion, everything is simply there.

- `data-reveal` fades an element up as it scrolls into view, once;
  `data-reveal="blur"` brings it into focus instead (section titles).
  `--reveal-delay` staggers neighbors.
- `data-stagger` does the same for each of an element's children, one after
  another (`--stagger-start`, `--stagger-step`).
- `data-count="91"` counts a number up from zero when it comes into view, in
  the page's language (`data-format`: `number`, `percent`, or `usd`).
- `data-play` runs an element's looping animations only while it's on
  screen, like the "How it works" drawings in `StepVisual.astro`.
- `Roll.astro` makes a link's or button's letters roll up on hover, one
  after another. `Button.astro`, the header, and the footer use it.
- `.ticker` moves a row sideways forever (`FeatureTicker.astro`).
- `data-overview` is the list that stays in place while each picture scrolls
  past, the current one open (`Overview.astro`).

## Writing a blog post

Add a Markdown (`.md`) or MDX (`.mdx`) file to `src/content/blog/`. Its file
name becomes its address: `hiring-checklist.md` is published at
`/blog/hiring-checklist/`.

```markdown
---
title: "A hiring checklist for small teams"
description: "What to prepare before you post your first job, from the job description to your interview stages."
pubDate: 2026-11-03
# Optional:
updatedDate: 2026-11-10
author: "Priya Shah"            # defaults to "The Emploist team"
image: ./images/checklist.png   # cover and link preview, 1200 × 630 works best
imageAlt: "A checklist next to a job post"
tags: ["Hiring"]
draft: true                     # shows in `npm run dev` only
---

Your post, in Markdown.
```

- Keep `title` under about 60 characters and `description` between 120 and
  160, since search engines cut longer ones off.
- Put images next to the post (for example in `src/content/blog/images/`) and
  link them with relative paths. Astro optimizes them when it builds.
- For screenshots taken at 2x, write the post in MDX and use
  `src/components/blog/Figure.astro`: it frames the shot like the landing
  page's, adds a caption, and shows it wider than the text on large screens.
- Posts appear on `/blog/`, in `/rss.xml`, and in the sitemap, newest first.
  Each post gets article metadata and structured data for search engines.

## Languages

English is at the root (`/`, `/blog/`); every other language has its own
address (`/fr/`, `/de/blog/`, …), with `hreflang` tags and the sitemap telling
search engines which page is which language. Visitors pick a language from
the globe in the header, the mobile menu, or the footer. Nothing is detected
or remembered: links simply keep you in the language you're reading.

The languages are listed in `src/i18n/locales.ts`, `astro.config.mjs`,
`src/content.config.ts` (the translations' folders), and `vercel.json` (each
language's 404 page). They match `LANGUAGES` in the app's
`packages/shared/src/languages.ts`.

**Words.** Everything the site says is in `src/i18n/messages/en.ts`, and in
the same shape in each language's file there. When you change or add a
message in English, change it in every language too: `npm run check` fails if
a language is missing a message. Messages that include prices, counts, or
dates are functions, so each language can order the words its own way and
format numbers its own way (`f.usd`, `f.number`, `f.percent`, `f.plural`).
Use the same words as the app's translations
(`packages/shared/src/locales/<language>/`), in the same tone: French vous,
German Sie, Spanish tú, Italian tu, Polish ty, Turkish siz, Indonesian Anda,
Japanese です・ます, Korean 해요체.

**Blog posts.** A translation goes in `src/content/blog/<language>/`, with the
same file name as the English post (`src/content/blog/fr/hiring-checklist.md`
is published at `/fr/blog/hiring-checklist/`). Until a post is translated,
each language's blog lists it in English, marked "In English". Links inside a
translated post need the language prefix (`/fr/#pricing`), and links to its
own headings use the ids of the translated headings.

**Terms and Privacy.** The English pages in `src/pages/` are the binding
versions; the translations are in `src/legal/<language>/`, with a notice that
the English applies. When you change an English document, update its date in
`src/lib/legal.ts`. Each translation records the date it was translated from
(`translatedFrom`), and shows readers that a newer English version exists
until it's translated again and its `translatedFrom` updated.

**Not translated:** the app screenshots and the link preview image, which
show the app in English.

## Screenshots

The screenshots in `src/assets/screenshots/` come from the Emploist app running
locally with its sample data. When the app's interface changes, take them again:

1. In the app's repository, fill it with sample data (`npm run db:seed`) and
   start it with a higher rate limit, since the script makes many requests:

   ```bash
   RATE_LIMIT_MAX=5000 npm run dev
   ```

2. In this repository, run the script. It needs Google Chrome installed.

   ```bash
   node scripts/screenshots.mjs
   ```

   It signs in as `alex@example.com` and asks for the sign-in code, which the
   app prints in its server log. The session is saved in `.auth/` (ignored by
   Git) so later runs skip this until it expires. To take only some shots, list
   them: `ONLY=match,comments node scripts/screenshots.mjs`. `ONLY=covers`
   only redraws the two blog posts' covers from their saved shots.

Each shot is taken at 2x in the app's light theme, except `careers-code`, which
is taken in the dark theme for the dark "Design in code" section. The site
itself is light only.

The app's panels have rounded corners and the site's frames are square, so the
script squares off a panel's corners before cropping to it. The `comments`
shot's conversation is written in the script (`CONVERSATION`), since the sample
data's comments are picked at random; it isn't saved in the app.

After changing the match screenshot, the panel texture, or the headline,
redraw the link preview image with `node scripts/og-image.mjs`.

The same script takes the screenshots in the "How to customize your careers
page with code or AI" post (`ONLY=post`), and draws its cover. It edits the
sample company's careers page code as it goes, using the redesign in
`scripts/fixtures/careers-page-redesign/` (made by Claude on claude.ai), then
puts the code back. The post's two claude.ai screenshots were taken by hand,
and the reply was padded like the MCP post's (below). The reply was taken
when the sample company was Northwind Labs, so its one mention of the name
was edited to Fieldnote Labs afterwards.

The "How to manage hiring from Claude with MCP" post's Emploist screenshots
and cover come from the script too (`ONLY=mcp-post`). Start the app with
Emploist's real MCP address, so its AI assistants page shows it:

```bash
RATE_LIMIT_MAX=5000 MCP_URL=https://mcp.emploist.com npm run dev
```

The script connects an assistant named Claude to the sample admin, and adds
the comment Claude left in the post's chat if it isn't there. The post's
claude.ai screenshots (`claude-*.png`) were taken on claude.ai, connected to
the app's sample data through a temporary public tunnel, then trimmed to
their content with 48 pixels (24 at 1x) of their own background around it, so
the post's rounded frames don't cut into them. The cover uses
`claude-hiring-stats.png`, so keep it when retaking the shots. Claude's
answers in them describe the sample data just as `npm run db:seed` makes it
(Diego Varga's and Sara Nair's answers and comments, for example), so keep
the seed's applicants as they are, or the post and its Emploist shots will
disagree.

## Keeping facts in sync

Prices, credits, and the trial live in `src/lib/site.ts`, and the FAQ in
`faq` in each language's messages (`src/i18n/messages/`), which fill in the
numbers from `site.ts`. They mirror `packages/shared/src/billing.ts` in the
app's repository, so update both together.

## SEO

- Every page has a title, description, canonical URL, Open Graph and Twitter
  tags, and a theme color.
- The home page has structured data for the organization, website, software
  application (with its price), and FAQ. Posts have `BlogPosting` and
  breadcrumb data.
- `sitemap-index.xml`, `robots.txt`, and `rss.xml` are generated on build.

## Deploying

`npm run build` writes a static site to `dist/`, which any static host can
serve (Cloudflare Pages, Netlify, Vercel, S3 with CloudFront, and so on).

- Pages are folders (`blog/index.html`), and links end with a slash
  (`/blog/`). Most hosts serve these as they are.
- Serve `dist/404.html` for missing pages, and `dist/<language>/404/index.html`
  for missing pages under a language's address. On Vercel, `vercel.json` does
  this.
- Files in `dist/_astro/` have a hash in their name, so cache them for a year
  (`Cache-Control: public, max-age=31536000, immutable`). Cache HTML for a short
  time, or not at all, so updates show up right away.
- The site is at `https://www.emploist.com` (`site` in `astro.config.mjs`). If that
  changes, update it there and in `src/lib/site.ts`.
