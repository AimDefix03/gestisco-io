# Test

## Backend

```bash
cd web/backend
mvn -B verify
```

Usa H2 in memoria e controlla anche i confini tra i moduli (Spring Modulith). La versione di riferimento è Java 17.

## Frontend

```bash
cd web/frontend
npm ci
npm test
npm run typecheck
npm run typecheck:e2e
npm run build
```

## PostgreSQL

Servono Docker e qualche minuto.

```bash
scripts/db/verify-postgresql-suite.sh fast      # a ogni pull request
scripts/db/verify-postgresql-suite.sh nightly   # aggiunge i volumi grandi
```

La suite applica tutte le migrazioni su PostgreSQL 16 e prova quello che H2 non può dimostrare: lock, vendite e resi concorrenti, idempotenza, numerazione dei documenti. Verifica anche l'aggiornamento di database già popolati, partendo dalle versioni V14, V16 e V18.

Per un solo argomento:

| Argomento | Comando |
|---|---|
| Privilegi minimi degli utenti database | `scripts/db/verify-database-least-privilege.sh` |
| Aggiornamento da versioni precedenti | `scripts/db/verify-historical-fixtures.sh small upgrades` |
| Sessioni concorrenti | `scripts/db/verify-session-concurrency.sh` |
| Proprietà degli ordini | `scripts/db/verify-order-ownership.sh` |
| Idempotenza | `scripts/db/verify-idempotency-postgres.sh` |
| Annullamento degli ordini | `scripts/db/verify-order-cancellation-postgres.sh` |
| Riconciliazione dei pagamenti | `scripts/db/verify-financial-reconciliation-postgres.sh` |

Ogni script crea un container temporaneo e alla fine rimuove soltanto quello.

## Browser

```bash
scripts/e2e/run-mvp-gate.sh
scripts/ci/run-prod-like-verification.sh
```

Playwright lavora sull'ambiente completo in Docker, con Chromium (computer, tablet e telefono), Firefox e WebKit. Copre accesso, vendita, resi, scadenza della sessione, permessi e accessibilità con axe. In CI un test che passa solo al secondo tentativo conta come fallito.

## Sicurezza

```bash
scripts/security/verify-browser-security.sh http://127.0.0.1:8081
scripts/security/verify-login-rate-limit.sh http://127.0.0.1:8081
scripts/security/verify-registration-rate-limit.sh http://127.0.0.1:8081
```

Richiedono l'ambiente già avviato. Le scansioni delle dipendenze sono descritte in [SECURITY_SCANS.md](SECURITY_SCANS.md), i controlli automatici in [CI_CD.md](CI_CD.md).
