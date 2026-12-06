# Changelog

## v1.0.2 (2026-12-07)

The format now declares that it needs biblatex-apa (`needs_tex` in `citation.toml`), so SlideMage checks for it when the format is installed and offers to install it where it is missing. Before, a TeX installation without biblatex-apa only failed when a deck was compiled ("Style 'apa' not found"). A new CI check compiles the format and its manual slides on a minimal TeX Live, through SlideMage's package compile check. The format itself is unchanged.

## v1.0.1 (2026-12-06)

Two slides for the SlideMage manual (Part C, "Your citation formats"): how to cite with APA 7 and what the citations look like, then the reference list, both pictures compiled by SlideMage on each computer with the installed format. SlideMage adds them to the manual when the format is installed and removes them when it is uninstalled. This release needs SlideMage 1.3 or later; older SlideMage keeps offering v1.0.0. The format itself is unchanged.

## v1.0.0 (2026-11-06)

First release: the APA 7 citation format for SlideMage 0.13.0 or later.

- `SlideMage_citation_apa.tex`: biblatex-apa (`style=apa`), which implements the 7th edition, adapted to SlideMage's slides (beamer's bibliography fonts and
  item icon, the footnote form of `\fullcite`).
- Tested with lualatex and biber on `@article`, `@book`, `@incollection`, `@report`, `@online` and a work with four
  authors, with `\parencite`, `\textcite`, `\cite` and `\fullcite` in a footnote.
