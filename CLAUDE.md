# ramarty.github.io

Rob Marty's personal website: a small custom Jekyll site on GitHub Pages. Pushing to `master` publishes it to https://ramarty.github.io, usually within two minutes. The repo is public.

## Where things live

| Content | File |
| --- | --- |
| Articles, book chapters, working papers, policy reports | `_data/publications.yml` |
| Article topic filters | `_data/topics.yml` |
| Software | `_data/software.yml` |
| Trainings | `_data/trainings.yml` |
| Bio | `index.md` |
| Profile links, search description | `_config.yml` |
| Page templates | `_pages/*.html`, `_layouts/` |
| All styling | `assets/css/main.css` (plain CSS, no build step) |

Content belongs in the data files, not the templates. Each data file starts with a template to copy; keep it accurate if fields change.

## Content rules

- Entries appear in file order: newest first within each `type`.
- `authors` lists co-authors only, never Rob. Text pasted from a co-author's site may name Rob and omit that co-author, so check the publisher's page.
- Check titles, authors, years and links against the publisher or Crossref. Do not guess; say what could not be confirmed. Use the journal issue year.
- When a working paper is published, make it one `article` entry with a "Working Paper Version" link, and remove the working paper entry.
- Topics apply to articles only. `economics` is only for papers in economics journals.
- Common link names: "Replication Package", "Working Paper Version", "Blog post", "GitHub", "Website".

## Design preferences

- Minimal and subtle: white background, black Helvetica text, 15px base size.
- One accent color, slate navy, set as `--accent` in `main.css` and repeated in `images/favicon.svg`.
- Paper titles are bold; journal names are italic, not bold (bold was tried and reverted).
- Name and tabs sit on the left on desktop and in a row at the top on small screens.
- Each page has its own very faint geospatial/transport/urban drawing, `images/map*.svg`, which must never make text hard to read.
- `images/rob-marty.webp` is the photo in use. `images/marty_rob_whitebackground.png` is the original and is excluded from the built site.

## Previewing

`bundle exec jekyll serve` is the standard way, but the macOS system Ruby (2.6) is too old for the current `github-pages` gem and dependency resolution hangs. This works instead, with everything kept in a temporary folder:

```bash
export GEM_HOME="$TMPDIR/site-gems"
for g in jekyll:3.9.5 jekyll-redirect-from:0.16.0 jekyll-sitemap:1.4.0 jekyll-sass-converter:1.5.2 jekyll-watch:2.2.1 \
  sass:3.7.4 addressable:2.8.7 public_suffix:5.1.1 colorator:1.1.0 i18n:1.14.7 concurrent-ruby:1.3.4 kramdown:2.4.0 \
  kramdown-parser-gfm:1.1.0 rexml:3.2.6 liquid:4.0.4 mercenary:0.3.6 pathutil:0.16.2 forwardable-extended:2.6.0 \
  rouge:3.30.0 safe_yaml:1.0.5; do gem install --no-document --ignore-dependencies "$g"; done
INC=""; for d in "$GEM_HOME"/gems/*/lib "$GEM_HOME"/gems/concurrent-ruby*/lib/concurrent-ruby; do INC="$INC -I $d"; done
ruby -W0 $INC -e '%w[jekyll jekyll-redirect-from jekyll-sitemap].each { |x| require x }
Jekyll::Site.new(Jekyll.configuration("source" => ".", "destination" => ARGV[0])).process' "$TMPDIR/site"
python3 -m http.server 4173 --bind 127.0.0.1 -d "$TMPDIR/site"
```

Rerun the `ruby` command after each edit. Check the affected page at desktop and phone widths.

## Publishing

- Show changes in a preview first, and get Rob's go-ahead before pushing to `master`.
- Stage files by name and leave `.DS_Store` files out of commits.
- After pushing, check the live page. GitHub Pages and browsers cache for about 10 minutes, so add a query such as `?fresh=1`.
- Keep `/publications/`, `/software/` and `/trainings/` working; `/about/` and `/publications1/` redirect.
- Anything in the repo root may be published. Add non-site files to `exclude` in `_config.yml`.
