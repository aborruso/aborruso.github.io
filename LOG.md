# LOG

## 2026-12-18

- Workflow `Quarto Publish`: corretto il post `duckdb-intro-csv` per pandas 3 (`applymap` rimosso, colonne di testo non più `object`)
- `_freeze/` ora versionata: la CI non ha R né i parquet esclusi da git e riusa gli output già calcolati
- Sorgente di GitHub Pages: da `main:/docs` a `gh-pages`, dove pubblica il workflow
- Aggiunto `AGENTS.md`: come si pubblica il sito; `CLAUDE.md` lo richiama
