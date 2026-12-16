# Le mie spese

**Le mie spese** è un'applicazione gratuita per registrare le spese quotidiane e tenere sotto controllo le proprie uscite mensili, attraverso un'interfaccia semplice e intuitiva in italiano.

È una **Progressive Web App (PWA)**: si può utilizzare direttamente dal browser oppure installare sulla schermata Home di iPhone (iOS) e Samsung (Android), senza scaricarla dall'App Store o da Google Play.

## Accedi all'applicazione

[**Apri Le mie spese**](https://llancellotti12.github.io/le_mie_spese/)

## Funzionalità principali

- Registrazione di importo, categoria, data e descrizione facoltativa.
- Creazione di categorie personalizzate.
- Riepilogo mensile con totale complessivo, importi e percentuali per categoria.
- Consultazione dello storico, con ricerca, filtri, modifica ed eliminazione delle spese.
- Esportazione in CSV, compatibile con Excel.
- Backup e ripristino dei dati tramite file JSON.
- Salvataggio automatico sul dispositivo e supporto all'uso offline dopo il primo caricamento online, se la cache è disponibile.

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
