# Academic Personal Website

This is a static academic homepage for a Computer Science PhD student.

## Edit Your Details

- Update name, affiliation, advisor, office, and email in `index.html`.
- Replace placeholder links for CV, Google Scholar, GitHub, papers, code, and slides.
- Swap `assets/research-banner.png` with a portrait or research image if desired.
- Edit publications, projects, teaching, and news directly in `index.html`.
- The visitor map uses ClustrMaps. Replace `REPLACE_WITH_YOUR_CLUSTRMAPS_ID`
  in `index.html` with the `d=` value from your own ClustrMaps embed code.

## Add a Technical Note

Place the PDF in `assets/notes/`. In the `technical-notes` section of
`index.html`, replace the “No notes posted yet.” paragraph with a link using
the note's title and exact filename. For example:

```html
<p><a href="assets/notes/note-title.pdf">Note Title (PDF)</a></p>
```

Add one paragraph per note and commit each PDF together with its link.

## Preview

Open `index.html` in a browser. No build step is required.
