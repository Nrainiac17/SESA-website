# SESA Website

Single-page site for the Software Engineering Students Association (SESA), VIT Pune. Academic year 2026–27.

## Run it

Open `SESA_readable.html` in a modern browser. There is no build step or install.

To serve it locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/SESA_readable.html
```

Three.js (r128) and the Geist fonts load from CDNs, so those need an internet connection.

## What's on the page

- About, impact numbers, projects, Hall of Heroes and events
- Join form that makes a mission boarding pass
- Interactive terminal and command palette (Ctrl+K / ⌘K)
- "Meet the crew" with team filters
- Partners and fundraising
- Space map, 3D effects and an admin panel

## Editing content

Everything is in the one HTML file. Search for these names:

| To change | Look for |
|---|---|
| Committee members | `MEM` |
| Team filter names | `ROLES` |
| Projects | `PROJ` |
| Hall of Heroes | `HER` |
| Theme colours | `:root` |

A member entry looks like this:

```js
{ g: 'Technical', r: 'Technical Head', n: 'Full Name', b: 'TY-CESE-C' }
```

`g` is the team (must match a name in `ROLES`), `r` the designation, `n` the name and `b` the branch. Separate entries with commas. A missing comma stops the whole script.

## Hosting

Upload the file to any static host, such as GitHub Pages or Netlify, and rename it to `index.html`.

## Before you publish

- The admin PIN is visible in the page source. Do not rely on it to protect private data.
- Do not add phone numbers or other personal contacts to the page.
- Browser storage keeps theme and other settings on each visitor's own device; it is not shared between visitors.
