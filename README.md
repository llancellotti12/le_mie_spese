# Le mie spese

**Le mie spese** è un'applicazione gratuita per registrare le spese quotidiane e tenere sotto controllo le proprie uscite mensili, attraverso un'interfaccia semplice e intuitiva in italiano.

È una **Progressive Web App (PWA)**: si può utilizzare direttamente dal browser oppure installare sulla schermata Home di iPhone (iOS) e Samsung (Android), senza scaricarla dall'App Store o da Google Play.

## Accedi all'applicazione

[**Apri Le mie spese**](https://llancellotti12.github.io/le_mie_spese/)

## Funzionalità principali — versione 4.1

- Design compatto blu petrolio e oro, tema scuro predefinito (chiaro e automatico disponibili), tipografia locale Avenir Next/Roboto, icone e colori personalizzabili, grafico interattivo con accesso ai movimenti.
- Registrazione di entrate e uscite, importo, categoria, data, metodo di pagamento e descrizione facoltativi.
- Categorie personalizzabili, modifica ed eliminazione dei movimenti.
- Filtri temporali: oggi, ultimi 7 giorni, mese selezionato, mese precedente, anno corrente, tutto lo storico e intervallo personalizzato.
- Ricerca per descrizione, categoria, tipo di movimento, importo e metodo di pagamento.
- Dashboard con saldo del periodo, spese per categoria, grafico a ciambella, andamento degli ultimi 12 mesi, media giornaliera, numero di spese, tasso di risparmio e confronto tra periodi.
- Budget mensili complessivi e per categoria, con disponibilità residua e indicazione dei superamenti.
- Spese ricorrenti mensili, configurabili dalla Home, sotto il budget. Le scadenze maturate vengono registrate quando si apre l'app; non vengono effettuati pagamenti reali né inviate notifiche in background.
- Esportazione CSV, backup e ripristino JSON (anche dalla versione 2.0).
- Salvataggio locale e funzionamento offline dopo il caricamento online, se la cache è disponibile.

## Aggiornamento dalla versione 4.0, 3.0 o 2.0

1. Dall'app già installata, aprire le impostazioni e salvare un backup JSON nell'app File o in un'altra posizione privata. Ripetere per ogni dispositivo utilizzato.
2. Nello stesso repository GitHub, sostituire `index.html`, `sw.js`, `manifest.webmanifest` e `README.md`. Lasciare inalterate le icone. Mantenere invariato l’indirizzo e l’identità del manifest.
3. Dopo la pubblicazione, chiudere le vecchie schede e riaprire l'app con Internet attivo. Verificare che in fondo alle impostazioni compaia `4.1` e che tutte le spese precedenti siano presenti. Se necessario, chiudere e riaprire di nuovo l'app.
4. In caso di dati mancanti, ripristinare il backup JSON dalle impostazioni. Non cancellare l'app o i dati del browser per forzare l'aggiornamento.

La versione 4.1 mantiene la chiave di memoria della versione 2.0 e legge i movimenti esistenti senza trasformarli in entrate. Il formato dei movimenti, entrate, budget e ricorrenze resta invariato. Il tema automatico della versione precedente passa a scuro al primo aggiornamento; le scelte esplicite chiaro/scuro restano invariate. È sempre possibile scegliere nuovamente Automatico; il tema e gli stili delle categorie vengono salvati come campi aggiuntivi; quando possibile viene conservata anche una copia locale dei dati originali. I backup non vanno mai pubblicati su GitHub. Non tornare a versioni precedenti senza un backup. L’icona già installata potrebbe essere aggiornata dal sistema con ritardo o restare in cache. Non disinstallare l’app per forzarne il cambio.

## Installazione sul telefono

Non occorre un account GitHub per utilizzare l'applicazione. È sufficiente aprire il link indicato sopra.

### iPhone (iOS)

1. Aprire il link dell'applicazione con **Safari**.
2. Toccare il pulsante **Condividi** (quadrato con freccia verso l'alto).
3. Selezionare **Aggiungi alla schermata Home**.
4. Attivare **Apri come app web**, se presente, e premere **Aggiungi**.

### Samsung e altri smartphone Android

1. Aprire il link dell'applicazione con **Google Chrome**.
2. Toccare i tre puntini in alto a destra.
3. Selezionare **Installa app** oppure **Aggiungi alla schermata Home**.
4. Confermare l'installazione.

Le denominazioni delle opzioni possono variare a seconda del browser e della versione del sistema operativo. Una volta aggiunta, l'applicazione è accessibile dalla propria icona sulla schermata Home.

## Privacy e salvataggio dei dati

L'applicazione non richiede registrazioni, abbonamenti o collegamenti bancari. Le spese sono memorizzate localmente mediante `localStorage` e non vengono inviate a un server applicativo. GitHub Pages ospita soltanto i file dell'applicazione.

I dati non si sincronizzano automaticamente tra dispositivi. La cancellazione dei dati del browser o dell'app, il cambio di telefono o la perdita del dispositivo possono comportare la perdita delle registrazioni. Si consiglia di esportare periodicamente un backup JSON e conservarlo in un luogo sicuro. **Non caricare backup o dati personali nel repository pubblico.**

## Tecnologie utilizzate

- **HTML5** — struttura dell'interfaccia.
- **CSS3** — stile e layout adattabile agli schermi degli smartphone.
- **JavaScript** — gestione delle spese, calcoli, filtri ed esportazione dei dati.
- **Web App Manifest e Service Worker** — installabilità e supporto offline.
- **GitHub Pages** — pubblicazione gratuita dell'applicazione.

Il progetto non richiede un database esterno, un server applicativo o l'installazione di librerie aggiuntive.

## Pubblicazione su GitHub Pages

Per pubblicare una propria copia, caricare `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png` e `icon-512.png` nella radice di un repository pubblico. In **Settings → Pages**, selezionare **Deploy from a branch**, il branch `main` e la cartella `/(root)`, quindi salvare. Aprire l'indirizzo HTTPS generato da GitHub.

## Autrice e sviluppo con intelligenza artificiale

Progetto ideato e pubblicato da **Liliana Lancellotti**.

L'applicazione è stata progettata e programmata con il supporto di **ChatGPT, l'intelligenza artificiale sviluppata da OpenAI**, a partire dalle esigenze e dalle indicazioni dell'autrice. L'intelligenza artificiale è stata utilizzata per lo sviluppo del codice, la progettazione dell'interfaccia e la preparazione della documentazione; non è necessaria per il funzionamento quotidiano dell'app.

L'applicazione è destinata alla gestione personale delle spese. La compatibilità con iOS e Android si basa sulle tecnologie web utilizzate; il comportamento effettivo può variare in base al dispositivo e al browser.
