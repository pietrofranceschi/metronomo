# Metronomo

Metronomo e accordatore per il telefono, come web app installabile (PWA).

- Metronomo: ruota l'anello per cambiare il tempo (1 tacca = 1 BPM), oppure usa i pulsanti −2 / +2 (tenendo premuto il tempo continua a cambiare). Tocca il centro per avviare o fermare.
- Accordatore: rileva la nota dal microfono; ruota l'anello per cambiare il La di riferimento (415–466 Hz).

## Installazione sul telefono

Apri https://pietrofranceschi.github.io/metronomo/ dal browser del telefono, poi:

- Android (Chrome): menu ⋮ → "Installa app" o "Aggiungi a schermata Home"
- iPhone (Safari): pulsante Condividi → "Aggiungi alla schermata Home"

Dopo la prima apertura funziona anche senza connessione.

## Come si aggiorna

Il sito è pubblicato da GitHub Pages direttamente dal branch `main` (cartella principale): ogni push su `main` viene pubblicato da solo in uno o due minuti.

1. Modifica i file (`index.html` per grafica e funzioni).
2. In `sw.js` aumenta il numero della cache, ad esempio `metronomo-v3` → `metronomo-v4`. Così il telefono scarta la versione vecchia salvata per l'uso offline.
3. Prova in locale, se vuoi:

   ```bash
   python3 -m http.server 8000
   ```

   e apri http://localhost:8000 nel browser (il microfono dell'accordatore funziona solo su `localhost` o `https`).
4. Pubblica:

   ```bash
   git add -A
   git commit -m "Descrizione della modifica"
   git push
   ```

5. Controlla lo stato della pubblicazione nella scheda **Actions** del repository (oppure con `gh api repos/pietrofranceschi/metronomo/pages --jq .status`, che deve dire `built`).

Sul telefono non serve reinstallare nulla: alla prima apertura con la rete l'app scarica la nuova versione. Se non la vedi subito, chiudi l'app del tutto e riaprila.

## File

| File | Contenuto |
|---|---|
| `index.html` | Tutta l'app: grafica, metronomo, accordatore |
| `sw.js` | Service worker: salva i file per l'uso offline (prima prova la rete, poi la cache) |
| `manifest.json` | Nome, colori e icone per l'installazione sul telefono |
| `icon-192.png`, `icon-512.png` | Icone dell'app |
