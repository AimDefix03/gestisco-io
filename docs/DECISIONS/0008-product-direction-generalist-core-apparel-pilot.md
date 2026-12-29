# ADR 0008 - Un gestionale per tutti i negozi, provato prima nell'abbigliamento

## Stato

Accettata il 2026-10-24.

## Contesto

Ordini, acquisti, magazzino, incassi e resi funzionano, ma un negozio non potrebbe ancora usare Gestisco.IO come programma principale: mancano cassa, varianti, documenti stampabili e adempimenti fiscali. Il progetto è nato per un negozio di computer e il catalogo aveva ancora due categorie fisse nel codice.

## Decisione

- Le funzioni restano generiche e si configurano: varianti, non taglie. Nessuna copia del codice per singolo cliente.
- Il settore di prova è l'abbigliamento, e decide l'ordine dei lavori.
- All'inizio ogni cliente avrà la propria istanza, come previsto dall'[ADR 0005](0005-multi-tenant-isolation-strategy.md).
- Scontrini e fatture elettroniche passeranno da un intermediario ([ADR 0006](0006-privacy-retention-einvoicing-boundaries.md)).

## Alternative scartate

- **Solo negozi di informatica:** è l'origine del progetto, ma il mercato è troppo stretto.
- **Affiancarlo al registratore di cassa, senza parte fiscale:** più rapido, ma obbliga a registrare ogni vendita due volte.
- **Aggiungere subito riordino e importazioni:** sarebbero costruiti su una sola giacenza per prodotto, quindi da rifare con le varianti.

## Conseguenze

Le varianti vengono prima di cassa, acquisti stagionali ed etichette. Backup esterno e avvisi restano obbligatori prima dell'uso in un negozio vero.
