# realslimshanky.github.io (shanky.dev)

Personal site of Shashank Kumar, served by GitHub Pages at shanky.dev (see `CNAME`).
It introduces what he builds, lists a few projects, and links to the blog, GitHub and
LinkedIn. The blog is a separate repository.

## This repository is public

Everything committed here is public at once. Only final, reviewed public wording
belongs here: no drafts, plans, notes or details of the owner's employer, and no
showcase of day-job work.

## How it works

- One static page: hand-written HTML and CSS, no build step, no framework. GitHub
  Pages serves the files as they are.
- The page is styled as a workflow run: a header bar, a hero, then numbered steps on a
  rail (what I do, projects, off the clock, contact). New steps and project cards are
  added by copying an existing block; comments in the HTML mark where.
- `assets/github/` holds the profile banner SVGs that the GitHub profile README
  (`realslimshanky` repository) loads from this site. They are generated in that
  repository; keep both copies in sync.
- `README.md` describes an older version of the site (Three.js hero, a projects JS
  file) and is out of date.

## Run and check

- Serve locally: `uv run -m http.server 8000`, then open http://localhost:8000.
- Check a narrow (phone) width before pushing; the layout has one breakpoint.

## Conventions

- Keep the intro, meta description and `og:description` saying the same thing, and in
  step with the GitHub profile README.
- Projects section: only public side projects, newest first.
