# Modern Beamer Template

A 16:9 LaTeX Beamer template with Open Sans text, navy slide headings, thin rules, and a Clemson University paw wordmark on the cover.

## Build

Run this from the repository root with a TeX distribution that includes Beamer, Open Sans (`opensans`), MLModern (`mlmodern`), and `microtype`. The example deck also uses TikZ and `booktabs`.

```sh
latexmk -pdf main.tex
```

For Overleaf, upload the files with the `logo/` directory intact and select `main.tex` with pdfLaTeX.

## Customize

- Edit `main.tex` to set the title, presenter, and optional subtitle, affiliation, and date. Replace or duplicate the example frames as needed.
- Use `\usetheme{Modern}` in another Beamer document to reuse `beamerthemeModern.sty`. Keep the style file alongside the document or on your TeX search path.
- The title graphic is set with `\titlegraphic` in `main.tex`. Edit that command to replace the logo or remove it to omit the logo. The supplied logo is the Clemson University paw wordmark from the reference presentation.

## Theorem environments

Use Beamer's `theorem`, `lemma`, `definition`, `example`, `corollary`, `fact`, `problem`, `solution`, and `proof` environments. The theme also defines `proposition`, which shares the theorem counter, and an unnumbered `remark`. Named statements accept an optional title such as `\begin{proposition}[Squared-error decomposition]`. The example deck demonstrates references with `\label` and `\ref` and an overlay that reveals a solution on the next click.
