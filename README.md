# tfm-adversary-simulation-dfir-blueteam

## Build

### Requisitos (Arch/Omarchy)
```
sudo pacman -S --needed texlive-basic texlive-latexrecommended texlive-latexextra \
  texlive-fontsrecommended texlive-bibtexextra texlive-langspanish \
  texlive-plaingeneric texlive-publishers biber
```
> `texlive-plaingeneric` provee `tracklang.sty` (glosarios) y `texlive-publishers` provee `IEEEtran.bst` (bibliografía).
> `latexmk` viene en `texlive-binextra`.

### Compilar
```bash
# 1) Anexo ODS (gitignoreado; main.tex lo incluye vía \includepdf)
latexmk -pdf -interaction=nonstopmode -halt-on-error ods_etsinf_anexo.tex   # en ods_etsinf_latex/latex/

# 2) Memoria
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```
`latexmk` resuelve automáticamente bibtex + glosarios + refs. Si un intento previo falló, limpiar antes: `latexmk -c main.tex`.

Resultado: `main.pdf` (102 páginas).

## Atajos

`Ctr + Alt + j` muestra el codigo del .tex en el pdf

---
