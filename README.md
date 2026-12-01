# drotiesel-web

Website of Drotiesel Wheelworks, wheel repair and wheelbuilding in Luxembourg.

## Preview

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish

Push to `main`. GitHub Pages serves the repository root.

## Files

- `index.html`, `legal.html`: the pages
- `assets/site.css`, `assets/site.js`: styles and the light/dark switch
- `assets/fonts/`: Archivo and IBM Plex (SIL Open Font License), served from this site
- `assets/img/`: the Drotiesel donkey, icons and the link preview image

Text marked with `class="todo"` is not final. The file `CNAME` sets the domain drotiesel.lu.

## Brand logos

The logo files are in `assets/partners/`. A brand without a logo file shows its name as text
(Abbey Bike Tools at this time: put the file there and replace the text tile in `index.html`).
