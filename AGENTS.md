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
4.  **Publication entries**: title links to the paper (DOI), the `.paper-links`
    row holds only `paper` / `code`, and a `<sup>*</sup>` after an author marks a
    co-corresponding author, explained once by the trailing `.paper-note`.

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
    publication rows, `16px` contact lines under the photo (`.contact`, the
    e-mail needs the smaller size to fit the 240px column), `13px` footer and
    `.paper-note`.

## Structure

```
index.html      .page = 2-column / 3-row grid, max-width 1200px, 56px column gap:
                  row 1: .profile (240px: photo, name, affiliation, .contact
                         with e-mail + ORCID) | .bio
                         (Biography heading, intro, Interests, Experience)
                  row 2: <hr class="divider"> spanning both columns
                  row 3: .content spanning both columns (Publication, .papers, footer),
                         max-width 900px, aligned to the right edge
stylesheet.css  tokens, layout, .paper grid (192px thumb column -> 124px on <=640px)
images/         profile.jpg + one square thumbnail per paper (320x320); source
                figures and PDFs stay out of the repo
```

On `<= 640px` the grid collapses to one column: photo, bio, rule, content (full
width).

## Deployment

The site is served by GitHub Pages from `.github/workflows/pages.yml`: any push
to `main` builds and deploys it to <https://qinyuxiong.github.io/MainPage/>. The
repository must stay public and Pages Source must remain **GitHub Actions**.
