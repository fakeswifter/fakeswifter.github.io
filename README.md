# fakeswifter

Personal profile and research notebook, built with Jekyll and a small set of site-specific layouts and styles.

## Edit content

- Profile and homepage sections: `_pages/about.md`
- Research status and interests: `_pages/research.md`
- Projects: add or edit Markdown files in `_projects/`
- Blog posts: add Markdown files to `_posts/`
- Weekly Picks: add an issue in `_weekly_picks/`
- Shared layout and navigation: `_layouts/personal.liquid`
- Visual system: `assets/css/personal.css`

Project pages are generated from their Markdown front matter. Use `title`, `description`, `importance`, and optional `website_url` / `repository_url` fields.

## Preview

Install the Ruby version and Bundler used by the Pages workflow, then run:

```sh
bundle install
bundle exec jekyll serve
```

Open http://127.0.0.1:4000 while the server is running.

## Publish

Push changes to `main`. The GitHub Actions workflow builds the site and deploys it to GitHub Pages.
