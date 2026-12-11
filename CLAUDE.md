# Istruzioni per Claude

App personale di allenamento e alimentazione, pubblicata con GitHub Pages dal ramo `main` (cartella radice): https://ginotoretti114-ops.github.io/palestra/

- Nessuna build: un solo `index.html` con stile e script dentro, più `manifest.json`, `sw.js`, icone e caratteri nella radice. Si pubblica così com'è.
- È la copia pubblica dell'app fatta in Claude: nei testi niente riferimenti medici, e la pagina ha `noindex`. I dati dell'utente restano solo nel suo browser (`localStorage`, chiave `pplFit.v1`), mai nel repository.
- Lo stesso dominio ospita Tavolata (`/giochi/`, repository `giochi`): il service worker usa e cancella solo le cache che iniziano con `scheda-ppl-`. Quando cambiano i file, alzare il numero di `CACHE` in `sw.js`.
- L'app deve restare fuori da `/giochi/`: lì Android la aprirebbe dentro l'app Tavolata.
- Testi e interfaccia in italiano.
