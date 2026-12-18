# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Cos'è

Sito web personale/blog di Andrea Borruso, generato con [Quarto](https://quarto.org). Sorgenti in `.qmd`/`.md`, contenuti in italiano (locale `it_IT.UTF-8`). Pubblicato su GitHub Pages (`https://aborruso.github.io`).

## Build e anteprima

```zsh
quarto render          # genera l'intero sito in docs/
quarto preview         # anteprima live con auto-reload
quarto render posts/<slug>/index.qmd   # rendi un singolo file
```

- Quarto è l'unico build system: nessun `package.json`, nessun `requirements.txt`. Le dipendenze Python per i post computazionali (`duckdb`, `pandas`, `altair`, `tabulate`, `humanize`, `nbformat`, `jupyter`) sono installate solo in CI (vedi `.github/workflows/publish.yml`); per rendere quei post in locale vanno installate a mano.
- La CI usa Quarto **1.7.32** — allineare la versione locale per evitare diff spurie.

## Pubblicazione

Il push su `main` fa scattare `.github/workflows/publish.yml`, che rende il sito e pubblica sul branch `gh-pages` (`quarto-actions/publish`). Non serve buildare a mano per pubblicare: basta committare i sorgenti e pushare.

## Struttura

- `_quarto.yml` — configurazione globale (navbar, tema `cosmo`, twitter-card/open-graph, `output-dir: docs`).
- `posts/` — articoli del blog. Ogni post è una sottocartella con `index.qmd` + eventuali risorse (immagini, dati).
- `til/` — "Today I Learned": appunti brevi, stessa struttura di `posts/`.
- `garage/` — esperimenti/pagine varie servite come resource.
- `index.qmd`, `blog.qmd`, `til.qmd` — home e pagine-listing (le ultime due generano automaticamente l'elenco dei post via `listing:`).
- `posts/_metadata.yml` e `til/_metadata.yml` — metadati ereditati da tutti i contenuti della cartella (autore di default, `freeze: auto`, banner del titolo).
- `include/` — snippet riusabili (`rss.html`, `_table-python.qmd`).
- `_extensions/` — estensioni Quarto (fontawesome, lightbox).
- `risorse/` — asset globali (favicon, immagini social); `images/` — immagini della home.

## docs/ è output generato

`docs/` è la cartella di output di Quarto (`output-dir: docs`), committata nel repo ma **rigenerata** a ogni `quarto render`. Non modificare mai i file in `docs/` a mano: vanno editati i sorgenti `.qmd`/`.md` e poi rigenerati.

## Aggiungere un post

1. Crea `posts/<slug>/index.qmd` (o `til/<slug>/index.qmd` per un TIL).
2. Front matter tipico:
   ```yaml
   ---
   title: "Titolo"
   description: "Sottotitolo"
   date: "YYYY-MM-DD"
   draft: false        # true = escluso dai listing e dalla pubblicazione
   categories: [duckdb, csv]
   image: cover.png    # opzionale, usata anche per twitter-card/open-graph
   ---
   ```
3. `draft: true` tiene il post fuori dalle pagine-listing finché non è pronto.

## freeze / _freeze

`freeze: auto` (in `_metadata.yml`) memorizza in `_freeze/` l'output dei blocchi di codice, così i post computazionali non vengono rieseguiti se il sorgente non cambia. `_freeze/` è versionata: la CI riusa quegli output, perché non ha R né i `*.parquet` esclusi da git. Dopo aver modificato un post con codice va reso in locale e va committata anche la sua cartella in `_freeze/`; se un post con codice non si aggiorna come atteso, l'output potrebbe essere congelato.

## Note operative

- `.gitattributes` forza `eol=crlf` su csv/md/json/geojson/xml: attenzione a non riscrivere quei file con LF.
- Alcuni file dati di grosse dimensioni (`*.parquet`, csv sotto `posts/duckdb-intro-csv/file/`) sono esclusi via `.gitignore`.
- I file `tmp*` sono ignorati sia da git sia dal render Quarto.
