## Cursor Cloud specific instructions

This is a static HTML/CSS/JS personal portfolio site (no build tools, no package manager, no backend).

### Running the dev server

Serve files locally with Python's built-in HTTP server:

```
python3 -m http.server 8080
```

Then open `http://localhost:8080/` in Chrome.

### Notes

- There is no `package.json`, `Gemfile`, or any dependency manifest. All JS libraries (jQuery, Poptrox, Scrolly, Scrollex, Skel) and fonts (Font Awesome) are vendored in `assets/`.
- `_config.yml` declares `theme: jekyll-theme-cayman` for GitHub Pages, but the site does not use Jekyll/Liquid templating — it is pure static HTML.
- There are no lint, test, or build commands. Validation is done by visual inspection in a browser.
- The `CNAME` file (`adhyyan.me`) is for GitHub Pages custom domain; irrelevant locally.
