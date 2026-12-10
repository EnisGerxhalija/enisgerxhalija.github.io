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
| Publications | one `.md` file per paper in `_publications/` |
| Talks | one `.md` file per talk in `_talks/` |
| Teaching | one `.md` file per course in `_teaching/` |
| Blog posts | `_posts/YYYY-MM-DD-title.md` |
| PDFs (papers, slides, CV) | `files/` |
| Images | `images/` |

Publications, talks and teaching items are grouped on their pages by front matter. A minimal publication file:

```markdown
---
title: "Paper title"
collection: publications
category: manuscripts   # manuscripts | conferences | books
permalink: /publication/2026-01-01-short-name
date: 2026-01-01
venue: "Journal name"
paperurl: "https://arxiv.org/abs/..."
citation: "Gerxhalija, E. et al. (2026). Paper title. Journal."
---
Short abstract or summary.
```

## Previewing locally

```bash
bundle install
bundle exec jekyll serve -l -H localhost
```

Then open <http://localhost:4000>. Pushing to `master` publishes the site via GitHub Pages.
