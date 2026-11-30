# diwata.io

This project is a small static prototype. The offering flow is in `pre-homepage.html`; the content homepage and its looping carousel are in `homepage.html`.

## Serve locally

From the project directory, start Python's built-in HTTP server:

```bash
cd /Users/nat/Code/diwata
python3 -m http.server 4173
```

Then open <http://localhost:4173/pre-homepage.html>. Submitting an intention takes you to <http://localhost:4173/homepage.html>; the intention is not stored or sent anywhere yet.

The homepage carousel content is currently defined in the `content` array in `homepage.html`. Each item carries its title, image, category, and destination so the array can later be replaced with CMS data. The category links currently point to `about.html`, `objects.html`, `thoughts.html`, and `learning.html`, which are destinations for future pages.

To stop the server, press `Ctrl+C` in the terminal.

The page and its background image are all loaded from this project directory, so no build step or package installation is required.

## Publish with GitHub Pages

The root `index.html` redirects visitors to `pre-homepage.html`. In the repository's **Settings → Pages**, choose **Deploy from a branch**, select the `main` branch and `/ (root)` folder, then save. GitHub Pages will publish the site at <https://natayie.github.io/diwata/>.
