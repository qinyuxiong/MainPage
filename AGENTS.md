# Agent Guide

A single-page academic homepage: `index.html` (content) + `stylesheet.css`
(all styling) + `images/` (thumbnails and profile photo).

## Core Principles

1.  **Keep it simple and readable**: plain HTML and CSS, no build step, no CSS
    frameworks, no JS unless a hover/interaction genuinely needs it. The page is
    meant to be copy-paste editable by its owner.
2.  **Single source of truth (`stylesheet.css`)**: it holds all `@font-face`
    rules (`Lato` + `Source Code Pro`, `font-display: block`), the `:root`
    design tokens, and antialiased font rendering. Do not add a second
    stylesheet or duplicate font loading in `index.html`.
3.  **Static thumbnails only**: paper rows use a single `<img>` inside
    `.paper-media`. No `<video>`, no hover cross-fade layers.

## Color Policy

*   `#000000` (`--text`): all primary content and metadata (prose, headings,
    names, authors, affiliations, venues).
*   `#555555` (`--text-muted`): **chrome only** — `/` separators, footer, link
    row separators.
*   `#1772d0` (`--accent`) / `#f09228` (`--accent-hover`): **clickable links and
    hover/focus only**.

## Typography Policy

*   `24px` name (`h1`) and section headings (`.bio h2`, `.section-header h2`),
    `18px` body at `1.5` line-height for both the biography block and the
    publication rows, `13px` footer.

## Structure

```
index.html      .page = 2-column / 3-row grid, max-width 1200px, 56px column gap:
                  row 1: .profile (240px: photo, name, affiliation) | .bio
                         (Biography heading, intro, Interests, Education)
                  row 2: <hr class="divider"> spanning both columns
                  row 3: .content spanning both columns (Publication, .papers, footer),
                         max-width 900px, aligned to the right edge
stylesheet.css  tokens, layout, .paper grid (192px thumb column -> 124px on <=640px)
images/         placeholder.svg + your own thumbnails
```

On `<= 640px` the grid collapses to one column: photo, bio, rule, content (full
width).
