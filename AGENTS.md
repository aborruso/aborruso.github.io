# AGENTS.md

Come si pubblica questo sito e perché funziona così. Vale per chiunque ci lavori, persone o agenti.

## In breve

- Si scrivono i sorgenti (`.qmd`), si fa commit e push su `main`: al resto pensa GitHub.
- Se il post contiene codice Python o R da eseguire, prima va reso in locale e va committata anche la sua cartella in `_freeze/`.
- `docs/` non va rigenerata né committata per pubblicare.

## Come arriva online una pagina

1. Il push su `main` avvia il workflow `Quarto Publish` (`.github/workflows/publish.yml`).
2. Il workflow esegue `quarto render` e mette le pagine HTML nel branch `gh-pages`.
3. GitHub Pages serve il sito dalla radice di `gh-pages`.

Se il workflow fallisce, `gh-pages` non cambia e online resta la versione precedente. Per controllare: `gh run list --workflow publish.yml`.

## Post con codice: `_freeze/`

`freeze: auto` (in `posts/_metadata.yml` e `til/_metadata.yml`) salva in `_freeze/` i risultati dei blocchi di codice e li ricalcola solo se il sorgente del post cambia. `_freeze/` è versionata perché la CI non ha R né i `*.parquet` esclusi da git (circa 200 MB l'uno): riusa i risultati già calcolati invece di rieseguire il codice.

Quando si modifica un post con codice, anche solo nel testo:

```zsh
quarto render posts/<slug>/index.qmd
git add posts/<slug>/index.qmd _freeze/posts/<slug>
```

Per i TIL è lo stesso, con `til/` al posto di `posts/`. Senza questo passaggio la CI prova a rieseguire il codice, e fallisce se servono R o i parquet. Per i post di solo testo non serve.

La CI installa i moduli Python senza fissare le versioni: un aggiornamento può rompere il codice di un post quando viene rieseguito.

## `docs/`

È la cartella di output di `quarto render`. Nel repo ne resta una copia versionata, che fino al 18 dicembre 2026 era la sorgente di GitHub Pages; ora non è più servita online. Non va modificata a mano. Contiene in locale copie non tracciate dei parquet: mai `git add -A` o `git add docs`.

## Cosa è cambiato il 18 dicembre 2026

Prima GitHub Pages leggeva `main:/docs`, mentre il workflow pubblicava su `gh-pages` e falliva: un push dei soli sorgenti non aggiornava il sito. Il workflow è stato riparato (pandas 3 ha tolto `DataFrame.applymap`; `_freeze/` era esclusa da git) e la sorgente di Pages è passata a `gh-pages`.

Per tornare indietro:

```zsh
gh api -X PUT repos/aborruso/aborruso.github.io/pages -f 'source[branch]=main' -f 'source[path]=/docs'
```
