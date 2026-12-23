# Md. Mominul Islam, academic portfolio

My portfolio site, built with Jekyll and published with GitHub Pages.

## Where to edit

| To change | Edit |
|---|---|
| Name, photo, bio and profile links | `_config.yml` and `images/profile.jpg` |
| Home page, education and experience | `_pages/home.md` |
| Journal articles and book chapter | `_publications/`, one file each; `order` sets the position |
| Conference work | `_talks/` |
| Projects and manuscripts under review | `_pages/research.md` |
| Software and data | `_portfolio/` |
| News | `_posts/` |
| About page: skills, leadership, awards, courses, references | `_pages/about.md` |
| Menu | `_data/navigation.yml` |
| Footer | `_includes/footer.html` |

Every push to `main` rebuilds the site.

## Run locally

```bash
bundle install
npx uglify-js assets/js/plugins/jquery.greedy-navigation.js assets/js/_main.js assets/js/theme.js -c -m -o assets/js/main.min.js
bundle exec jekyll serve
```

## Credits

Based on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template, a derivative of [Minimal Mistakes](https://mademistakes.com/work/minimal-mistakes-jekyll-theme/) by Michael Rose, under the MIT License (see `LICENSE`).
