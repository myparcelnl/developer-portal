---
title: PrestaShop
description: "Da zero al pacco spedito su PrestaShop: installa il plugin, collega il tuo account MyParcel, scegli un profilo shop e oggi stesso spedisci la tua prima etichetta. Con avvio rapido, profili shop, riferimento impostazioni, workflow quotidiano e una tabella diagnostica."
---

::: tip In breve
Il plugin collega il tuo shop PrestaShop a MyParcel. I clienti potranno scegliere un corriere, forse un pickup point, al checkout. Poi, le etichette saranno pronte da stampare da PrestaShop o da elaborare nel back office, come vuoi.
:::

## Avvio rapido: il primo pacco in 15 minuti
Sufficiente per spedire oggi stesso il tuo primo ordine reale. Per configurazioni più approfondite vedi più avanti [Cosa stai cercando?](#cosa-stai-cercando) qui sotto.

1. **Account.** Non hai ancora un account MyParcel? Creane uno su [myparcel.com/it-IT](https://www.myparcel.com/it-IT?utm_source=portal).
2. **Copia API key.** Accedi a [backoffice.myparcel.com](https://backoffice.myparcel.com) → *Impostazioni del negozio → Integrazioni → chiave API* → **Copia**.
3. **Installa il plugin.** Scarica la versione più nuova da [github.com/myparcelnl/prestashop/releases](https://github.com/myparcelnl/prestashop/releases) (attento: scarica il primo ZIP, non il *Source code*). In PrestaShop: **Moduli → Gestione moduli → Carica un modulo** → trascina lo ZIP qua.
4. **Collega il plugin.** Dopo l'installazione, clicca **Configura**, incolla la tua API key e clicca **Salva**. Il testo in alto deve mostrare *Connesso a MyParcel*.
5. **Prima etichetta.** Apri un ordine pagato, vai al blocco MyParcel in fondo, clicca **Esporta** per vederlo nel backoffice. Oppure, clicca **Stampa etichetta** e il tuo PDF esce subito.

::: tip Hai finito quando vedi questo
- In alto nel plugin: stato verde *Connesso a MyParcel*
- Un ordine di test puoi esportarlo a MyParcel
- L'etichetta PDF si apre (o finisce nella cartella download)
:::

## Cosa stai cercando?
| Cosa vuoi fare? | Vai a |
| --- | --- |
| Configurazione iniziale | [Avvio rapido](#avvio-rapido-il-primo-pacco-in-15-minuti) |
| Collegare anche dal backoffice (canale di vendita) | [Canale di vendita tramite il Backoffice MyParcel](#canale-di-vendita-tramite-il-backoffice-myparcel) |
| Impostazioni consigliate per il tuo tipo di shop | [4 · Qual è il tuo profilo shop?](#4-qual-il-tuo-profilo-shop) |
| Cercare un'impostazione specifica | [5 · Impostazioni · Ordini](#5-impostazioni-ordini) fino a [9 · Impostazioni · Corrieri](#9-impostazioni-corrieri) |
| Un'impostazione diversa per prodotto | [10 · Impostazioni prodotto](#10-impostazioni-prodotto) |
| Gestire ordini con MyParcel in PrestaShop | [11 · La pagina dettaglio ordine](#11-la-pagina-dettaglio-ordine) |
| Cosa vede un cliente al checkout | [12 · L'esperienza di checkout](#12-lesperienza-di-checkout) |
| Elaborare 50+ ordini al giorno | [13 · Uso quotidiano](#13-uso-quotidiano) |
| Qualcosa non funziona | [14 · Qualcosa non funziona: diagnostica](#14-qualcosa-non-funziona-diagnostica) |
| Risposta a una domanda frequente | [15 · FAQ](#15-faq) |

## 1 · Preparare il tuo account MyParcel
Prima di iniziare in PrestaShop, sistema tre cose nel tuo backoffice MyParcel:

1. **Indirizzo di contatto e fatturazione**: *Impostazioni del negozio → Dettagli dell'azienda → Indirizzo di ritorno*. Questo indirizzo appare su tutte le etichette.
2. **I corrieri attivi**: *Impostazioni del negozio → Spedizioni → Corrieri*. Solo i corrieri attivi appariranno nel plugin.
3. **Generare API key**: *Impostazioni del negozio → Integrazioni → Chiave API*.

## 2 · Installare il plugin
::: warning Requisiti di versione
Il plugin funziona su **PrestaShop 1.7.8 fino a 9.x** con **PHP 7.4+**, fino a PHP 8.5 incluso. PrestaShop 9 è supportato dalla versione plugin 5.2.0, compreso il checkout Hummingbird.
:::

**Installa il plugin.**

1. Scarica lo ZIP della release da [github.com/myparcelnl/prestashop/releases](https://github.com/myparcelnl/prestashop/releases).
2. In PrestaShop: **Moduli → Module manager → Carica un modulo** → trascina lo ZIP.
3. Aspetta che l'installazione sia finita e clicca **Configura**.

::: details Installazione fallita con "Pdk instance must be set to use facades"
Rimuovi completamente i moduli MyParcel precedenti (incluse le tabelle del database tramite *Module Manager → Disinstalla*). Fai prima un backup del database, svuota poi manualmente le tabelle che iniziano con `ps_myparcelnl_` e installa di nuovo l'[ultima release](https://github.com/myparcelnl/prestashop/releases/latest).
:::

## Canale di vendita tramite il Backoffice MyParcel
::: warning Prima di configurare
Un canale di vendita è opzionale. Il plugin funziona anche senza. Se usi il canale di vendita, non esportare gli ordini anche da PrestaShop e imposta *Elaborazione automatica* su *Nessuno*. Altrimenti lo stesso ordine può comparire due volte. Vedi [13 · Uso quotidiano](#13-uso-quotidiano).
:::

Oltre a collegare il plugin con la tua API key (vedi [Collegare il plugin](#3-collegare-il-plugin-api-key)), puoi anche registrare PrestaShop come **canale di vendita** (Sales channel) nel tuo backoffice MyParcel. Il plugin gestisce il checkout e le impostazioni di PrestaShop, mentre il canale di vendita consente a MyParcel di comunicare direttamente con il tuo negozio tramite la sua API webservice e importare i tuoi ordini.

::: tip Cosa fa ogni collegamento
- Il **plugin + API key** (vedi [Collegare il plugin](#3-collegare-il-plugin-api-key)) aggiunge le opzioni di consegna al checkout di PrestaShop e ti permette di gestire le spedizioni dal tuo back office PrestaShop. Il plugin importa solo spedizioni al backoffice.
- Il **canale di vendita** (questa sezione) consente a MyParcel di importare tutte le informazioni dei tuoi ordini direttamente da PrestaShop.

| | Solo plugin | Plugin + canale di vendita |
| --- | --- | --- |
| Da quanti e-commerce vendi? | Da uno solo: PrestaShop | Da più di uno: tutti gli ordini arrivano in un unico posto |
| Quando | Vuoi gestire le spedizioni da PrestaShop | Vuoi gestire tutti gli ordini dal backoffice MyParcel |
| Comportamento di esportazione | Solo spedizioni | Ordini completi |
| Dove crei le etichette | In PrestaShop | Solo nel backoffice MyParcel |
:::

### Creare il canale di vendita
1. Accedi a [backoffice.myparcel.com](https://backoffice.myparcel.com) e vai su **Impostazioni del negozio → Canali di vendita**.
2. Clicca in alto a destra su **Aggiungi canale di vendita**.

![La panoramica Canali di vendita nel backoffice MyParcel, con il pulsante Aggiungi canale di vendita in alto a destra.](../../platforms/images/prestashop/it/01-backoffice-sales-channels-overview.png)

3. Inserisci un **Nome** che ti aiuti a riconoscere il canale (per esempio: *Il mio negozio PrestaShop*).
4. In **Tipologia di canale di vendita** scegli **PrestaShop**.
5. Inserisci la tua **Webshop URL**: l'indirizzo del tuo negozio PrestaShop (per esempio `https://il-tuo-negozio.com`).
6. Clicca **Salva**. Il canale viene creato.

![Aggiungere un canale di vendita PrestaShop: scegli il tipo e inserisci l'URL del negozio, poi clicca Salva.](../../platforms/images/prestashop/it/02-backoffice-add-sales-channel-form.png)

### Autenticare il canale (API key)
PrestaShop consente a MyParcel di leggere i tuoi ordini con una **API key del webservice**.

1. Nel tuo back office **PrestaShop**, vai su **Parametri avanzati → Webservice** e clicca **Aggiungi una nuova chiave di servizio**. Crea una chiave, assegnale le risorse di cui MyParcel ha bisogno e salva. Copia la chiave generata.
2. Nel backoffice, apri il canale e clicca **Impostazioni**.
3. Nella finestra **Chiave API** incolla la tua **PrestaShop API key**.
4. Clicca **Collegare**.

![La finestra "Imposta chiave API" chiede la tua chiave API PrestaShop.](../../platforms/images/prestashop/it/03-backoffice-sales-channel-api-key-dialog.png)

Una volta connesso, il canale mostra **Collegato** e MyParcel inizia a sincronizzare i tuoi ordini PrestaShop.

::: warning La connessione non riesce?
Cause più comuni: uno spazio extra incollato con la key · il webservice non è attivo in PrestaShop · la chiave non ha i permessi per le risorse richieste · la **Webshop URL** punta a un altro negozio.
:::

### Cosa succede quando esporti una spedizione da PrestaShop
Puoi esportare e stampare una spedizione dalla lista ordini con azioni massive o dalla pagina dettaglio ordine quando apri un ordine ([§11](#11-la-pagina-dettaglio-ordine)). Quello che ottieni nel tuo backoffice MyParcel dipende da cosa c'era prima: la spedizione o l'ordine.

| Cosa fai | Cosa succede nel backoffice |
| --- | --- |
| Esporti la spedizione **prima** che il canale di vendita abbia importato l'ordine | Un solo ordine, con la spedizione collegata, sotto **Ordini → Tutti**, senza i metadati opzionali come i prodotti, perché la spedizione esisteva già prima che il canale di vendita sincronizzasse l'ordine. |
| Esporti la spedizione **dopo** che il canale di vendita ha importato l'ordine | Due ordini: l'ordine importato con i suoi metadati sotto **Ordini → Da importare** o **Ordini → Tutti**, più un secondo ordine dalla tua esportazione, sotto **Ordini → Tutti**, senza metadati. |
| Non esporti nessuna spedizione dal plugin | Un solo ordine tramite il canale di vendita, sotto **Ordini → Da importare** o **Ordini → Tutti**, a seconda delle impostazioni nel backoffice. |

::: warning Non esportare dal plugin
Usi un canale di vendita? Crea la spedizione e stampa l'etichetta dal backoffice MyParcel. È l'unico modo per avere un solo ordine con tutti i dati. Vedi [§13 · Uso quotidiano](#13-uso-quotidiano).
:::

## 3 · Collegare il plugin (API key)
Apri **Moduli → Gestione moduli → MyParcel → Configura**. In alto vedi lo stato della connessione e tre pulsanti (*Modifica chiave API*, *Modifica webhook*, *Debug*).

![Barra di collegamento MyParcel: Connesso a MyParcel + tre pulsanti azione.](../../platforms/images/prestashop/it/04-plugin-connection-status.png) La barra di collegamento appare su ogni pagina del plugin.

1. Clicca **Modifica chiave API**.
2. Incolla la chiave dal tuo backoffice MyParcel.
3. Clicca **Salva**. Entro pochi secondi lo stato cambia in *Connesso a MyParcel*.

::: warning Non funziona?
Cause più comuni: non hai cliccato *Salva* · spazio copiato prima/dopo la key · shop gira su un ambiente diverso (live vs sandbox) rispetto al tuo account MyParcel.
:::

## 4 · Qual è il tuo profilo shop?
Ecco due esempi di come puoi usare il plugin. Continua con [5 · Impostazioni](#5-impostazioni-ordini) per trovare le impostazioni giuste per te.

### Piccolo: 1–10 ordini/giorno
| Impostazione | Consigliato | Perché |
| --- | --- | --- |
| Spedizioni in bozza | Sì | Mantieni il controllo delle spedizioni prima di stampare |
| Elaborazione automatica | Nessuno | Clicca *Esporta* manualmente da PrestaShop per ogni ordine |
| Formato etichetta | A4 (4 per pagina) | Nessuna stampante etichette necessaria |
| Track & Trace | Sì | Il cliente riceve automaticamente il tracking |
| Corrieri → Poste Italiane | Attiva le opzioni di consegna → Sì, Attiva la consegna a domicilio → Sì, Consegna standard → Sì | Spedisci pacchi a casa in tutta Italia |

### Medio: 10–50 ordini/giorno
| Impostazione | Consigliato | Perché |
| --- | --- | --- |
| Spedizioni in bozza | No | Più veloce: etichette pronte subito |
| Elaborazione automatica | *Pagamento accettato* | Niente più click per ordine |
| Formato etichetta | A6 (stampante etichette) | Stampante etichette |
| Stampa subito | Sì | Flusso di stampa senza click |
| Tutti i corrieri | Tutti attivi con le opzioni che vuoi offrire | I clienti possono scegliere il loro corriere preferito |
| Assicurazione con BRT | Da €250, fino a €500 | Offri un metodo di spedizione con assicurazione |

::: tip Altri scenari?
Inizia una conversazione con IT-supporto, o vedi [15 · FAQ](#15-faq).
:::

## 5 · Impostazioni · Ordini
La prima schermata: qui decidi come gli ordini fluiscono attraverso il tuo shop.

![Schermata Ordini: Generale, Automazione stato ordine, Track & Trace, Pesi predefiniti, Note ordine.](../../platforms/images/prestashop/it/05-plugin-settings-orders.png)

### Generale
- **Spedizioni in bozza**. Sì: la spedizione resta bozza in MyParcel, puoi ancora modificarla. No: registrazione diretta presso il corriere.
- **Elaborazione automatica**: Quale stato ordine PrestaShop attiva l'esportazione? *Nessuno* / *In attesa di pagamento con bonifico bancario* / *Pagamento accettato* / *Spedito* sono quelli più utilizzati.
- **Invia email di reso**: Il cliente riceve automaticamente un link di reso, quando lo crei.
- **Salva indirizzo cliente in rubrica**: Gli indirizzi finiscono nella tua rubrica MyParcel (*backoffice → Ordini → Rubrica*).
- **Condividi informazioni cliente**: Email + numero di telefono a MyParcel. Necessario per email Track & Trace da MyParcel e per spedizioni internazionali.

### Automazione stato ordine
Collega gli eventi MyParcel agli stati PrestaShop: lo stato del pacco viene aggiornato senza lavoro manuale.

- **Stato dell’ordine alla creazione dell’etichetta**: di solito *Preparazione in corso*.
- **Stato dell’ordine alla scansione dell’etichetta**: di solito *Spedito*.
- **Stato dell’ordine alla consegna**: di solito *Consegnato*.
- **Stato dell’ordine per l’invio del Track & Trace**: da quale stato mandiamo un'email di Track & Trace al cliente. Di solito *Spedito* oppure *Preparazione in corso*.

### Track & Trace
- **Track & Trace in email**: link nelle email di conferma ordine da PrestaShop. *Consigliato: Sì.*
- **Track & Trace in account**: visibile anche nell'account cliente sul webshop, opzionale.

### Pesi predefiniti
Peso dell'imballaggio (senza contenuti).

| Tipo di pacco | Il peso dell'imballaggio (senza contenuti) |
| --- | --- |
| Pacco | 200 – 400 g |

### Note ordine
- **Codice a barre nella nota**: il codice Track & Trace appare automaticamente come un messaggio, quando apri un ordine. Utile per i picker in magazzino, per esempio.
- **Titolo della nota con codice a barre**: aggiungi un titolo che appare prima del codice.

## 6 · Impostazioni · Etichette
Come le etichette di spedizione appaiono e vengono stampate.

![Schermata Etichette: Descrizione, Stampa diretta, Richiedi posizione etichetta e Predefiniti.](../../platforms/images/prestashop/it/06-plugin-settings-labels.png)

### Descrizione sull'etichetta
- **Descrizione**: aggiungi un testo personalizzato che verrà inserito su tutte le etichette, utilizza alcune variabili per aggiungere informazioni sull'ordine, oppure combina entrambe le opzioni.

### Comportamento di stampa
- **Stampa direttamente**: ti permette di stampare etichette direttamente appena esporti una spedizione con una stampante collegata.
- **Richiedi posizione etichetta**: prima di stampare, presenta l'opzione di fare scelte per formato, output e posizione per etichetta.

### Predefiniti
- **Output etichetta**: *Apri etichetta in nuova scheda* o *Scarica l’etichetta*.
- **Formato etichetta**: *A4 (4 per pagina)* o *A6 (stampante etichette)*.
- **Posizione dell’etichetta su A4**: possibilità di saltare le posizioni già usate sul foglio A4, per sfruttare al meglio i fogli di etichette.

::: tip Stampare 25 o più etichette
Con 25 o più spedizioni, MyParcel prepara il PDF in sottofondo. Finché il PDF non è pronto, vedi una notifica con un indicatore di caricamento. Con *Apri etichetta in nuova scheda* compare poi una notifica con un pulsante: cliccalo per aprire le etichette. Dopo l'attesa il browser non apre da solo una nuova scheda. Con *Scarica l’etichetta* il PDF si scarica da solo. Disponibile dalla 5.9.0.
:::

## 7 · Impostazioni · Dogane
Queste impostazioni sono predefinite informazioni per spedizioni all'estero. Tutte queste informazioni vengono sempre sovrascritte per prodotto. Vedi [10 · Impostazioni prodotto](#10-impostazioni-prodotto).

![Schermata Dogane: Contenuto del pacco, Codice doganale, Paese di origine.](../../platforms/images/prestashop/it/07-plugin-settings-customs.png)

- **Contenuto del pacco**: *Merce* (predefinito per webshop), *Documenti*, *Regalo*, *Campione commerciale*, *Reso*.
- **Codice doganale**: i codici HS sono utilizzati per le spedizioni internazionali con MyParcel. Trova il codice corretto sul [sito delle dogane](https://ec.europa.eu/taxation_customs/dds2/taric/taric_consultation.jsp?Lang=it&Expand=true). Per le spedizioni negli Stati Uniti è necessario il codice HTS (10 cifre).
- **Paese di origine**: dove il contenuto è prodotto.

## 8 · Impostazioni · Checkout
Cosa il tuo cliente vede al checkout, o non vede.

![Schermata Checkout: Opzioni di consegna, Tipo di prezzo, Vista predefinita, Escludi i locker per pacchi.](../../platforms/images/prestashop/it/08-plugin-settings-checkout.png)

### Opzioni di consegna
- **Abilita opzioni di consegna**: interruttore principale per il widget di checkout MyParcel. *Necessario se vuoi mostrare metodi di spedizione ai clienti.*
- **Mostra i giorni di consegna previsti per i prodotti non disponibili a magazzino**. Sì: il checkout mostra i giorni di consegna previsti anche quando un prodotto non è disponibile a magazzino.
- **Tipo di prezzo**: *Incluso* (mostra i prezzi totali) o *Separato* (mostra solo i sovrapprezzi).
- **Titolo opzioni di consegna**: aggiungi un titolo sopra il blocco MyParcel.
- **Mostra campi fiscali al checkout**: campi IVA per ordini business.

::: tip Aziende e privati vedono opzioni diverse
La differenza tra aziende e privati va oltre questi campi IVA. Dalla versione plugin 5.6.0 il checkout propone ai clienti aziendali le opzioni di consegna che il loro corriere offre davvero alle aziende, che non sempre coincidono con quelle dei privati. Il plugin lo deduce dal nome azienda nell'indirizzo di consegna. Non c'è nulla da configurare, segue il corriere. Il lato tecnico si trova nel [widget Delivery Options](/platforms/delivery-options.html#business-and-consumer-delivery-options).
:::
- **Giorni di chiusura**: selettore date per festività. In questi giorni il checkout nasconde le opzioni di consegna.

### Punto di ritiro
- **Vista predefinita**: *Elenco* o *Mappa*.
- **Consenti ai clienti di alternare tra vista elenco e vista mappa**: *Consigliato: Sì.*
- **Escludi i locker per pacchi**: nascondi i locker come opzione di consegna. Utile quando i pacchi sono troppo grandi.

## 9 · Impostazioni · Corrieri
La schermata più grande. Una sotto-scheda per ogni corriere che il tuo account MyParcel supporta: InPost, Poste Italiane, BRT.

::: tip Tutti i corrieri strutturati allo stesso modo
Usiamo **BRT** come esempio, perché ha più opzioni. InPost e Poste Italiane seguono la stessa struttura. Quando un’opzione vale solo per alcuni corrieri, il testo lo indica.
:::

![Impostazioni BRT complete: Impostazioni di esportazione predefinite, Assicurazione, Opzioni di consegna, Consegna a domicilio, Punti di ritiro.](../../platforms/images/prestashop/it/09-plugin-settings-carriers-brt.png)

### Impostazioni di esportazione predefinite
Quali opzioni vengono applicate a ogni nuova spedizione.

- **Ritiro programmato**: il corriere viene a prendere il pacco. BRT e Poste Italiane.
- **Consegna prioritaria**: solo Poste Italiane. La spedizione parte come consegna prioritaria.
- **Attiva l’assicurazione**: solo BRT. Aggiungi assicurazione fissa o flessibile.

### Assicurazione
Solo BRT. Questi campi appaiono quando *Attiva l’assicurazione* è su *Sì*.

- **Assicura ordini da (€)**: importo soglia.
- **Assicura ordini fino a** / **(Belgio/Paesi Bassi)** / **(UE)** / **(fuori dall'UE)**: importi massimi per regione.
- **Percentuale del valore dell’ordine da assicurare**: calcola l'assicurazione basata sulla percentuale che scegli e sul valore dell'ordine.

::: note La soglia vale dopo il calcolo
I limiti vengono applicati dopo che l'assicurazione è calcolata. Un ordine da 150 assicurato al 50% non viene assicurato se hai impostato *Assicura ordini da (€)* su 100, anche se l'ordine supera questo importo.
:::

### Impostazioni di esportazione predefinite per i resi
- **Tipo di pacco predefinito**: il tipo di pacco per le etichette di reso.

### Opzioni di consegna (interruttore principale)
- **Attiva le opzioni di consegna**: permette ai clienti di scegliere i tuoi metodi di spedizione. Senza questo interruttore il corriere non appare al checkout.

::: details Opzioni per consegna a domicilio: tutti i campi
- **Attiva la consegna a domicilio**: permette la consegna a casa.
- **Numero di giorni di consegna da mostrare**: numero di giorni di consegna futuri tra cui il cliente può scegliere (metti 0 se non vuoi mostrare una data prevista).
- **Ritardo consegna al corriere**: numero di giorni necessari per elaborare un ordine.
- **Giorni di consegna al corriere**: scegli i giorni e l’*Ora limite* in cui consegni i pacchi al corriere.
- **Consegna standard** + **Prezzo consegna standard**: l'opzione di base.
- **Consegna mattutina** + **Prezzo consegna mattutina**: solo BRT.
- **Consegna di primo mattino** + **Prezzo della consegna di primo mattino**: solo BRT.
- **Opzioni di spedizione**: opzioni che il cliente sceglie al checkout con un sovrapprezzo. Poste Italiane offre **Consenti consegna prioritaria (24 ore)** + **Prezzo della consegna prioritaria (24 ore)**.
:::

::: details Opzioni per punti di ritiro
- **Attiva i punti di ritiro**: i clienti possono scegliere un punto di ritiro.
- **Prezzo ritiro**: aggiungi un sovrapprezzo (o una deduzione con un `-`).
:::

::: warning Non dimenticare di salvare
Clicca sempre **Salva** in fondo a ogni scheda del corriere prima di passare a un'altra scheda. Altrimenti perdi le modifiche.
:::

## 10 · Impostazioni prodotto
Apri un prodotto, vai a **Moduli** e clicca **Configura** su MyParcel. Qui sovrascrivi le informazioni per prodotto.

![La scheda Moduli di un prodotto in PrestaShop, con MyParcel e il pulsante Configura.](../../platforms/images/prestashop/it/10-product-modules-tab-myparcel.png)

### Opzioni di consegna prodotto
- **Ritarda spedizione**: giorni lavorativi extra per prodotti su ordinazione / dropship / made-to-order.
- **Disattiva opzioni di spedizione**: nasconde tutto il widget di consegna MyParcel se questo prodotto è nel carrello. Per gift card o prodotti digitali.
- **Escludi i locker**: esclude i locker per questo prodotto.

### Opzioni dogana prodotto
- **Paese di origine**: sovrascrive [§7](#7-impostazioni-dogane).
- **Codice dogana**: HS code specifico del prodotto.

## 11 · La pagina dettaglio ordine
Apri un singolo ordine. Sotto i dati standard PrestaShop vedi un blocco **MyParcel** con:

- Corriere e tipo di pacco per questa spedizione
- Assicurazione sì/no + importo assicurato
- Opzioni di consegna selezionate (express, mattutina, ecc.)
- Numero di etichette: se la spedizione richiede più di un pacco
- Le dimensioni
- Pulsanti: *Esporta* · *Stampa etichetta* · *Visualizza Track & Trace*

::: warning Salva le modifiche prima di stampare
Modifichi un campo? **Salva** prima di stampare un'etichetta, altrimenti MyParcel elabora i vecchi valori.
:::

## 12 · L'esperienza di checkout
Il widget di checkout MyParcel appare dopo aver compilato l'indirizzo di consegna, appena almeno un corriere è attivato e i vettori PrestaShop sono collegati alla zona di spedizione corretta. Vedi [diagnostica](#14-qualcosa-non-funziona-diagnostica).

Sopra il widget il cliente sceglie un corriere + servizio. Sotto si apre **Consegna a casa o al lavoro** con:

- **Date** con i prossimi giorni lavorativi, se le hai attivate.
- **Opzioni extra** come *mattutina* (€2,00, per esempio).

Sotto la consegna a domicilio c'è un secondo blocco **Ritiro presso un pickup point**, contrassegnato *Più sostenibile*. All'apertura appare una mappa interattiva con punti di ritiro nelle vicinanze, con orari di apertura per giorno. Il cliente può passare tra *Elenco* e *Mappa* (se attivato in [§8](#8-impostazioni-checkout)).

Clienti aziendali e privati non vedono necessariamente le stesse opzioni di consegna. Se il cliente inserisce un nome azienda, l'ordine conta come aziendale, vedi [§8](#8-impostazioni-checkout).

## 13 · Uso quotidiano

::: warning Usi un canale di vendita?
Se hai collegato anche un [canale di vendita](#canale-di-vendita-tramite-il-backoffice-myparcel), crea la spedizione e stampa l'etichetta dal backoffice MyParcel, non da qui. Così eviti ordini duplicati nel backoffice MyParcel. Il resto di questa pagina funziona come descritto.
:::

### Workflow 1: per ordine
1. Apri la pagina dettaglio ordine.
2. Controlla tipo di pacco e opzioni di consegna nel blocco MyParcel.
3. Clicca **Esporta** (in bozza) → controlla in MyParcel → clicca **Stampa etichetta**.
4. Crea un documento di trasporto, se vuoi.

### Workflow 2: bulk (10+ ordini/giorno)
1. Su **Ordini** filtri un periodo (es. *Pagati oggi*).
2. Per ordine tramite il menu azioni massive scegli **MyParcel: Esporta**.
3. In MyParcel elabora le spedizioni.
4. Controlla e stampa le etichette tutte insieme tramite MyParcel.
5. Crea un documento di trasporto, se vuoi.

::: tip Spedizione completamente automatica
Con *Elaborazione automatica* su *Pagamento accettato* e *Spedizioni in bozza* su *No*, ogni ordine pagato viene creato direttamente come etichetta senza passaggi intermedi.
:::

### Resi
- **Invia email di reso** ([§5](#5-impostazioni-ordini)) → il cliente può richiedere autonomamente un'etichetta di reso.

## 14 · Qualcosa non funziona: diagnostica
Qualcosa non funziona come previsto? Scorri questa tabella dall'alto in basso: tre problemi su quattro si risolvono entro 5 minuti.

| Sintomo | Cosa controllare |
| --- | --- |
| **Checkout: "Nessun corriere disponibile"** | Vettori PrestaShop collegati a una zona di spedizione con prezzi per l'indirizzo di consegna? Vai a *Spedizione → Vettori*. Solo dopo appaiono le opzioni di consegna MyParcel. |
| **Nessuna opzione di consegna visibile** | (1) [§8](#8-impostazioni-checkout): *Abilita opzioni di consegna* su *Sì*? (2) [§9](#9-impostazioni-corrieri): almeno un corriere con *Attiva le opzioni di consegna* su *Sì*? |
| **Installazione fallita: *"Pdk instance must be set to use facades"*** | Rimuovi completamente i moduli MyParcel più vecchi (incl. tabelle database `ps_myparcelnl_*`) e installa di nuovo l'[ultima release](https://github.com/myparcelnl/prestashop/releases/latest). |
| **"Invalid API key" mentre il collegamento funziona** | Chiudi completamente la config plugin e riapri. Se persiste: ricopia la key da *backoffice.myparcel.com → Impostazioni shop → Integrazione*. |
| **Le impostazioni BRT non vengono salvate** | Clicca **Salva** in fondo a ogni schermata prima di cambiare. Altrimenti controlla *Opzioni di debug* per messaggi di errore. |
| **Le etichette non vengono create** | (1) [§5](#5-impostazioni-ordini): *Spedizioni in bozza* su *No* per creazione diretta. (2) [§6](#6-impostazioni-etichette): gruppo stampante corretto? (3) [§9](#9-impostazioni-corrieri): corriere selezionato e *Abilita opzioni di consegna* su *Sì*? |
| **Track & Trace non nell'email** | (1) *Track & Trace in email* su *Sì* ([§5](#5-impostazioni-ordini)). (2) *Stato dell’ordine per l’invio del Track & Trace* sullo stato giusto (spesso *Spedito*). (3) *Condividi informazioni cliente* su *Sì*, altrimenti MyParcel non riceve l'indirizzo email. |
| **Tutto diventa Pacco, mai Cassetta postale** | (1) [§10](#10-impostazioni-prodotto): *Tipo di pacco* su *Pacco da cassetta postale* + *in cassetta* su numero realistico. (2) [§5](#5-impostazioni-ordini): *Peso predefinito pacco da cassetta postale* non troppo alto (altrimenti MyParcel torna al pacco). |

## 15 · FAQ

### Il plugin funziona su PrestaShop 9?
Sì, dalla versione plugin 5.2.0. Quella release ha aggiunto il supporto per PrestaShop 9 e PHP 8.5, e copre il checkout Hummingbird incluso in PrestaShop 9. Vedi [PR #483](https://github.com/myparcelnl/prestashop/pull/483).

### Posso usare più corrieri contemporaneamente?
Sì. Attiva per corriere sotto *Corrieri → \[Nome corriere\] → Opzioni di consegna → Attiva le opzioni di consegna*.

### Come cambio il mio indirizzo mittente sull'etichetta?
L'indirizzo mittente proviene dal tuo backoffice MyParcel (*Impostazioni shop → Generale*), non da PrestaShop.

### Quali stati per "Elaborazione automatica"?
Per la maggior parte degli shop consigliamo *Pagamento accettato*: così vengono esportati solo gli ordini già pagati. Non usare *In attesa di pagamento*, perché esporteresti anche ordini non ancora pagati. Durante la configurazione iniziale lascia *Nessuno*.

### Il cliente sceglie un pickup point: come lo vedo sull'etichetta?
Il pickup point appare automaticamente come indirizzo di consegna sull'etichetta MyParcel e nel blocco MyParcel sulla pagina dettaglio ordine ([§11](#11-la-pagina-dettaglio-ordine)). In alcuni temi PrestaShop il pickup point non torna sulla fattura PDF: issue del tema, non bug del plugin ([issue #390](https://github.com/myparcelnl/prestashop/issues/390)).

### Update plugin fatto e ora qualcosa non funziona più
Riapri il plugin, controlla il badge di stato e segui [§14](#14-qualcosa-non-funziona-diagnostica). Gli issue di update si risolvono spesso facendo logout/login o svuotando la cache browser.

### Il plugin costa?
No. Il plugin è gratuito. Paghi solo per le spedizioni alla tua tariffa MyParcel.

## Risorse e supporto
- [github.com/myparcelnl/prestashop ↗](https://github.com/myparcelnl/prestashop): codice sorgente, release, issue.
- [github.com/myparcelnl/prestashop/releases ↗](https://github.com/myparcelnl/prestashop/releases): changelog e download ZIP.
- [backoffice.myparcel.com ↗](https://backoffice.myparcel.com): account, API key, fatturazione.
- [Contatta il supporto MyParcel](../../contact.md): **023 - 30 30 315** · [info@myparcel.nl](mailto:info@myparcel.nl).

Questo manuale descrive l'[ultima release](https://github.com/myparcelnl/prestashop/releases/latest) del plugin. I nomi o l'ordine dei campi possono variare leggermente tra le versioni; la struttura principale del plugin resta uguale.
