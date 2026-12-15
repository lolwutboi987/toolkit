# Hack Club Toolkit

Standalone source for the Toolkit website: landing page, submission guide, FAQ,
retro Notepad styling, and Glep window controls.

Extracted from `lolwutboi987/evanle.dev` at commit
`1b13df39dcd6df97c30349c48358a335a796d0c7`. The original website is unchanged.

This copy is independent: it has no canonical URL and no evanle.dev menu item.
The close button returns to hackclub.com.

## Edit

- `index.html`: landing page.
- `docs/index.html`: submission rules and FAQ.
- `toolkit.css`: shared Notepad theme.
- `docs/docs.css`: document layout and tables.
- `window.js` / `window.css`: minimize gag and homepage navigation.
- `glep.png` / `ASSETS.md`: image and source attribution.

## Preview

Run `python -m http.server 8000` from this directory, then open
`http://localhost:8000/`. There are no build dependencies.

## Hosting

Serve this directory as static files. Relative asset and navigation paths work
at a domain root or under a GitHub Pages project path. Add canonical and Open
Graph URLs once the site has a public URL.
