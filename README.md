# My IT Journey (Jekyll + Chirpy)

An IT blog with a projects page, using the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) theme (MIT license, see `LICENSE`).

## Quick preview on Windows (no install)
Double-click `preview.bat`, or run `.\preview.bat` in Command Prompt. It opens a prebuilt copy of the site from `_preview\`.
The copy doesn't change when you edit files, and it needs an internet connection for fonts and icons.

## Publish on GitHub Pages
1. Create a repo named `your-github-username.github.io` and push these files to `main`.
2. In the repo go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. The included workflow (`.github/workflows/pages-deploy.yml`) builds and publishes on every push.
4. Edit `_config.yml` with your name, username and URL.

## Add content
- Post: new file in `_posts/` named `YYYY-MM-DD-title.md`, with `title`, `date`, `categories` and `tags` at the top.
- Project: new file in `_projects/`; copy the top section of an existing one.
- About page: `_tabs/about.md`.

## Run it live on your computer (optional, needs Ruby)
    bundle install
    bundle exec jekyll serve
Then open http://localhost:4000.
