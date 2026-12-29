# Roadmap

Gestisco.IO è un gestionale per negozi in genere. Il primo settore su cui voglio provarlo è l'abbigliamento, che ha il problema più scomodo: taglie e colori dello stesso articolo.

## Fatto

- Catalogo con categorie, attributi, codici a barre, unità di misura e IVA per prodotto
- Vendita assistita, ordini cliente, incassi, resi e rimborsi
- Ordini ai fornitori, ricezione della merce e costo medio
- Movimenti di magazzino e inventario fisico con approvazione
- Ruoli, permessi, sessioni e registro delle operazioni

## Da fare, in ordine

1. Varianti di prodotto, con giacenza separata per taglia e colore
2. Cassa per la vendita al banco
3. Listini, stagioni e saldi
4. Riordino e scorta minima
5. Documenti stampabili e comunicazioni ai clienti
6. Importazione dei dati da altri gestionali
7. Scontrini telematici e fatture elettroniche, tramite un intermediario
8. Backup fuori dal server e avvisi automatici, prima di usarlo in un negozio vero

## Limiti attuali

- Una sola azienda e un solo magazzino
- Una sola giacenza per prodotto, quindi niente taglie e colori
- Quantità intere: niente vendita a peso o a misura
- Documenti simulati, senza valore fiscale
- Backup soltanto locale

La scelta del settore è motivata nella [decisione 0008](DECISIONS/0008-product-direction-generalist-core-apparel-pilot.md).
