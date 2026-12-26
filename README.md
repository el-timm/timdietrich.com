# timdietrich.com

The source of [timdietrich.com](https://timdietrich.com), served by GitHub Pages
from the `main` branch. Plain HTML, CSS and a little JavaScript, no build step.

| Path | What it is |
|---|---|
| `index.html`, `css/style.css`, `js/main.js` | The resume page |
| `im-the-commish/` | Product page for I'm the Commish, the fantasy sports app |
| `swimming/` | DQ U swimming page, with the TAC Second Hand downloads |
| `TAC/` | Redirect to `swimming/` |
| `images/` | Photos and logos, resized to the size the pages show them |

## Working on it

Open the pages through a local server rather than from `file://`, because the
sub-pages load CSS from the parent folder:

```bash
python3 -m http.server 8000
open http://localhost:8000/
```

Push to `main` and Pages rebuilds within a minute. Cache-bust a stylesheet by
bumping its `?v=` query in the page that loads it.

## TAC Second Hand downloads

The swimming page links to the latest TAC Second Hand build for Windows and
Mac. The binaries live on this repo's
[Releases](https://github.com/el-timm/timdietrich.com/releases), one release
per version, so the site stays small. `swimming/latest.js` carries the version,
date, file names, sizes and checksums, and the page reads it to fill in the
download buttons. Both are written by `scripts/publish.sh` in the Second Hand
repo; do not edit `latest.js` by hand.
