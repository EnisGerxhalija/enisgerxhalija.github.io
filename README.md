# enisgerxhalija.github.io

Personal academic website of Enis Gerxhalija, live at <https://enisgerxhalija.github.io>.

Built with Jekyll from the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template (MIT licence, see `LICENSE`).

## Where things live

| What | Where |
| --- | --- |
| Name, bio, social links, theme | `_config.yml` |
| Menu links | `_data/navigation.yml` |
| Homepage | `_pages/about.md` |
| CV | `_pages/cv.md` |
| Talks | one `.md` file per talk in `_talks/` |
| Teaching | one `.md` file per course in `_teaching/` |
| Blog posts | `_posts/YYYY-MM-DD-title.md` |
| PDFs (slides, CV) | `files/` |
| Images | `images/` |

Talks and teaching items each live in their own file. A minimal talk file:

```markdown
---
title: "Talk title"
collection: talks
type: "Talk"
permalink: /talks/2026-01-01-short-name
venue: "Department seminar"
date: 2026-01-01
location: "Cambridge, UK"
---
Short description of the talk.
```

## Previewing locally

```bash
bundle install
bundle exec jekyll serve -l -H localhost
```

Then open <http://localhost:4000>. Pushing to `master` publishes the site via GitHub Pages.
