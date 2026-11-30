# Advent Arcade — Operazione Natale

Sito statico per GitHub Pages. Protagonista: Agente Lovia. Il primo capitolo è il solo gioco implementato; gli altri richiedono approvazione.

## Pubblicazione
1. Accedi a GitHub con l'account `Mastro2`.
2. Crea un repository **pubblico** chiamato `advent-arcade`.
3. Carica nella radice i tre file `index.html`, `style.css`, `app.js` (non serve caricare la cartella esterna).
4. Apri **Settings → Pages → Build and deployment**, scegli **Deploy from a branch**, branch **main**, cartella **/(root)** e salva.
5. Dopo la pubblicazione visita `https://mastro2.github.io/advent-arcade/`.

## Link email
- Calendario: `https://mastro2.github.io/advent-arcade/`
- Capitolo 1: `https://mastro2.github.io/advent-arcade/#/giorno/01`

## Anteprima prima del 1 dicembre
`https://mastro2.github.io/advent-arcade/?preview=1#/giorno/01`
La modalità preview bypassa il blocco della data. Non è un sistema di protezione anti-accesso anticipato.

## Note
- Sblocco in base alla data nel fuso `Europe/Rome` e all'orologio del dispositivo.
- Progresso e punteggio salvati in localStorage: non si sincronizzano tra dispositivi e si perdono cancellando i dati del browser.
- Musica originale sintetizzata tramite Web Audio API: si avvia dopo il click su `♫ OFF` (vincolo dei browser). È una breve melodia natalizia originale, non una registrazione commerciale.
- I livelli 2–24 e l'epilogo 25 sono segnaposto e non sono giocabili.
- Per testare di nuovo dopo una vittoria: apri gli strumenti sviluppatore e rimuovi la chiave localStorage `advent_arcade_lovia_v1` (oppure usa una finestra privata nuova).
