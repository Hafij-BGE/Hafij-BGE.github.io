# Hafij-BGE.github.io

Source of my personal site: <https://hafij-bge.github.io>

MSc student in Biomedical Technology at Dokuz Eylül University. Virology and vaccine development at
the bench; immunopeptidomics and protein machine learning on the computer.

## Pages

| File | Page |
|---|---|
| `index.html` | Home |
| `about.html` | About |
| `research.html` | Research |
| `publications.html` | Publications |
| `cv.html`, `cv.pdf` | CV |
| `contact.html` | Contact |

Plain HTML, CSS (`styles.css`) and JavaScript (`app.js`, `live.js`). No build step: GitHub Pages
serves the files as they are (`.nojekyll`).

## Research Log (`tracker/`)

An installable web app (PWA) for keeping a research log, served at
<https://hafij-bge.github.io/tracker/>. It signs in with Firebase, stores entries in Firestore
(`tracker/firestore.rules`) and has a read-only share view (`tracker/view.html`).

Updates prepared by Claude are encrypted with an owner code and committed to `tracker/updates/`;
the app decrypts and merges them. See [`tracker/tools/README.md`](tracker/tools/README.md).

`.well-known/assetlinks.json` links the site to the Research Log Android app.

## Local preview

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.
