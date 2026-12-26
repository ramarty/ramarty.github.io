# ramarty.github.io

Personal website, built with Jekyll and hosted on GitHub Pages. Pushing to `master` publishes it.

## Updating the site

| To change | Edit |
| --- | --- |
| Publications and working papers | `_data/publications.yml` |
| Article topics (the filters) | `_data/topics.yml` |
| Software | `_data/software.yml` |
| Trainings | `_data/trainings.yml` |
| Bio and job title | `index.md` (also the `description` in `_config.yml`, which search engines show) |
| LinkedIn, Google Scholar, GitHub and blog links | `_config.yml` |
| Accent color | `--accent` at the top of `assets/css/main.css` (and the same color in `images/favicon.svg`) |

Each data file starts with a template to copy. All of these can be edited directly on GitHub with the pencil icon.

## Previewing locally

    bundle install
    bundle exec jekyll serve

Then open http://localhost:4000.
