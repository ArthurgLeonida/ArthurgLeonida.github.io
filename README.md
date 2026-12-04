# arthurgleonida.github.io

Personal homepage of Arthur Gislon Leonida. Plain HTML, CSS and a little inline JavaScript, no build step.

- `index.html`: the page, including the interactive edit viewer and the inline SVG diagrams.
- `style.css`: styles (light and dark follow the visitor's system setting).
- `images/edits/<edit>/`: `source.jpg`, `baseline.jpg` (DreamCatalyst) and `ours.jpg` for each edit in the viewer, taken from `docs/IEEE_Access_paper/images/<scene>/` (`original_*`, `DC_*`, `2D_*`).
- `images/method/`: the Storm Trooper render and its masks (instruction contrast, cross-attention, edit mask), coloured with viridis.
- `images/`: photo, CT figure, the full results figure (`teaser.jpg`) and the social preview (`og.jpg`).
- `cv.pdf`: public CV (no phone number), built from `cv_web.tex` outside this repository.

To add an edit to the viewer: put the three renders (same size) in `images/edits/<id>/`, then add a `chip` button in `index.html` with `data-id`, `data-w`, `data-h` (pixel size) and `data-prompt` (the exact instruction).

To update: edit `index.html`, open it in a browser to check, then commit and push. GitHub Pages serves the `main` branch.
