# eZsign vs Adobe Sign Comparison Page

Static marketing page comparing eZsign to Adobe Sign, implemented from the Claude
Design handoff bundle (`Adobe Sign Comparison.html`).

## Files

- `index.html` / `Adobe Sign Comparison.html` — the page (identical copies)
- Self-contained: Cabin fonts and brand imagery are inlined as base64 data URLs
- One external dependency: Google Fonts (Material Symbols Outlined)

## Run locally

Open `index.html` directly in a browser, or serve the directory:

```sh
python3 -m http.server 8000
```

then visit http://localhost:8000/.

## Notes

The dev-only Tweaks panel from the design prototype (React + Babel runtime
controls for voice / accent / stage) was removed. The page ships with the
"combative" voice, "balanced" accent, and "night" stage as the default static
content.
