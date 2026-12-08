# David Hernan Tardini — personal website

A responsive, single-page professional website for the existing GitHub Pages project site: <https://dhtardini.github.io/agile/>.

## Publish

1. Extract the website update package at the root of the `dhtardini/agile` repository.
2. Replace `index.html`, `css/styles.css`, and `js/scripts.js` with the included files.
3. Keep `assets/img/profile.jpg` and `assets/img/favicon.ico` in their existing locations. The package includes these current repository assets so the paths remain intact.
4. Commit and push to the `main` branch used by GitHub Pages.
5. After the Pages deployment completes, open <https://dhtardini.github.io/agile/> and check the page on desktop and mobile.

The site uses only relative paths for its local stylesheet, script and images, so it works from the `/agile/` project path. It uses direct email and external profile links rather than a contact form; GitHub Pages does not run the old PHP mail handler.
