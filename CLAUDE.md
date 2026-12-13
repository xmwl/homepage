# savylacombe.com

Static site served by GitHub Pages from the `gh-pages` branch. This repo is public.

## The Work page lives elsewhere
The Work section is a separate private repo (`work-site`, usually checked out next to this one) deployed on Vercel at https://work.savylacombe.com behind a server-side password. Never put work content, work images or the password in this repo.

The work site loads these files from this repo's live site, so a change here also changes the work site:
- `css/custom.css`, including the `.gate*` and `.work*` styles, which only the work site uses. Don't delete them as unused.
- `js/site.js` (theme toggle)
- `js/lightbox.js` (image previews; only the work site uses it)
- `assets/favicon.png`

When changing any of these, check the work site too, and if `work-site` is in the session, make matching edits there in the same change.
