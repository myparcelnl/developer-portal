---
title: Shopware 6.7
description: "Da zero al pacco spedito su Shopware 6.7: installa il plugin, collega il tuo account MyParcel, collega i tuoi metodi di spedizione e spedisci la tua prima etichetta. Con avvio rapido, riferimento impostazioni, impostazioni di prodotto e ordine, il checkout e una tabella diagnostica."
---

::: tip In breve
Il plugin MyParcel collega il tuo shop Shopware 6.7 a MyParcel. I clienti scelgono al checkout un momento di consegna o un pickup point, tu crei e stampi le etichette dall'admin di Shopware, e il plugin può aggiungere il codice a barre all'ordine come codice di tracciamento. Nessun codice necessario: tutto tramite l'admin.
:::

::: warning Shopware 6.5 o 6.6?
Questo manuale è per il plugin per **Shopware 6.7**, [myparcelnl/shopware](https://github.com/myparcelnl/shopware). Per Shopware 6.5 e 6.6 usa il vecchio plugin, [myparcelnl/shopware6](https://github.com/myparcelnl/shopware6), con il suo [manuale](https://developer.myparcel.nl/nl/documentatie/15.shopware.html). Passi dal vecchio plugin a questo? Leggi prima [Passare dal vecchio plugin](#2-passare-dal-vecchio-plugin).
:::

In questo manuale le etichette dell'interfaccia di Shopware e del plugin sono in inglese, come negli screenshot.

## Avvio rapido: il primo pacco in 15 minuti
Sufficiente per spedire oggi stesso il tuo primo ordine reale. Per configurazioni più approfondite vedi [Cosa stai cercando?](#cosa-stai-cercando) qui sotto.

1. **Account.** Non hai ancora un account MyParcel? Creane uno su [myparcel.nl/register](https://www.myparcel.nl/register).
2. **Copia API key.** Accedi a [backoffice.myparcel.nl](https://backoffice.myparcel.nl) → *Impostazioni shop → Integrazione* → copia l'API key.
3. **Installa il plugin.** Scarica `MyParcelShopware-<version>.zip` dall'[ultima release](https://github.com/myparcelnl/shopware/releases/latest). In Shopware: **Extensions → My extensions → Upload extension** → scegli lo ZIP. Clicca **Install** e attiva il plugin.
4. **Collega il plugin.** Vai su **Settings → Extensions → MyParcel**, clicca **Edit API key**, incolla la tua key e salva. In alto compare *Connected to MyParcel*.
5. **Collega un metodo di spedizione.** Nella scheda **Checkout**, sotto *Allowed shipping methods*, collega il tuo metodo di spedizione a un tipo di pacco, per esempio *Standard* a *Package*. Clicca **Save**.
6. **Prima etichetta.** Apri un ordine pagato, vai alla scheda **MyParcel** e clicca **Export & print**. Il tuo PDF si apre.

::: tip Hai finito quando vedi questo
- In alto nelle impostazioni del plugin: *Connected to MyParcel*
- Nel checkout: le opzioni di consegna MyParcel sotto i metodi di spedizione
- Nella lista ordini: il codice a barre della tua spedizione di test nella colonna *MyParcel*
:::

## Cosa stai cercando?
| Cosa vuoi fare? | Vai a |
| --- | --- |
| Configurazione iniziale | [Avvio rapido](#avvio-rapido-il-primo-pacco-in-15-minuti) |
| Passare dal vecchio plugin per Shopware 6.5 o 6.6 | [2 · Passare dal vecchio plugin](#2-passare-dal-vecchio-plugin) |
| Mostrare le opzioni di consegna al checkout | [7 · Impostazioni · Checkout](#7-impostazioni-checkout) |
| Cercare un'impostazione specifica | [4 · Impostazioni · Orders](#4-impostazioni-orders) fino a [8 · Impostazioni · Carriers](#8-impostazioni-carriers) |
| Un'impostazione diversa per prodotto | [9 · Impostazioni prodotto](#9-impostazioni-prodotto) |
| Creare e stampare etichette | [10 · Ordini ed etichette](#10-ordini-ed-etichette) |
| Cosa vede il cliente al checkout | [11 · L'esperienza di checkout](#11-lesperienza-di-checkout) |
| Qualcosa non funziona | [12 · Qualcosa non funziona: diagnosi](#12-qualcosa-non-funziona-diagnosi) |
| Risposta a una domanda frequente | [13 · FAQ](#13-faq) |

## 1 · Installare il plugin
::: warning Requisiti di versione
Il plugin funziona su **Shopware 6.7.12** e versioni 6.7 più recenti. Dalla versione 1.1 richiede **PHP da 8.3 a 8.5**; la versione 1.0 funziona anche con PHP 8.2. Vedi i [requirements nel README](https://github.com/myparcelnl/shopware#requirements).
:::

Prima di iniziare in Shopware, sistema queste cose nel tuo backoffice MyParcel:

1. **Indirizzo di fatturazione e reso**: *Impostazioni shop → Generale*. Appare su tutte le etichette.
2. **Attivare i vettori**: *Impostazioni shop → Vettori*. Solo i vettori attivati appariranno poi nel plugin.
3. **Generare API key**: *Impostazioni shop → Integrazione*.

Poi installa il plugin:

1. Scarica `MyParcelShopware-<version>.zip` dall'[ultima release](https://github.com/myparcelnl/shopware/releases/latest). Non usare lo ZIP *Source code*: non contiene file compilati né dipendenze.
2. Nell'admin di Shopware vai su **Extensions → My extensions** e clicca **Upload extension**. Scegli lo ZIP.
3. Clicca **Install** accanto a MyParcel, poi attiva il plugin.

Per aggiornare, carica nello stesso modo lo ZIP della nuova release e clicca **Update**.

::: details Installare dalla console
Estrai lo ZIP in `custom/plugins`, così ottieni `custom/plugins/MyParcelShopware`. Poi esegui, nella cartella principale del tuo shop, i comandi della [sezione di installazione del README](https://github.com/myparcelnl/shopware#installation).
:::

## 2 · Passare dal vecchio plugin
Il vecchio plugin, [myparcelnl/shopware6](https://github.com/myparcelnl/shopware6), non funziona su Shopware 6.7. Questo plugin è un plugin nuovo, non un aggiornamento del vecchio. Sostituisci il vecchio plugin e configuri di nuovo questo.

::: warning Cosa non viene trasferito
Questo plugin non legge i dati del vecchio plugin. Inserisci di nuovo l'API key, le impostazioni e le impostazioni MyParcel dei tuoi prodotti. Le spedizioni create con il vecchio plugin restano nel tuo account MyParcel, ma questo plugin non le mostra sugli ordini.
:::

1. **Prima di aggiornare Shopware**, annota le impostazioni del vecchio plugin. Crea con il vecchio plugin le spedizioni degli ordini ancora aperti.
2. Disattiva e disinstalla il vecchio plugin (*MyParcel*, nome tecnico `MyPaShopware`).
3. Aggiorna Shopware alla 6.7.12 o a una versione 6.7 più recente.
4. [Installa questo plugin](#1-installare-il-plugin) e [collega il tuo account](#3-collegare-il-plugin-api-key).
5. Inserisci di nuovo le tue impostazioni in **Settings → Extensions → MyParcel**.
6. Collega i tuoi metodi di spedizione a un tipo di pacco, vedi [Allowed shipping methods](#allowed-shipping-methods). Il vecchio plugin ha creato un metodo di spedizione *MyParcel* (o *SendMyParcel*). La disinstallazione non lo rimuove, quindi puoi collegare quello o usare il tuo.
7. Inserisci di nuovo le impostazioni MyParcel dei tuoi prodotti, nella scheda **MyParcel** della pagina prodotto.
8. Il tuo tema o un modello di email usa template o dati del vecchio plugin? Rimuovi quelle parti.
9. Fai un ordine di test e crea una spedizione per quell'ordine.

Tutti i passaggi sono in [UPGRADE.md](https://github.com/myparcelnl/shopware/blob/main/UPGRADE.md).

## 3 · Collegare il plugin (API key)
Apri **Settings → Extensions → MyParcel**. Puoi anche cliccare **Open extension** nel menu contestuale del plugin in **Extensions → My extensions**.

![La barra di connessione del plugin: lo stato Connected to MyParcel e i pulsanti Edit API key, Edit webhooks e Debugging.](../../platforms/images/shopware/01-connection-bar.png)

1. Clicca **Edit API key**.
2. Incolla la key dal tuo backoffice MyParcel.
3. Salva. Lo stato diventa *Connected to MyParcel*.

L'API key e tutte le impostazioni valgono per tutta l'installazione Shopware, per tutti i canali di vendita. Un account belga usa automaticamente SendMyParcel.

::: tip Chi può aprire il plugin?
Un utente ha bisogno del permesso **Use MyParcel**. Impostalo in **Settings → Users & permissions → Roles → Detailed privileges**. Un utente admin ce l'ha già.
:::

::: warning Non funziona?
Cause più comuni: uno spazio copiato prima o dopo la key · una key di un altro account MyParcel · l'utente non ha il permesso *Use MyParcel*.
:::

## 4 · Impostazioni · Orders
La prima scheda imposta come gli ordini passano da Shopware a MyParcel.

![La scheda Orders: General, Order status automation, Track & Trace, Default weights e Order notes.](../../platforms/images/shopware/02-orders-tab.png)

### General
- **Concept shipments**. Attivo: la spedizione resta una bozza in MyParcel, e puoi ancora modificarla. Disattivo: la spedizione viene registrata subito presso il vettore. *Attivo durante la configurazione, disattivo quando tutto funziona bene.*
- **Automated processing**: lo stato dell'ordine con cui il plugin esporta un ordine a MyParcel: *None*, *Open*, *In Progress*, *Done* o *Cancelled*. Il plugin non controlla se l'ordine è pagato. Inizia con *None*.
- **Send return email**: quando crei un'etichetta di reso, MyParcel la invia al cliente via email.
- **Save customer address to address book**: gli indirizzi degli ordini vanno nella tua rubrica MyParcel.
- **Share customer information**: invia l'indirizzo email e il numero di telefono del cliente a MyParcel. MyParcel usa l'indirizzo email per la sua email Track & Trace. *Consigliato attivo.*

### Order status automation
Collega gli eventi MyParcel agli stati degli ordini di Shopware, così lo stato segue il pacco senza lavoro manuale.

- **Order status on label create**: lo stato dell'ordine quando viene creata un'etichetta, per esempio *In Progress*.
- **Order status when label scanned**: lo stato dell'ordine quando il vettore scansiona l'etichetta.
- **Order status when delivered**: lo stato dell'ordine quando il pacco è consegnato, per esempio *Done*.
- **Send notification after**: quando viene inviata l'email Track & Trace.

::: warning Shopware accetta solo transizioni dirette
Shopware cambia lo stato dell'ordine solo se esiste una transizione diretta dallo stato attuale al nuovo. Altrimenti l'ordine mantiene il suo stato. Controlla le transizioni in **Settings → Status management**.
:::

### Track & Trace
- **Track & Trace in email**: il Track & Trace nelle email del tuo shop.
- **Track & Trace in account**: il Track & Trace nell'account cliente.

Le due impostazioni sono disattivate di default. Quando una delle due è attiva e una spedizione riceve un codice a barre, il plugin aggiunge il codice a barre ai codici di tracciamento della consegna dell'ordine. Shopware usa un solo campo per le email e l'account cliente, quindi le due impostazioni hanno lo stesso effetto. Shopware mostra questi codici nell'admin e nell'account cliente, con l'URL di tracciamento del metodo di spedizione. I modelli di email predefiniti di Shopware non mostrano i codici di tracciamento. Per aggiungerli a un modello, vedi [Tracking codes nel README](https://github.com/myparcelnl/shopware#tracking-codes).

### Default weights
Il peso a vuoto dell'imballaggio. Il plugin lo aggiunge al peso dei prodotti di ogni spedizione con quel tipo di pacco.

| Impostazione | Peso a vuoto tipico |
| --- | --- |
| Base weight of a parcel (g) | 200 – 400 g |
| Base weight of a small package (g) | 100 – 200 g |
| Base weight of a mailbox package (g) | 50 – 100 g |
| Base weight of a digital stamp (g) | 10 – 30 g |

### Order notes
- **Barcode in note**: aggiunge il codice a barre Track & Trace alla nota dell'ordine. Utile per chi prepara gli ordini in magazzino.

## 5 · Impostazioni · Labels
L'aspetto delle etichette e come vengono stampate.

![La scheda Labels: Description, Direct Print, Prompt for label position e i valori predefiniti per output, formato e posizione dell'etichetta.](../../platforms/images/shopware/03-labels-tab.png)

- **Description**: testo libero sull'etichetta, per esempio un riferimento interno.
- **Direct Print**: crea l'etichetta e la stampa sul tuo gruppo di stampanti appena esporti una spedizione. *Consigliato attivo* con una stampante per etichette.
- **Prompt for label position**: chiede formato, output e posizione prima di ogni stampa. Attivo per flessibilità, disattivo per velocità.
- **Label output**: *Open label in new tab* o *Download label*.
- **Label format**: *A4 (4 per page)* o *A6 (label printer)*.
- **Label position(s) on A4**: *Top left*, *Top right*, *Bottom left*, *Bottom right*. Selezionane più di una per usare tutto il foglio.

## 6 · Impostazioni · Customs
Obbligatorio per le spedizioni fuori dall'UE. Puoi modificare questi valori per prodotto, vedi [9 · Impostazioni prodotto](#9-impostazioni-prodotto).

![La scheda Customs: Package contents, Customs code e Country of origin.](../../platforms/images/shopware/04-customs-tab.png)

- **Package contents**: *Goods*, *Samples*, *Documents*, *Gifts* o *Return shipment*. La maggior parte degli shop usa *Goods*.
- **Customs code**: il codice SA che vale per la maggior parte dei tuoi prodotti. Cercalo su [tarief.douane.nl](https://tarief.douane.nl).
- **Country of origin**: dove sono fabbricati i tuoi prodotti, non dove li conservi. Controlla questo campo: scegli tu il paese.

## 7 · Impostazioni · Checkout
Cosa vede il tuo cliente al checkout.

![La scheda Checkout: Enable delivery options, Allowed shipping methods, Price type, Delivery options title, Custom CSS, la vista dei pickup point, i campi IVA, Closed days ed Exclude parcel lockers.](../../platforms/images/shopware/05-checkout-tab.png)

### Delivery options
- **Enable delivery options**: l'interruttore principale delle opzioni di consegna MyParcel al checkout. Resta attivo finché non lo disattivi.
- **Price type**: *Included* o *Excluded*. Indica se il prezzo di consegna è incluso nel prezzo totale.
- **Delivery options title**: il titolo sopra le opzioni di consegna.
- **Custom CSS**: il tuo CSS per le opzioni di consegna, per adattarle al tuo tema.
- **Show tax fields at checkout**: i campi IVA per i clienti business.
- **Closed days**: i giorni in cui non spedisci, come i giorni festivi.
- **Exclude parcel lockers**: nasconde i locker come pickup point.

### Allowed shipping methods
Il plugin non crea metodi di spedizione. Usi i tuoi metodi di spedizione di Shopware e colleghi ciascuno a un tipo di pacco MyParcel. **Le opzioni di consegna compaiono solo per un metodo di spedizione collegato.**

![Allowed shipping methods: il metodo di spedizione Standard è collegato al tipo di pacco Package.](../../platforms/images/shopware/06-allowed-shipping-methods.png)

1. Clicca a sinistra su un tipo di pacco, per esempio **Package**.
2. Attiva i metodi di spedizione che spediscono con quel tipo di pacco.
3. Clicca **Save** in fondo alla scheda.

Un metodo di spedizione si può collegare a un solo tipo di pacco. La lista mostra *Already selected under: …* per un metodo di spedizione già collegato a un altro tipo di pacco. Disattiva **Show assigned** per nascondere i metodi di spedizione collegati a un altro tipo di pacco.

La lista a sinistra ha anche **Default** e **None**. *Default* usa tutti i tipi di pacco dei tuoi vettori. *None* disattiva le opzioni di consegna per il metodo di spedizione.

### Pickup point
- **Default view**: *List* o *Map*.
- **Allow users to switch between list and map**: *Consigliato attivo.*

## 8 · Impostazioni · Carriers
Una sotto-scheda per ogni vettore che il tuo contratto MyParcel supporta, per esempio PostNL, DPD, DHL For You, DHL Parcel Connect, DHL Europlus, DHL Freight, UPS Standard e UPS Express Saver. Ogni vettore ha la stessa struttura. Questo manuale usa **PostNL** come esempio.

![La scheda Carriers con una sotto-scheda per vettore, le impostazioni di esportazione predefinite e quelle per i resi.](../../platforms/images/shopware/07-carriers-tab.png)

### Default export settings
Le opzioni che il plugin applica a ogni nuova spedizione di questo vettore.

- **Activate age check (18+)**: per alcolici, tabacco e prodotti simili.
- **Enable signature**: il destinatario firma per il pacco.
- **Enable only recipient**: nessuna consegna ai vicini.
- **Enable direct return**: il pacco torna subito indietro se la consegna non riesce.
- **Enable larger than 100 x 70 x 58 cm**: per i pacchi grandi. Il vettore può applicare un supplemento.
- **Priority delivery**, **Disable track & trace**, **Activate receiving code**, **Enable insurance**: attivali se il tuo contratto li prevede e ti servono per la maggior parte delle spedizioni.

### Default export settings for returns
- **Default package type**: il tipo di pacco delle spedizioni di reso.
- **Enable larger than 100 x 70 x 58 cm**: per i resi grandi.

### Opzioni di consegna e consegna a domicilio
![Le opzioni di consegna di un vettore: Enable delivery options, i prezzi della consegna a domicilio, Delivery days window, Drop-off delay e Drop-off possibilities.](../../platforms/images/shopware/08-carrier-home-delivery.png)

- **Enable delivery options**: senza questo interruttore il vettore non compare al checkout.
- **Enable home delivery**: offre la consegna a casa o al lavoro.
- **Default package type**: di solito *Default* o *Package*.
- **Digital stamp price**, **Mailbox package price**, **Small package price**: il prezzo per tipo di pacco.
- **Activate international mailbox package** e **Unfranked price**: per i pacchi cassetta postale fuori dai Paesi Bassi.
- **Delivery days window**: quanti giorni in anticipo il cliente può scegliere.
- **Drop-off delay**: il numero di giorni che ti servono per evadere un ordine.
- **Drop-off possibilities**: i giorni in cui consegni i pacchi, con l'ultimo orario d'ordine per ogni giorno.

### Momenti di consegna, opzioni di spedizione e pickup point
![I momenti di consegna, le opzioni di spedizione e i pickup point di un vettore, ognuno con un campo prezzo.](../../platforms/images/shopware/09-carrier-delivery-moments.png)

- **Monday delivery**, **Standard delivery**, **Morning delivery**, **Evening delivery**: i momenti di consegna che il cliente può scegliere, ognuno con il suo prezzo.
- **Only recipient**, **Allow priority delivery (24 hours)**, **Signature**: le opzioni che il cliente può aggiungere, ognuna con il suo prezzo.
- **Enable pickup locations** e **Pickup price**: il cliente può scegliere un pickup point.

::: tip Prezzi nel carrello
Ogni supplemento delle opzioni di consegna scelte è una riga separata nel carrello, con le regole IVA delle spese di spedizione. Uno sconto per il ritiro non rende mai negative le spese di spedizione, anche dopo una promozione di spedizione gratuita.
:::

::: warning Non dimenticare di salvare
Clicca **Save** in fondo alla scheda del vettore prima di passare a un'altra scheda.
:::

## 9 · Impostazioni prodotto
Apri un prodotto e vai alla scheda **MyParcel**. Qui modifichi le impostazioni generali per questo prodotto. Ogni variante ha le sue impostazioni. Salva con il pulsante **Save** del prodotto.

![La scheda MyParcel di un prodotto: MyParcel options, Product delivery options, Product customs options e Product export options.](../../platforms/images/shopware/10-product-myparcel.png)

### MyParcel options
- **Package type**: *Default* o un tipo di pacco fisso per questo prodotto.
- **Fits**: quanti pezzi di questo prodotto entrano in un pacco cassetta postale. `-1` usa il valore predefinito.

### Product delivery options
- **Drop off delay**: giorni in più per evadere questo prodotto, per esempio per prodotti fatti su ordinazione. `-1` usa il valore predefinito.
- **Disable delivery options**: nasconde le opzioni di consegna quando questo prodotto è nel carrello. Le opzioni di consegna sono allora disattivate per tutto l'ordine.
- **Exclude parcel lockers**: nessun locker per questo prodotto.

### Product customs options
- **Country of origin**: sostituisce il valore della scheda [Customs](#6-impostazioni-customs).
- **Customs code**: il codice SA di questo prodotto.
- **External product reference**: un riferimento in un sistema esterno, per esempio il Zonos Catalog Item ID.

### Product export options
Imponi un'opzione di spedizione per questo prodotto, come **Activate age check (18+)**, **Activate signature** o **Activate insurance**. Lascia attivo **Inherit from default** per usare l'impostazione del vettore.

## 10 · Ordini ed etichette
### La lista ordini
**Orders → Overview** ha una colonna **MyParcel**. Mostra per ogni spedizione il vettore, il codice a barre, il tipo di pacco e lo stato. Con i pulsanti nella colonna modifichi o esporti la spedizione di un ordine.

![La lista ordini con la colonna MyParcel: vettore, codice a barre, tipo di pacco e stato, più i pulsanti per modificare ed esportare.](../../platforms/images/shopware/11-order-list.png)

Seleziona più ordini per elaborarli in una volta. La barra sopra la lista mostra **Print**, **Export & print**, **Export** ed **Edit**.

![Due ordini selezionati con le azioni di gruppo Print, Export & print, Export ed Edit.](../../platforms/images/shopware/12-bulk-actions.png)

### La scheda MyParcel di un ordine
Apri un ordine e vai alla scheda **MyParcel**.

![La scheda MyParcel di un ordine: le opzioni di spedizione, i pulsanti Save, Export, Print ed Export & print, e la tabella Labels.](../../platforms/images/shopware/13-order-myparcel-tab.png)

- **Carrier**, **Package type** e **Delivery type** di questa spedizione.
- **Label amount**: il numero di etichette da stampare.
- **Length**, **Width**, **Height** (in cm).
- Opzioni di spedizione come **Only recipient**, **18+ check**, **Receiving code**, **Signature** e **Return**. **Inherit from default** usa l'impostazione del vettore.
- **Insurance**: l'importo assicurato.
- I pulsanti **Save**, **Export**, **Print** ed **Export & print**.
- La tabella **Labels** con, per ogni etichetta, il codice Track & Trace, lo stato e l'ultimo aggiornamento.

::: warning Salva prima di stampare
Hai modificato un campo? Clicca **Save** prima di stampare, altrimenti MyParcel usa i valori vecchi.
:::

### Workflow: per ordine
1. Apri l'ordine e vai alla scheda **MyParcel**.
2. Controlla il vettore, il tipo di pacco e le opzioni.
3. Clicca **Export & print**.

### Workflow: in blocco
1. Seleziona gli ordini in **Orders → Overview**.
2. Clicca **Export & print**.

::: tip Completamente automatico
Imposta *Automated processing* nella scheda [Orders](#4-impostazioni-orders) su uno stato e disattiva *Concept shipments*. Ogni ordine con quello stato diventa allora una spedizione senza passaggi in più. Il plugin non controlla se l'ordine è pagato.
:::

## 11 · L'esperienza di checkout
Le opzioni di consegna compaiono nella pagina di conferma del checkout, sotto i metodi di spedizione. Il cliente le vede quando:

- *Enable delivery options* è attivo nella scheda [Checkout](#7-impostazioni-checkout);
- il carrello contiene prodotti da consegnare, e nessun prodotto ha *Disable delivery options* attivo;
- il metodo di spedizione scelto è collegato a un tipo di pacco in [Allowed shipping methods](#allowed-shipping-methods).

![Il checkout della Storefront di Shopware: il metodo di spedizione Standard con sotto le opzioni di consegna MyParcel: una scelta di giorni di consegna, le fasce orarie di PostNL, DPD e DHL For You, Signature, Only recipient e l'opzione di ritiro.](../../platforms/images/shopware/14-checkout-delivery-options.png)

Il cliente sceglie tra:

- **Delivery at home or at work**: il giorno di consegna, poi il vettore e la fascia oraria della consegna. Ogni vettore con le opzioni di consegna attive mostra le proprie fasce orarie. Sotto ci sono opzioni come *Signature* e *Only recipient*.
- **Pick up at a pick-up point**: una lista o una mappa con i pickup point vicini, contrassegnati come *Most sustainable*. I pickup point sono raggruppati per vettore. Ogni pickup point mostra la distanza e gli orari di apertura.

![L'opzione di ritiro aperta: la scelta List o Map e i pickup point di DHL For You e DPD, con la loro distanza e gli orari di apertura.](../../platforms/images/shopware/15-checkout-pickup-points.png)

Per un pickup point, l'indirizzo di spedizione dell'ordine resta l'indirizzo del cliente. Il pickup point si trova nei dati MyParcel dell'ordine.

::: details Tema personalizzato?
Lo script del checkout trova gli elementi della pagina tramite i nomi di classe e gli id del tema Storefront predefinito. Un tema che li modifica può indicare i propri selettori in Twig. Vedi [Custom themes nel README](https://github.com/myparcelnl/shopware#custom-themes).
:::

## 12 · Qualcosa non funziona: diagnosi
Scorri questa tabella dall'alto verso il basso.

| Sintomo | Cosa controllare |
| --- | --- |
| **Nessuna opzione di consegna al checkout** | (1) [§7](#7-impostazioni-checkout): *Enable delivery options* attivo? (2) Il metodo di spedizione scelto è collegato in [Allowed shipping methods](#allowed-shipping-methods)? (3) [§8](#8-impostazioni-carriers): almeno un vettore con *Enable delivery options* attivo? (4) [§9](#9-impostazioni-prodotto): nessun prodotto nel carrello con *Disable delivery options* attivo? |
| **Le opzioni di consegna compaiono solo per un metodo di spedizione** | Ogni metodo di spedizione deve essere collegato a un tipo di pacco. Collega anche gli altri. |
| **Il menu MyParcel manca** | L'utente ha bisogno del permesso *Use MyParcel*, vedi [§3](#3-collegare-il-plugin-api-key). |
| **Lo stato dell'ordine non cambia** | Shopware cambia uno stato solo con una transizione diretta. Controlla *Settings → Status management*, vedi [§4](#4-impostazioni-orders). |
| **Nessun codice di tracciamento nell'email dell'ordine** | Attiva *Track & Trace in email* o *Track & Trace in account*. I modelli di email predefiniti non mostrano i codici di tracciamento. Aggiungili al modello, vedi [§4](#track-trace). |
| **Le impostazioni del vecchio plugin sono sparite** | Questo plugin non legge i dati del vecchio plugin. Inseriscile di nuovo, vedi [§2](#2-passare-dal-vecchio-plugin). |
| **Il caricamento dello ZIP non riesce** | Usa `MyParcelShopware-<version>.zip` della release, non lo ZIP *Source code*. Controlla i [requisiti di versione](#1-installare-il-plugin). |
| **Tutto parte come pacco, mai come pacco cassetta postale** | [§9](#9-impostazioni-prodotto): imposta *Package type* su *Mailbox package* e *Fits* su un numero realistico. Controlla che il metodo di spedizione sia collegato a *Mailbox package*. |

## 13 · FAQ

### Il plugin funziona su Shopware 6.5 o 6.6?
No. Per Shopware 6.5 e 6.6 usa il vecchio plugin, [myparcelnl/shopware6](https://github.com/myparcelnl/shopware6).

### Il plugin crea metodi di spedizione?
No. Usa i tuoi metodi di spedizione e collegali in [Allowed shipping methods](#allowed-shipping-methods).

### Posso usare impostazioni diverse per canale di vendita?
No. L'API key e le impostazioni valgono per tutta l'installazione, per tutti i canali di vendita.

### Come cambio l'indirizzo del mittente sull'etichetta?
L'indirizzo del mittente viene dal tuo backoffice MyParcel (*Impostazioni shop → Generale*), non da Shopware.

### Il cliente sceglie un pickup point: dove lo vedo?
Nei dati MyParcel dell'ordine e sull'etichetta. L'indirizzo di spedizione dell'ordine resta l'indirizzo del cliente.

### Il plugin costa?
No. Il plugin è gratuito. Paghi solo le spedizioni, secondo la tua tariffa MyParcel.

## Risorse e supporto
- [github.com/myparcelnl/shopware ↗](https://github.com/myparcelnl/shopware): codice sorgente, README e issue.
- [github.com/myparcelnl/shopware/releases ↗](https://github.com/myparcelnl/shopware/releases): changelog e download ZIP.
- [backoffice.myparcel.nl ↗](https://backoffice.myparcel.nl): account, API key, fatturazione.
- [Contatta il supporto MyParcel](../../contact.md): **023 - 30 30 315** · [info@myparcel.nl](mailto:info@myparcel.nl).

Questo manuale descrive l'[ultima release](https://github.com/myparcelnl/shopware/releases/latest) del plugin. I nomi o l'ordine dei campi possono variare leggermente tra le versioni.
