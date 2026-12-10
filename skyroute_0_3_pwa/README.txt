# SkyRoute 0.3 — fondamenta PWA

Questa versione mantiene la schermata e la barra inferiore approvate nella 0.2 e aggiunge:
- manifest PWA;
- icone dell'app;
- service worker con cache della struttura iniziale;
- predisposizione per installazione su Android/iPhone/PC quando pubblicata su un indirizzo HTTPS.

## Prova locale
Apri `index.html` per una prova nel browser. In apertura come file locale il service worker e l'installazione PWA non funzionano: è normale.

## Pubblicazione gratuita con GitHub Pages
1. Crea un repository GitHub chiamato `skyroute`.
2. Estrai tutti i file dello ZIP.
3. Carica `index.html`, `manifest.webmanifest`, `sw.js` e la cartella `icons` nella radice del repository.
4. In GitHub: Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.
5. Attendi la pubblicazione e apri l'indirizzo HTTPS generato.

Su Android, apri il sito con Chrome e usa il menu ⋮ → Aggiungi a schermata Home / Installa app.
Su iPhone, apri il sito con Safari → Condividi → Aggiungi alla schermata Home.

## Stato delle funzioni
Questa è una base tecnica: schermate e interazioni già presenti restano dimostrative. Non ci sono ancora database, account, sincronizzazione cloud, mappe reali o calcoli aeronautici.
Il service worker memorizza la struttura dell'app per riaprirla offline; non è ancora un sistema di salvataggio dei voli o dei dati personali.
