# Physics Foundation

A study website for foundation physics, with printable summaries. It covers three parts:

| Part | Summary (PDF) | Source (LaTeX) |
|---|---|---|
| Waves & Optics | [PDF](summaries/1_Waves_and_Optics.pdf) | [.tex](summaries/1_Waves_and_Optics.tex) |
| Special Relativity | [PDF](summaries/2_Special_Relativity.pdf) | [.tex](summaries/2_Special_Relativity.tex) |
| Quantum Mechanics | [PDF](summaries/3_Quantum_Mechanics.pdf) | [.tex](summaries/3_Quantum_Mechanics.tex) |

## What is on the site

- **Mind map:** the home page. Click a part to open its topics, then a topic to open its key results.
- **Topic pages:** 21 topics with 70 key results and their derivations, 47 worked examples with solutions, common mistakes, and where each idea shows up.
- **Problem search:** type a word such as *slit*, *clock* or *photon* to find the result you need.
- **Atlas:** the same ideas as a galaxy you can zoom into.

## Open the site

Download the repository (**Code → Download ZIP**), unzip it, and open `index.html` in a browser. You need an internet connection, because the formulas are drawn by [KaTeX](https://katex.org), which loads from a public address.

## What is in each folder

| Path | Contents |
|---|---|
| `index.html` | The website. Open this one. |
| `mindmap.html` | The mind map shown on the home page |
| `summaries/` | The three summaries, as PDF and LaTeX |
| `figures/` | The 21 figures (SVG for the site, PDF for LaTeX) and the script that draws them |
| `build/` | The script and templates that turn the summaries into the website |

## Change something

The `.tex` files are the master copy, so edit those and not `index.html`, which is overwritten by each build.

1. Edit a file in `summaries/`.
2. Rebuild the website. This needs Python 3 and [pandoc](https://pandoc.org).
   ```
   python3 build/build_site.py
   ```
3. Rebuild the PDF. Run it twice from inside `summaries/`.
   ```
   pdflatex 1_Waves_and_Optics.tex
   ```

To redraw the figures, run `python3 figures/make_figures.py`, which needs numpy, scipy and matplotlib.

## Sources

These are study notes written from lecture notes and textbooks, listed under *Sources* on the home page. The original books, notes and papers are not included in this repository.
