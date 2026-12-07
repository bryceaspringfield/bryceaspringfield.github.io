# Bryce A. Springfield

Personal academic website with publications, research projects, a CV, and news.

![Homepage with a biography, navigation, and news](docs/images/homepage.png)

[Visit the website](https://bryceaspringfield.github.io/)

## Run locally

Use Ruby and Bundler from the repository root.

```bash
bundle install
bundle exec jekyll serve
```

## Layout

| Path | Contents |
| --- | --- |
| `_pages/` | About, publications, projects, CV, and news pages |
| `_bibliography/papers.bib` | Publication entries |
| `_data/cv.yml` | CV data |
| `_projects/`, `_news/` | Project pages and news items |

## Publishing

- Jekyll builds the site with the [al-folio theme](https://github.com/alshedivat/al-folio). See the [MIT license](LICENSE).
- The [deploy workflow](.github/workflows/deploy.yml) publishes site changes from `main` to `gh-pages`.

## License

- [MIT](LICENSE): anyone may use, copy, change, share, and sell it, keeping the license notice.
- Credit is appreciated but not required.
