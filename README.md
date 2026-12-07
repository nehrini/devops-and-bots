# DevOps and Bots

Source for the *Night Shift Engineering* blog, built with Jekyll and published with GitHub Pages.

## Layout

- `_posts/`: the free sample (Parts 1 and 2), published on the site.
- The book manuscript (Parts 3 onwards) is not kept in this repo, because the repo is public. `manuscript/` is listed in `.gitignore` and excluded from the Jekyll build, so it can't be committed or published by accident.
- `book.md`: the "becoming a book" page. Its `redirect_from` list sends every old post URL there.

To publish the site: in the repo's Settings > Pages, set the source to "Deploy from a branch", branch `main`, folder `/ (root)`.
