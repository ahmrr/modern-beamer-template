# Modern Beamer Template

A 16:9 LaTeX Beamer template with Open Sans text, navy slide headings, thin rules, and a Clemson University paw wordmark on the cover.

## Build

Run this from the repository root with a TeX distribution that includes Beamer, Open Sans (`opensans`), MLModern (`mlmodern`), and `microtype`.

```sh
latexmk -pdf main.tex
```

For Overleaf, upload the files with the `logo/` directory intact and select `main.tex` with pdfLaTeX.

## Customize

- Edit `main.tex` to set the title, presenter, and optional subtitle, affiliation, and date. Replace or duplicate the example frames as needed.
- Use `\usetheme{Modern}` in another Beamer document to reuse `beamerthemeModern.sty`. Keep the style file alongside the document or on your TeX search path.
- The title graphic is set with `\titlegraphic` in `main.tex`. Edit that command to replace the logo or remove it to omit the logo. The supplied logo is the Clemson University paw wordmark from the reference presentation.
