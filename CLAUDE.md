# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What this is

A single-page **marketing landing page** for the **South Towns Tennis &
Pickleball Club** — specifically the *Junior Pickleball Level 1 Summer
Program*. It is a static site with **no build step, no framework, and no
backend**. The entire page is one self-contained `index.html` file with
inline CSS.

- **Live URL:** https://landing2.wnytennis.com
- **Hosting:** GitHub Pages (custom domain via `CNAME`)
- **Audience:** Parents of beginner junior players; the page's job is to
  drive sign-ups for the summer program.

## Repository layout

```
.
├── index.html   # The entire site — HTML + inline <style>. Edit this.
├── CNAME        # Custom domain for GitHub Pages: landing2.wnytennis.com
├── README.md    # One-line project summary + edit/deploy note
└── CLAUDE.md    # This file
```

There is no `package.json`, no `node_modules`, no bundler, no CI workflow.
Treat anything you would normally do with tooling (minify, transpile,
component-split) as **out of scope unless explicitly requested** — the
value here is a single hand-editable file.

## Development workflow

1. Edit `index.html` directly.
2. Preview by opening the file in a browser (`open index.html`) or serving
   the directory (`python3 -m http.server`). No install/build needed.
3. Commit with a clear, present-tense message describing the content
   change (see git history for the established style, e.g. *"Add $125 price
   to Session 2 card"*, *"Fix Junior program days (OR not AND)"*).
4. Push. **GitHub Pages redeploys automatically** when the default branch
   updates.

### Branch policy for AI sessions

- Do all work on the designated feature branch (currently
  `claude/claude-md-docs-i1z3x3`) and push there with
  `git push -u origin <branch-name>`.
- **Do not push to `main` without explicit permission**, and **do not open
  a pull request unless the user asks.**
- Note: `README.md` tells human editors to push to `main` for production
  deploys. That instruction is for the site owner — it does **not**
  override the AI branch policy above.

## Conventions to follow when editing

This page was built by hand with a deliberate, consistent style. Match it.

### Structure & styling
- **All CSS lives in the single `<style>` block** in `<head>`. Do not add
  external stylesheets or separate CSS files.
- **Design tokens are CSS custom properties** in `:root` — always reuse
  them instead of hardcoding values:
  - `--navy: #1F2A56` (primary brand / hero / cards / headings)
  - `--green: #97BF53` (accent, CTAs, icons, highlighted spans)
  - `--dark: #212934` (topbar / footer)
  - `--gray: #F2F3F5` (alternating section backgrounds)
  - `--text: #383838`, `--white: #ffffff`, `--radius: 26px`
- **Font:** Montserrat (loaded from Google Fonts). **Icons:** Font Awesome
  6.5.1 via CDN (`fa-solid` / `fa-regular` classes).
- Sections alternate white / `--gray` backgrounds. Reuse the existing
  `.section` / `.section-inner` / `.section-label` / `.section-title`
  pattern for new blocks rather than inventing new layout classes.
- Responsive behavior is handled by two `@media` breakpoints (`768px` and
  `520px`) at the end of the `<style>` block. Add responsive tweaks there.
- Type scaling uses `clamp(...)` for fluid headings — keep that approach.

### Content accuracy (most common type of change)
Program facts appear in **multiple places** and must be kept in sync. When
a date, time, price, or schedule changes, update **every** occurrence:
- **Topbar** banner (`.topbar`)
- **Hero** detail bar and the "$125" in the primary CTA
- **Session 1 / Session 2 cards** (`.session-card` — dates, prices, times)
- **Summer Sessions** trust row (`.trust-row`)
- **Final CTA** subtitle line (`.final-cta-sub`)

Current program facts (verify against the live event before changing):
- Price: **$125** per session
- Schedule: **Tues/Thurs 10:00–11:30 AM · Wed 4:30–6:00 PM**
- Session 1 starts 6/30–7/2; Session 2 starts 7/28–7/30; program runs
  **6/30 – 8/20**
- Junior **Level 1** beginners; a **FREE paddle** is included
- Note the deliberate **"Tues, Wed, OR Thurs"** wording (kids pick one day,
  not all three) — a past bug was "AND" instead of "OR". Preserve "OR".

### Links & tracking
- Every primary CTA points to the Club Automation event page:
  `https://sttc.clubautomation.com/calendar/event-info?id=140854&style=0&isFrame=0`.
  Keep all sign-up CTAs pointing to the same event URL.
- **Google Tag Manager** (`GTM-MZ46CT3G`) is installed via the snippet at
  the top of `<head>` and the `<noscript>` iframe right after `<body>`.
  Leave both in place; analytics depends on them.
- External links use `target="_blank" rel="noopener"`.

## Things to be careful about

- **Single source of truth is `index.html`.** Changing copy in one section
  but not its duplicates is the easiest way to ship an inconsistency.
- **`CNAME` must not be deleted or changed** — removing it breaks the
  custom domain on the next GitHub Pages deploy.
- Don't introduce a build pipeline, JS framework, or split the file unless
  the owner explicitly asks; it would break the "edit one file and push"
  workflow this project is built around.
- This is public-facing marketing copy — keep tone, branding, and factual
  claims (dates/prices) correct and consistent.
