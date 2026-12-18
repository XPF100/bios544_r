# BIOS 544 · flipped Carpentries-style mockup (weeks 1–3)

Each week = three files, named by topic (no week numbers or due dates inside, so weeks can be reordered):

| Piece | File | Format |
|---|---|---|
| Cheat sheet (read the week before, prints to 2 pages) | `cheatsheets/<slug>.qmd` | plain HTML |
| Live lesson (60 min, instructor runs code in webR) | `lessons/<slug>.qmd` | `live-html` (Quarto Live / webR) |
| Exercises (about 90 min, RStudio, upload to Canvas) | `exercises/<slug>.qmd` + `exercises/starters/<slug>-exercises.qmd` | page + downloadable starter |
| Answer key (not rendered into the site) | `instructor/<slug>-key.qmd` | render on your own machine |

Slugs built: `r-toolkit`, `ggplot-grammar`, `dplyr-basics`. The week order lives in `_quarto.yml` (sidebar) and `schedule.qmd`.

## Render

```bash
quarto render          # site into _site/
quarto preview         # webR needs a web server; open lessons through preview, not as files
```

Needs R with `knitr` (the lessons use `engine: knitr`). webR downloads `dplyr`, `ggplot2` and `NHANES` in the browser the first time a lesson page runs.
