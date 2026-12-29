# Gestisco.IO

[![CI](https://github.com/AimDefix03/gestisco-io/actions/workflows/ci.yml/badge.svg)](https://github.com/AimDefix03/gestisco-io/actions/workflows/ci.yml)
[![Security](https://github.com/AimDefix03/gestisco-io/actions/workflows/security.yml/badge.svg)](https://github.com/AimDefix03/gestisco-io/actions/workflows/security.yml)

Gestionale web per negozi: catalogo, acquisti, magazzino e vendite. Backend in Spring Boot, frontend in React e TypeScript, database PostgreSQL.

![La dashboard di Gestisco.IO](https://giovanni-de-filippo.vercel.app/img/gestisco/dashboard.webp)

È partito da un [gestionale desktop in Java Swing](https://github.com/AimDefix03/gestionale-negozio-computer) che avevo scritto per un esame e che poi ho rifatto come applicazione web. Come funziona e perché l'ho fatto così è spiegato nel [caso di studio](https://giovanni-de-filippo.vercel.app/progetti/gestisco-io).

È ancora in sviluppo e non è pronto per la produzione. Per ora gestisce una sola azienda e un solo magazzino, gli incassi si registrano a mano e i documenti non hanno valore fiscale. Quello che manca è nella [roadmap](docs/ROADMAP.md).

## Cosa fa

| Area | Funzioni |
|---|---|
| Catalogo | Categorie gerarchiche, attributi, codici a barre, unità di misura e aliquote IVA per prodotto |
| Vendite | Vendita assistita, ordini cliente, conferma con riserva della merce, evasione e annullo |
| Acquisti | Ordini ai fornitori, ricezioni parziali, annullo del residuo |
| Magazzino | Registro dei movimenti, disponibilità, inventario fisico e rettifiche con approvazione |
| Incassi e resi | Registrazione degli incassi, storni, resi su più righe, rimborsi |
| Report | Indicatori, esportazioni in CSV, Excel e PDF |
| Accessi | Ruoli e permessi verificati dal server, sessioni revocabili, registro delle operazioni |

## Scelte tecniche

- I comandi critici sono idempotenti, così un doppio clic non crea due ordini.
- Quando un ordine viene confermato la merce resta riservata. Giacenza, quantità riservata e disponibilità sono valori separati, aggiornati in transazione e con lock.
- Permessi e vincoli li controlla sempre il backend. Il frontend si limita a nascondere i pulsanti che l'utente non può usare.
- Lo schema del database cambia solo con migrazioni Flyway.
- La sessione sta in un cookie `HttpOnly`, con protezione CSRF.

Le decisioni di architettura sono in [docs/DECISIONS](docs/DECISIONS).

## Tecnologie

- **Backend:** Java 17, Spring Boot, Spring Security, JPA/Hibernate, Spring Modulith, Flyway
- **Frontend:** React, TypeScript, Vite
- **Database:** PostgreSQL
- **Test:** JUnit, Vitest, React Testing Library, Playwright
- **Ambiente:** Docker Compose, Nginx, Prometheus, GitHub Actions

È un monolite modulare: i confini tra i moduli sono descritti in [docs/MODULE_BOUNDARIES.md](docs/MODULE_BOUNDARIES.md).

## Verificare il progetto

Servono JDK 17, Maven e Node.js 22 o superiore. Docker serve solo per le suite su PostgreSQL e per l'ambiente completo.

```bash
# backend
mvn -B verify

# frontend
cd web/frontend
npm ci
npm test
npm run typecheck
npm run build
```

Le altre suite sono in [docs/TESTING.md](docs/TESTING.md). Ogni modifica passa da una pull request con 12 controlli automatici obbligatori.

## Avvio

Seguire [Deployment](docs/DEPLOYMENT.md), [Configurazione](docs/CONFIGURATION.md) e [Gestione dei segreti](docs/SECRET_ROTATION.md). Non ci sono credenziali predefinite: il primo accesso va abilitato in modo esplicito su un ambiente nuovo.

## Documentazione

[Architettura](docs/ARCHITECTURE.md) · [Contratto API](docs/API_CONTRACT.md) · [Modello di dominio](docs/DOMAIN_MODEL.md) · [Sicurezza](docs/SECURITY.md) · [Manuale utente](docs/USER_MANUAL.md) · [Changelog](docs/CHANGELOG.md)

## Diritti

Copyright (c) 2026 Giovanni De Filippo. Tutti i diritti riservati: il codice è pubblico per consultazione, senza licenza open source. Dettagli in [NOTICE.md](NOTICE.md).
