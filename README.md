# abflow.it

Sito statico di AB Flow – Consulting & Digital.

## Prima della pubblicazione
1. In `index.html` sostituisci `IL_TUO_CODICE` con il codice del modulo Formspree (formspree.io → New form → copia l'ID dopo `/f/`).
2. Completa i segnaposto: `[IL TUO NUMERO]`, `[IN ATTIVAZIONE]` (partita IVA), `[La tua foto]`, il risultato della App Servizi.
3. In `privacy.html` completa `[DATA DI PUBBLICAZIONE]`, `[INDIRIZZO DELLO STUDIO]` e la partita IVA.

## Pubblicazione su Render
New → Static Site → questo repository → Build command: vuoto → Publish directory: `.`

## Dominio
Render → Settings → Custom Domains → aggiungi `abflow.it` e `www.abflow.it`, poi inserisci nel DNS del registrar i record A e CNAME indicati da Render.
