# Manuale utente operativo

## Scopo

Questo manuale descrive l'uso della web app Gestisco.IO per super admin, admin, dipendenti e clienti.

Le procedure fanno riferimento alle funzionalita effettivamente disponibili nella versione corrente. La precedente applicazione Java Swing non fa parte del flusso operativo descritto.

Il gestionale produce documenti simulati per finalita operative e dimostrative. Non invia fatture elettroniche, non comunica con il Sistema di Interscambio e non certifica adempimenti fiscali, contabili, legali o GDPR.

## Accesso

### Login

1. Aprire l'indirizzo comunicato dall'amministratore del sistema.
2. Selezionare `Login`.
3. Inserire username e password.
4. Premere `Accedi`.

Ruolo e permessi vengono determinati dal backend in base all'account autenticato; l'utente non li dichiara durante il login.

Tentativi di accesso errati ripetuti possono produrre un blocco temporaneo. Non continuare a provare password casuali: attendere il termine indicato dal messaggio oppure contattare un amministratore.

### Registrazione pubblica

La registrazione pubblica permette di creare esclusivamente un account `Cliente`. Gli account dipendente e admin vengono creati dal flusso amministrativo autorizzato; un nuovo admin puo essere creato soltanto da un super admin autenticato.

La password deve:

- avere almeno 8 caratteri;
- contenere una lettera maiuscola;
- contenere una lettera minuscola;
- contenere un numero;
- contenere un carattere speciale;
- non essere troppo simile allo username.

L'indicatore di robustezza compare durante registrazione e creazione account, non durante il login.

### Sessione e rinnovo

La sessione scade comunque dopo 45 minuti e viene chiusa anche dopo 30 minuti di inattivita. L'orario di scadenza assoluta e visibile nell'area sessione del workspace.

Quando la sessione non e piu valida:

1. il gestionale mantiene aperta la schermata corrente;
2. compare la finestra `Riconferma accesso`;
3. inserire nuovamente la password;
4. premere `Rinnova sessione`;
5. verificare l'esito dell'operazione prima di ripeterla.

Il rinnovo sostituisce la sessione: quella precedente non e piu utilizzabile. Se la sessione e gia scaduta, il gestionale verifica nuovamente le credenziali e apre una nuova sessione mantenendo la schermata corrente.

Se era in corso un'operazione sensibile, il backend non la completa con una sessione scaduta. Dopo il rinnovo controllare lo stato dei dati e inviare nuovamente l'operazione solo se non risulta gia registrata.

Usare `Logout` al termine del lavoro, soprattutto su dispositivi condivisi. Ricaricare la pagina, aprire un link o una nuova scheda mantiene la sessione; chiudere il browser la termina, e la sessione scade comunque dopo 45 minuti o 30 di inattivita.

## Navigazione del workspace

La barra superiore e organizzata in menu orizzontali:

- `Workspace`: Dashboard, Catalogo prodotti e Anagrafiche quando autorizzate;
- `Operazioni`: Magazzino, Ordini cliente, Ordini fornitore, Documenti e Report secondo i permessi;
- `Amministrazione`: Account, Configurazione azienda, Monitoraggio e Audit log;
- `Sessione`: aggiornamento dati e logout.

Ogni voce aperta crea una scheda nel workspace. E possibile passare da una scheda all'altra o chiuderla senza uscire dalla sessione. Il comando `Aggiorna dati` ricarica le informazioni operative dal server.

Ogni sezione ha un proprio indirizzo nella barra del browser, per esempio `/catalogo`, `/magazzino` o `/amministrazione/audit`; ordini cliente, ordini fornitore e inventari fisici aperti hanno un indirizzo di dettaglio (`/ordini/<codice>`, `/acquisti/<codice>`, `/magazzino/inventari/<numero>`). I tasti indietro e avanti del browser ripercorrono sezioni e dettagli aperti e un indirizzo puo essere salvato nei preferiti o condiviso con un collega autorizzato. Ricaricare la pagina o aprire un link riapre direttamente l'indirizzo richiesto finche la sessione e valida; se e scaduta, dopo l'accesso il gestionale riapre l'indirizzo richiesto. Un indirizzo sconosciuto mostra `Pagina non trovata`; una sezione non consentita al profilo mostra `Sezione non disponibile`, e il server rifiuta comunque i dati non autorizzati. All'uscita il gestionale torna all'indirizzo iniziale, cosi l'utente successivo non riapre la pagina del precedente.

Le schede possono essere percorse da tastiera con `Freccia sinistra`, `Freccia destra`, `Home` ed `End`. I menu si aprono con `Invio` o `Spazio` e si chiudono con `Escape`; dopo la chiusura il focus torna al controllo di origine. I dialog mantengono il focus al proprio interno fino alla conferma o all'annullamento.

I form operativi conservano una bozza per vista ed entita nella sessione del browser. Un punto accanto al titolo della scheda segnala dati non completati. Se si cambia vista, anche con il tasto indietro del browser, si chiude la scheda, si esce dal gestionale o si chiude la pagina, il sistema chiede conferma senza perdere automaticamente la bozza. Le password non vengono salvate nelle bozze. Il salvataggio e locale al browser e non sostituisce la registrazione del comando sul server.

## Ruoli e responsabilita

| Funzione | Super admin | Admin | Dipendente | Cliente |
| --- | --- | --- | --- | --- |
| Consultare catalogo e dashboard | Si | Si | Si | Si |
| Gestire prodotti | Si | Si | Si | No |
| Gestire magazzino | Si | Si | Si | No |
| Consultare anagrafiche | Si | Si | Si | No |
| Gestire anagrafiche | Si | Si | Si | No |
| Consultare e gestire ordini fornitore | Si | Si | Si | No |
| Consultare ordini | Tutti | Tutti | Tutti | Solo propri |
| Confermare ordini | Si | Si | Si | Solo propri |
| Evadere ordini | Si | Si | Si | No |
| Annullare ordini | Si | Si | Si | Solo proprie bozze |
| Registrare incassi | Si | Si | Si | No |
| Richiedere resi | Si | Si | Si | Solo propri ordini |
| Gestire e rimborsare resi | Si | Si | Si | No |
| Gestire documenti simulati | Si | Si | Si | No |
| Consultare ed esportare report | Si | Si | Si | No |
| Gestire account dipendente/cliente | Si | Si | No | No |
| Creare o eliminare admin | Si | No | No | No |
| Configurare azienda, IVA e numerazioni | Si | No | No | No |
| Consultare monitoraggio e audit | Si | Si | No | No |

Il frontend nasconde le funzioni non autorizzate. Il backend verifica comunque ogni permesso e rifiuta richieste non consentite.

## Dashboard

La Dashboard offre una sintesi di:

- prodotti presenti;
- valore potenziale di vendita, che non e una valorizzazione contabile dell'inventario;
- scorte basse ed esaurite;
- ordini in bozza, confermati, evasi e annullati;
- incassato lordo, rimborsato o stornato e incassato netto;
- ordini recenti;
- movimenti di magazzino recenti.

I dati mostrati dipendono dal ruolo. Per aggiornare la sintesi usare il comando di aggiornamento nella barra del workspace.

## Catalogo prodotti

### Ricerca e consultazione

Usare i filtri per cercare per codice, nome, brand, tipo, categoria e stato stock. La scheda di dettaglio mostra dati del prodotto, movimenti recenti e ordini collegati quando consentito.

### Creazione prodotto

1. Aprire `Workspace` e `Catalogo prodotti`.
2. Compilare codice, nome, categoria, brand, tipo prodotto, quantita, prezzo, sconto e descrizione.
3. Compilare `Utilizzo opzionale` solo quando utile.
4. Premere `Crea prodotto`.

Il codice identifica stabilmente il prodotto. Scegliere un codice coerente prima di utilizzare l'articolo negli ordini.

### Codice a barre e unita di misura

Nel form del prodotto il campo **Codice a barre** accetta l'EAN stampato sull'etichetta del fornitore o un codice interno (lettere, cifre, punto, trattino). Un EAN digitato male viene rifiutato perche la cifra di controllo non torna, e lo stesso codice non puo appartenere a due prodotti. L'**unita di misura** indica come si vende l'articolo, per esempio a paio per le calzature; il form offre le unita attive. Cercando nel catalogo un codice a barre completo si trova il prodotto corrispondente.

### Unita di misura

Chi gestisce i prodotti trova il riquadro **Unita di misura** nella colonna laterale del catalogo, con le unita disponibili e quanti prodotti usano ciascuna. Per aggiungerne una (per esempio Rotolo, simbolo rot) indicare codice, nome e simbolo; il codice usa lettere, cifre e trattino basso e non si modifica dopo la creazione. Nome e simbolo si possono correggere in ogni momento. Un'unita non piu usata si disattiva: i prodotti che la hanno la conservano, mentre i nuovi prodotti possono scegliere solo unita attive. Il **Pezzo** e l'unita base, assegnata ai prodotti creati senza indicare l'unita, e non si puo disattivare.

Le quantita sono sempre numeri interi: il gestionale non vende a peso o a misura. Chi non usa chilogrammo, metro e litro puo disattivarli da questo riquadro.

### Aliquota IVA del prodotto

Il campo **Aliquota IVA** del form prodotto indica l'IVA applicata alla vendita: 22%, 10%, 5%, 4% oppure Esente. Lasciando **Predefinita** il prodotto usa l'aliquota predefinita dell'azienda. Il prezzo resta IVA inclusa. L'aliquota viene fotografata sulla riga dell'ordine: cambiarla in seguito non modifica ordini e documenti gia creati. Verificare con il proprio consulente l'aliquota corretta di ciascun articolo.

### Categorie

Chi gestisce i prodotti trova il riquadro **Categorie** nella colonna laterale del catalogo. Si possono creare categorie fino a tre livelli (per esempio Abbigliamento, poi Pantaloni, poi Jeans), rinominarle, spostarle sotto un'altra categoria e disattivarle. Il codice di una categoria non si modifica dopo la creazione. Una categoria in uso non si elimina: si disattiva, e i prodotti che la usano la mantengono; i nuovi prodotti possono usare solo categorie attive. Filtrando il catalogo o il report di magazzino per una categoria si vedono anche i prodotti delle sue sottocategorie.

### Attributi

Il riquadro **Attributi**, sotto le categorie, permette di definire informazioni descrittive come materiale, vestibilita o stagione, senza modificare il programma. Un attributo e un **elenco di valori** (per esempio Cotone, Lino) oppure un **testo libero**, e puo valere per tutti i prodotti o solo per una categoria e le sue sottocategorie. Nel modulo prodotto compaiono soltanto gli attributi attivi validi per la categoria scelta; cambiando categoria, i valori che non valgono piu vengono tolti al salvataggio. Codice e tipo non si modificano dopo la creazione; una voce dell'elenco ancora usata da qualche prodotto non si toglie. Un attributo non piu necessario si disattiva: non si assegna piu ai nuovi prodotti, i valori gia salvati restano visibili nel dettaglio come storico. Nel catalogo e nel report di magazzino i filtri **Attributo** e **Valore attributo** cercano la voce esatta per gli elenchi e il testo contenuto per gli attributi liberi; gli export CSV ed Excel aggiungono una colonna per ogni attributo attivo, il PDF una colonna riassuntiva. Gli attributi non sostituiscono taglie e colori, che arriveranno con le varianti.

### Modifica, disattivazione ed eliminazione

- `Modifica` aggiorna l'anagrafica del prodotto.
- Il codice non puo essere cambiato dopo che il prodotto e stato usato in un ordine.
- `Disattiva` mantiene il prodotto nello storico ma impedisce nuovi acquisti.
- L'eliminazione e bloccata se il prodotto e collegato a ordini o ha quantita riservata.
- Per prodotti storici usare la disattivazione invece dell'eliminazione.

Per correggere una differenza di giacenza usare il workflow di inventario fisico. La rettifica diretta non e ammessa perche salterebbe conteggio, separazione dei ruoli e approvazione.

## Magazzino

### Registrare un movimento

1. Aprire `Operazioni` e `Magazzino`.
2. Selezionare il prodotto.
3. Scegliere `Carico` o `Scarico`.
4. Inserire una quantita positiva.
5. Scrivere una causale verificabile.
6. Premere `Registra movimento`.

Lo scarico non puo rendere negativa la disponibilita. La tabella movimenti puo essere filtrata per testo, tipo e prodotto.

Il movimento `Reso cliente` viene generato dal workflow di ricezione reso. Non deve essere sostituito con un carico manuale, altrimenti si perde il collegamento operativo con il reso.

### Eseguire un inventario fisico

1. Aprire `Operazioni` e `Magazzino`, quindi `Nuovo inventario`.
2. Inserire il motivo e scegliere esplicitamente i prodotti oppure l'intero catalogo.
3. Per ogni riga registrare la quantita realmente contata e, quando utile, una nota su posizione o verifica svolta.
4. Controllare teorico, riservato e differenza; quando tutte le righe sono complete usare `Invia per approvazione`.
5. Un admin diverso dall'operatore che ha inviato il conteggio verifica le differenze, inserisce la motivazione e approva oppure annulla la sessione.
6. Dopo l'approvazione verificare giacenza prima/dopo, movimenti compensati e collegamento al movimento magazzino.

Vendite, carichi e scarichi possono continuare durante il conteggio. Il sistema conserva la differenza osservata e la applica alla giacenza disponibile al momento dell'approvazione, senza cancellare i movimenti intermedi. Se la rettifica ridurrebbe la giacenza sotto lo stock riservato, l'approvazione viene bloccata e la sessione resta da verificare.

Non ripetere l'approvazione dopo un timeout con una nuova intenzione: il comando usa una chiave idempotente e il client mantiene lo stesso intento finche riceve un esito definitivo.

## Anagrafiche

Il modulo contiene clienti e fornitori strutturati.

### Creazione o modifica

1. Aprire `Workspace` e `Anagrafiche`.
2. Scegliere il tipo `Cliente` o `Fornitore`.
3. Inserire codice e nome o ragione sociale.
4. Compilare soltanto dati fiscali e di contatto verificati.
5. Premere `Crea anagrafica` oppure `Salva modifiche`.

La disattivazione conserva lo storico e impedisce l'uso operativo futuro. Evitare dati fiscali inventati: i documenti simulati copiano una fotografia dell'anagrafica disponibile al momento della generazione.

## Ordini fornitore

### Creare e inviare un ordine

1. Verificare che il fornitore sia censito, attivo e di tipo `Fornitore`.
2. Aprire `Operazioni` e `Ordini fornitore`.
3. Selezionare il fornitore, indicare la data prevista e aggiungere una o piu righe prodotto con quantita e prezzo concordato.
4. Salvare la bozza e verificarne totale, righe e date.
5. Usare `Invia ordine` soltanto quando i dati sono confermati: dopo l'invio gli snapshot proteggono lo storico.

### Registrare una ricezione merce

1. Aprire il dettaglio di un ordine `Inviato` o `Parzialmente ricevuto`.
2. Inserire per ogni riga la quantita effettivamente riscontrata, senza superare il residuo mostrato.
3. Verificare il costo unitario effettivo proposto dal prezzo concordato e modificarlo soltanto usando il documento di consegna come evidenza.
4. Scrivere una causale verificabile e confermare la ricezione.
5. Controllare quantita, residuo, scostamento di costo, stato `Movimento registrato` e giacenza aggiornata prima di ripetere il comando.

La conferma aggiorna ordine, giacenza fisica, ledger e costo nella stessa transazione. Ricezioni parziali successive aggiornano la media ponderata; un retry con la stessa chiave non duplica il carico. Le unita storiche prive di costo restano indicate come non valorizzate e non devono essere corrette inventando un costo o usando il prezzo di vendita.

Se il residuo non deve piu arrivare, usare `Annulla residuo` e indicare una motivazione. Le quantita gia ricevute e lo storico restano conservati. Un ordine completamente ricevuto o annullato non accetta altre ricezioni.

## Ordini

### Ciclo ordine

Il ciclo standard e:

```text
Bozza -> Confermato -> Evaso
  |          |
  +----------+-> Annullato
```

- `Bozza`: ordine creato, stock non ancora impegnato.
- `Confermato`: il sistema riserva lo stock necessario.
- `Evaso`: la merce viene scaricata fisicamente dalla giacenza.
- `Annullato`: l'ordine non prosegue; le prenotazioni ancora presenti vengono liberate.

### Acquisto cliente

1. Aprire il Catalogo.
2. Aggiungere al carrello prodotti attivi e disponibili.
3. Selezionare il metodo di pagamento: carta, bonifico bancario o contanti.
4. Completare il checkout per creare l'ordine in bozza.
5. Aprire `Operazioni` e `Ordini`.
6. Confermare il proprio ordine per riservare lo stock.

Il cliente vede esclusivamente i propri ordini. Puo annullare una propria bozza, ma non puo evadere ordini, registrare incassi o gestire rimborsi.

### Gestione ordine da parte dello staff

1. Cercare l'ordine per codice, cliente o metodo di pagamento.
2. Usare `Conferma` per riservare lo stock di una bozza.
3. Usare `Evadi` solo dopo avere verificato la disponibilita e la consegna operativa.
4. Usare `Annulla` solo per ordini in bozza o confermati.
5. Aprire `Operazioni` per consultare pagamenti e resi.

Prima di ripetere un comando dopo un errore o una sessione scaduta, aggiornare l'ordine e verificarne lo stato.

## Pagamenti

Il gestionale registra movimenti finanziari interni; non esegue addebiti bancari o transazioni con provider di pagamento.

### Registrare un incasso

1. Aprire le operazioni di un ordine confermato o evaso.
2. Verificare totale, incassato, rimborsato e residuo.
3. Inserire un importo non superiore al residuo.
4. Aggiungere riferimento e causale.
5. Premere `Registra incasso`.

Sono supportati incassi parziali. Ogni incasso produce un movimento immutabile nel ledger dell'ordine.

## Resi e rimborsi

Il ciclo reso e:

```text
Richiesto -> Approvato -> Ricevuto -> Parzialmente rimborsato -> Rimborsato
     |
     +-> Rifiutato
```

### Richiedere un reso

1. Aprire le operazioni di un ordine evaso.
2. Verificare per ogni prodotto la quantita ordinata, quella gia restituita o impegnata e il residuo ancora restituibile.
3. Inserire una quantita positiva su una o piu righe prodotto; lasciare a zero le righe escluse dalla richiesta.
4. Inserire una motivazione verificabile riferita all'intera richiesta.
5. Premere `Richiedi reso` una sola volta.

Il cliente puo richiedere resi solo sui propri ordini.

Il form viene svuotato soltanto quando il server conferma che il reso e stato salvato. Se compare un errore, oppure un avviso che richiede verifica, non reinserire subito i dati: aggiornare il dettaglio ordine e controllare lo stato della richiesta prima di ripetere il comando.

### Gestire un reso

1. Verificare ordine, articoli e motivazione.
2. Approvare oppure rifiutare aggiungendo una nota di revisione nel pannello dello specifico reso; la nota non viene condivisa con altri resi dello stesso ordine.
3. Dopo l'effettivo rientro della merce, usare `Registra ricezione`.
4. Verificare il movimento automatico di reintegro magazzino.
5. Preparare e registrare il rimborso, anche parziale, senza superare il valore rimborsabile.
6. Consultare nel reso il ledger rimborsi e verificare codice transazione, importo, riferimento, causale, operatore e data.

Non registrare la ricezione prima del rientro fisico della merce. Il rimborso e consentito soltanto dopo la ricezione e non puo superare gli importi effettivamente incassati e rimborsabili.

## Documenti simulati

Prima di creare un documento, il super admin deve completare ragione sociale, identificativo fiscale, indirizzo, CAP, citta, provincia, paese e fuso orario nella configurazione aziendale. Il fuso determina l'anno della numerazione e non puo essere cambiato dopo il primo documento.

### Fattura simulata

1. Verificare che l'ordine sia evaso.
2. Dalla tabella Ordini premere `Fattura`.
3. Controllare il documento nella sezione `Documenti`.

Per ogni ordine puo esistere una sola fattura simulata. Il documento conserva snapshot di azienda, cliente e righe ordine con la rispettiva aliquota IVA, e un riepilogo con imponibile e imposta per ciascuna aliquota. Nella tabella Documenti un documento con piu aliquote riporta `IVA mista` seguito dall'elenco delle aliquote.

### Nota credito simulata

1. Aprire `Operazioni` e `Documenti`.
2. Inserire un motivo preciso nel campo dedicato.
3. Individuare la fattura simulata.
4. Premere `Nota credito`.

Per lo stesso ordine puo essere creata una sola nota credito simulata. La funzione non sostituisce una procedura fiscale reale.

## Report ed esportazioni

### Report vendite

1. Aprire `Operazioni` e `Report`.
2. Selezionare `Vendite`.
3. Impostare intervallo date e stato ordine.
4. Verificare valore ordini, incassato, rimborsato, netto e residuo.
5. Consultare dettaglio ordini e prodotti principali.

### Report magazzino

1. Selezionare `Magazzino` nella pagina Report.
2. Filtrare per testo, categoria, stock e stato prodotto.
3. Verificare giacenza fisica, riservata, disponibile, valore potenziale di vendita, valore noto a costo e copertura.

Il valore potenziale usa quantita fisica e prezzo di vendita scontato corrente. Il valore noto a costo usa soltanto le unita coperte da ricezioni valorizzate; il margine potenziale confronta tale quota con il prezzo corrente. Sono indicatori gestionali, non valori contabili, costo del venduto, utile o margine consuntivo.

I report possono essere esportati in `CSV`, `Excel` e `PDF`. Il periodo vendite non puo superare cinque anni e ogni esportazione e limitata a 10.000 righe. Le esportazioni sono registrate nell'audit log.

I file contengono dati aziendali: conservarli e condividerli secondo le policy dell'organizzazione.

## Gestione account

La sezione Account e disponibile a super admin e admin.

### Creazione account

1. Inserire username e password forte.
2. Selezionare il ruolo consentito.
3. Inserire la password dell'account attualmente autenticato in `Password sessione`.
4. Premere `Crea account`.

Un admin puo creare dipendenti e clienti. Solo il super admin puo creare un altro admin. Il super admin iniziale viene creato tramite configurazione protetta dell'ambiente, non tramite registrazione pubblica.

### Eliminazione account

- Nessun utente puo disabilitare o modificare amministrativamente il proprio account durante la sessione attiva.
- Un super admin e protetto dall'eliminazione tramite interfaccia.
- Un admin non puo eliminare un altro admin.
- Solo il super admin puo disabilitare, riabilitare, resettare o cambiare ruolo a un account admin.
- La password della sessione e richiesta per le operazioni amministrative sensibili sugli account.

Verificare sempre identita e ruolo prima di confermare l'operazione.

## Configurazione azienda

Questa sezione e riservata al super admin.

1. Inserire esclusivamente dati reali dell'organizzazione.
2. Configurare aliquota IVA predefinita.
3. Configurare prefissi fattura e nota credito.
4. Scegliere il numero di cifre del progressivo.
5. Controllare l'anteprima.
6. Premere `Salva configurazione`.

I nuovi documenti copiano questi dati come snapshot. I documenti gia creati non vengono riscritti. Prefissi e lunghezza della numerazione non possono essere modificati dopo il primo documento del relativo esercizio.

## Monitoraggio e audit

Super admin e admin possono consultare:

- stato applicazione e database;
- latenza database;
- sessioni attive e blocchi login;
- utilizzo memoria e runtime;
- errori API recenti con codice richiesta;
- eventi sensibili warning e critical;
- audit log filtrabile per testo, categoria e severita.

Quando un utente segnala un errore, annotare il `Codice richiesta` mostrato dal frontend e cercarlo nel Monitoraggio o nell'Audit log. Non chiedere all'utente di comunicare password o token.

## Procedure consigliate per ruolo

### Super admin

1. Completare e verificare la configurazione aziendale.
2. Creare gli admin strettamente necessari.
3. Verificare ruoli, account e separazione delle responsabilita.
4. Controllare periodicamente monitoraggio e audit.
5. Verificare backup e restore con l'amministratore tecnico.

### Admin

1. Controllare dashboard e anomalie.
2. Gestire account dipendente e cliente.
3. Verificare catalogo, ordini, incassi, resi e documenti.
4. Consultare report e audit per riconciliare le operazioni.
5. Segnalare al super admin modifiche di configurazione aziendale necessarie.

### Dipendente

1. Controllare scorte e ordini aperti.
2. Registrare movimenti con causali verificabili.
3. Confermare ed evadere ordini seguendo il flusso reale.
4. Registrare incassi, ricezioni reso e rimborsi soltanto su evidenze operative.
5. Usare i report per i controlli quotidiani.

### Cliente

1. Consultare il catalogo.
2. Creare e confermare il proprio ordine.
3. Consultare stato e pagamento del proprio ordine.
4. Annullare soltanto bozze non piu necessarie.
5. Richiedere un reso motivato dopo l'evasione.

## Errori e assistenza

| Situazione | Significato | Azione consigliata |
| --- | --- | --- |
| Sessione scaduta | Il token non e piu valido | Rinnovare la sessione e verificare lo stato dell'operazione |
| Troppi tentativi di accesso | Il reverse proxy ha temporaneamente limitato le richieste provenienti dallo stesso indirizzo | Attendere il tempo indicato dal sistema senza ripetere il login; se il problema persiste, contattare l'amministratore |
| Accesso negato | Il ruolo non possiede il permesso | Non tentare percorsi alternativi; contattare un amministratore |
| Conflitto risorsa | Il dato e cambiato o l'operazione esiste gia | Aggiornare la schermata e verificare la versione corrente |
| Prodotto non eliminabile | Esistono ordini o stock riservato | Disattivare il prodotto oppure chiudere correttamente i flussi collegati |
| Stock insufficiente | La disponibilita vendibile non copre la richiesta | Verificare riservato e fisico, poi registrare un carico reale se giustificato |
| Documento duplicato | Esiste gia il documento previsto per l'ordine | Consultare la sezione Documenti, senza ripetere la richiesta |
| Errore interno con codice richiesta | Il server ha registrato un'anomalia | Annotare il codice e cercarlo nel Monitoraggio |

## Limiti della versione corrente

- Nessuna integrazione con banche o provider di pagamento.
- Nessuna fatturazione elettronica o trasmissione fiscale.
- Una sola configurazione aziendale.
- Aliquote IVA predefinite non modificabili da interfaccia; nessuno sconto per riga (previsto con la cassa in P3.2).
- Arrotondamento del riepilogo IVA provvisorio, da confermare con il consulente fiscale (P8).
- Nessuna gestione multi-sede o multi-magazzino.
- Nessuna garanzia di conformita legale o GDPR senza valutazione professionale dedicata.

Le procedure tecniche di configurazione, deployment e backup sono descritte rispettivamente in `docs/CONFIGURATION.md`, `docs/DEPLOYMENT.md` e `docs/BACKUP_RESTORE.md`.
