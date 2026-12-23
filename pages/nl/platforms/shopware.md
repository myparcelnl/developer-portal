---
title: Shopware 6.7
description: "Van nul naar verzonden pakket op Shopware 6.7: installeer de plugin, koppel je MyParcel-account, koppel je verzendmethoden en verstuur je eerste label. Met snelstart, settings-naslag, product- en orderinstellingen, de checkout en een diagnose-tabel."
---

::: tip In het kort
De MyParcel-plugin verbindt je Shopware 6.7-shop met MyParcel. Klanten kiezen in de checkout een bezorgmoment of afhaalpunt, jij maakt en print labels vanuit de Shopware-admin, en de plugin kan de barcode als trackingcode bij de order zetten. Geen code nodig: alles gaat via de admin.
:::

::: warning Shopware 6.5 of 6.6?
Deze handleiding is voor de plugin voor **Shopware 6.7**, [myparcelnl/shopware](https://github.com/myparcelnl/shopware). Voor Shopware 6.5 en 6.6 gebruik je de oude plugin, [myparcelnl/shopware6](https://github.com/myparcelnl/shopware6), met de [handleiding](https://developer.myparcel.nl/nl/documentatie/15.shopware.html) daarvan. Stap je over van de oude plugin? Lees dan eerst [Overstappen van de oude plugin](#2-overstappen-van-de-oude-plugin).
:::

In deze handleiding staan de labels van Shopware en de plugin in het Engels, zoals op de screenshots.

## Snelstart: in 15 minuten je eerste pakket
Genoeg om vandaag je eerste echte order te versturen. Dieper configureren doe je later via [Wat zoek je?](#wat-zoek-je) hieronder.

1. **Account.** Heb je nog geen MyParcel-account? Maak er een aan via [myparcel.nl/register](https://www.myparcel.nl/register).
2. **API-key kopiëren.** Log in op [backoffice.myparcel.nl](https://backoffice.myparcel.nl) → *Shopinstellingen → Integratie* → kopieer de API-key.
3. **Plugin installeren.** Download `MyParcelShopware-<version>.zip` via de [laatste release](https://github.com/myparcelnl/shopware/releases/latest). In Shopware: **Extensions → My extensions → Upload extension** → kies de ZIP. Klik **Install** en activeer de plugin.
4. **Plugin koppelen.** Ga naar **Settings → Extensions → MyParcel**, klik **Edit API key**, plak je key en sla op. Bovenaan staat dan *Connected to MyParcel*.
5. **Verzendmethode koppelen.** Koppel op het tabblad **Checkout**, onder *Allowed shipping methods*, je verzendmethode aan een pakkettype, bijvoorbeeld *Standard* aan *Package*. Klik **Save**.
6. **Eerste label.** Open een betaalde order, ga naar het tabblad **MyParcel** en klik **Export & print**. Je PDF opent.

::: tip Klaar als je dit ziet
- Bovenaan de plugininstellingen: *Connected to MyParcel*
- In de checkout: de MyParcel-bezorgopties onder de verzendmethoden
- In het orderoverzicht: de barcode van je testzending in de kolom *MyParcel*
:::

## Wat zoek je?
| Wat wil je doen? | Ga naar |
| --- | --- |
| Voor het eerst opzetten | [Snelstart](#snelstart-in-15-minuten-je-eerste-pakket) |
| Overstappen van de oude plugin voor Shopware 6.5 of 6.6 | [2 · Overstappen van de oude plugin](#2-overstappen-van-de-oude-plugin) |
| Bezorgopties in de checkout tonen | [7 · Settings · Checkout](#7-settings-checkout) |
| Een specifieke instelling opzoeken | [4 · Settings · Orders](#4-settings-orders) tot [8 · Settings · Carriers](#8-settings-carriers) |
| Per product een afwijkende instelling | [9 · Productinstellingen](#9-productinstellingen) |
| Labels maken en printen | [10 · Orders en labels](#10-orders-en-labels) |
| Wat een klant in de checkout ziet | [11 · De checkout-ervaring](#11-de-checkout-ervaring) |
| Iets werkt niet | [12 · Iets werkt niet: diagnose](#12-iets-werkt-niet-diagnose) |
| Antwoord op een veelgestelde vraag | [13 · FAQ](#13-faq) |

## 1 · Plugin installeren
::: warning Versie-eisen
De plugin werkt op **Shopware 6.7.12** en nieuwere 6.7-versies. Vanaf pluginversie 1.1 is **PHP 8.3 tot en met 8.5** nodig; versie 1.0 werkt ook op PHP 8.2. Zie de [requirements in de README](https://github.com/myparcelnl/shopware#requirements).
:::

Voordat je in Shopware begint, regel je dit in je MyParcel-backoffice:

1. **Factuur- en retouradres**: *Shopinstellingen → Algemeen*. Dit komt op al je labels.
2. **Vervoerders activeren**: *Shopinstellingen → Vervoerders*. Alleen ingeschakelde vervoerders verschijnen later in de plugin.
3. **API-key genereren**: *Shopinstellingen → Integratie*.

Installeer daarna de plugin:

1. Download `MyParcelShopware-<version>.zip` via de [laatste release](https://github.com/myparcelnl/shopware/releases/latest). Gebruik niet de ZIP *Source code*: daarin zitten geen gebouwde bestanden en geen dependencies.
2. Ga in de Shopware-admin naar **Extensions → My extensions** en klik **Upload extension**. Kies de ZIP.
3. Klik **Install** naast MyParcel en activeer de plugin.

Bijwerken doe je op dezelfde manier: upload de ZIP van de nieuwe release en klik **Update**.

::: details Installeren via de console
Pak de ZIP uit in `custom/plugins`, zodat je `custom/plugins/MyParcelShopware` krijgt. Voer daarna in de hoofdmap van je shop de commando's uit de [installatiesectie van de README](https://github.com/myparcelnl/shopware#installation) uit.
:::

## 2 · Overstappen van de oude plugin
De oude plugin, [myparcelnl/shopware6](https://github.com/myparcelnl/shopware6), werkt niet op Shopware 6.7. Deze plugin is een nieuwe plugin, geen update van de oude. Je vervangt de oude plugin en stelt deze opnieuw in.

::: warning Wat niet meegaat
Deze plugin leest de gegevens van de oude plugin niet. Je voert de API-key, de instellingen en de MyParcel-instellingen van je producten opnieuw in. Zendingen die je met de oude plugin maakte, blijven in je MyParcel-account, maar deze plugin toont ze niet bij de orders.
:::

1. **Voordat je Shopware bijwerkt**, noteer je de instellingen van de oude plugin. Maak de zendingen van openstaande orders nog met de oude plugin.
2. Deactiveer en verwijder de oude plugin (*MyParcel*, technische naam `MyPaShopware`).
3. Werk Shopware bij naar 6.7.12 of een nieuwere 6.7-versie.
4. [Installeer deze plugin](#1-plugin-installeren) en [koppel je account](#3-plugin-koppelen-api-key).
5. Voer je instellingen opnieuw in via **Settings → Extensions → MyParcel**.
6. Koppel je verzendmethoden aan een pakkettype, zie [Allowed shipping methods](#allowed-shipping-methods). De oude plugin maakte een verzendmethode *MyParcel* (of *SendMyParcel*). Het verwijderen haalt die niet weg, dus je kunt die koppelen of je eigen verzendmethode gebruiken.
7. Voer de MyParcel-instellingen van je producten opnieuw in, op het tabblad **MyParcel** van de productpagina.
8. Gebruikt je thema of een mailtemplate templates of gegevens van de oude plugin? Haal die delen weg.
9. Plaats een testorder en maak er een zending voor.

De volledige stappen staan in [UPGRADE.md](https://github.com/myparcelnl/shopware/blob/main/UPGRADE.md).

## 3 · Plugin koppelen (API-key)
Open **Settings → Extensions → MyParcel**. Je kunt ook **Open extension** kiezen in het contextmenu van de plugin in **Extensions → My extensions**.

![De verbindingsbalk van de plugin: de status Connected to MyParcel en de knoppen Edit API key, Edit webhooks en Debugging.](../../platforms/images/shopware/01-connection-bar.png)

1. Klik **Edit API key**.
2. Plak de key uit je MyParcel-backoffice.
3. Sla op. De status verandert in *Connected to MyParcel*.

De API-key en alle instellingen gelden voor de hele Shopware-installatie, voor alle saleskanalen. Een Belgisch account gebruikt automatisch SendMyParcel.

::: tip Wie kan de plugin openen?
Een gebruiker heeft de rechten **Use MyParcel** nodig. Die stel je in via **Settings → Users & permissions → Roles → Detailed privileges**. Een admin-gebruiker heeft ze al.
:::

::: warning Werkt het niet?
Meest voorkomende oorzaken: een spatie voor of na de key gekopieerd · een key van een ander MyParcel-account · de gebruiker heeft de rechten *Use MyParcel* niet.
:::

## 4 · Settings · Orders
Het eerste tabblad bepaalt hoe orders van Shopware naar MyParcel gaan.

![Het tabblad Orders: General, Order status automation, Track & Trace, Default weights en Order notes.](../../platforms/images/shopware/02-orders-tab.png)

### General
- **Concept shipments**. Aan: de zending blijft een concept in MyParcel, en je kunt hem nog aanpassen. Uit: de zending wordt direct bij de vervoerder aangemeld. *Aan tijdens het opzetten, uit zodra alles stabiel loopt.*
- **Automated processing**: de orderstatus waarbij de plugin een order naar MyParcel exporteert: *None*, *Open*, *In Progress*, *Done* of *Cancelled*. De plugin controleert niet of de order betaald is. Begin met *None*.
- **Send return email**: als je een retourlabel maakt, mailt MyParcel dat naar de klant.
- **Save customer address to address book**: adressen van orders gaan naar je MyParcel-adresboek.
- **Share customer information**: stuurt het e-mailadres en telefoonnummer van de klant naar MyParcel. MyParcel gebruikt het e-mailadres voor zijn track & trace-mail. *Aanbevolen aan.*

### Order status automation
Koppel MyParcel-gebeurtenissen aan orderstatussen in Shopware, zodat de status het pakket volgt zonder handwerk.

- **Order status on label create**: de orderstatus als er een label is gemaakt, bijvoorbeeld *In Progress*.
- **Order status when label scanned**: de orderstatus als de vervoerder het label scant.
- **Order status when delivered**: de orderstatus als het pakket is bezorgd, bijvoorbeeld *Done*.
- **Send notification after**: wanneer de track & trace-mail verstuurd wordt.

::: warning Shopware staat alleen directe overgangen toe
Shopware wijzigt de orderstatus alleen als er een directe overgang is van de huidige status naar de nieuwe. Is die er niet, dan houdt de order zijn status. Controleer de overgangen via **Settings → Status management**.
:::

### Track & Trace
- **Track & Trace in email**: track & trace in de e-mails van je shop.
- **Track & Trace in account**: track & trace in het klantaccount.

Beide instellingen staan standaard uit. Staat een van de twee aan en krijgt een zending een barcode, dan voegt de plugin de barcode toe aan de trackingcodes van de orderlevering. Shopware gebruikt één veld voor de e-mails en het klantaccount, dus de twee instellingen hebben hetzelfde effect. Shopware toont die codes in de admin en in het klantaccount, met de tracking-URL van de verzendmethode. De standaard mailtemplates van Shopware tonen geen trackingcodes. Hoe je ze toevoegt aan een mailtemplate, lees je in [Tracking codes in de README](https://github.com/myparcelnl/shopware#tracking-codes).

### Default weights
Het leeggewicht van de verpakking. De plugin telt het op bij het productgewicht van elke zending met dat pakkettype.

| Instelling | Typisch leeggewicht |
| --- | --- |
| Base weight of a parcel (g) | 200 – 400 g |
| Base weight of a small package (g) | 100 – 200 g |
| Base weight of a mailbox package (g) | 50 – 100 g |
| Base weight of a digital stamp (g) | 10 – 30 g |

### Order notes
- **Barcode in note**: zet de track & trace-barcode in de ordernotitie. Handig voor orderpickers.

## 5 · Settings · Labels
Hoe labels eruitzien en hoe ze geprint worden.

![Het tabblad Labels: Description, Direct Print, Prompt for label position en de standaardwaarden voor labeluitvoer, -formaat en -positie.](../../platforms/images/shopware/03-labels-tab.png)

- **Description**: vrije tekst op het label, bijvoorbeeld een interne referentie.
- **Direct Print**: maakt het label en print het op je printergroep zodra je een zending exporteert. *Aanbevolen aan* met een labelprinter.
- **Prompt for label position**: vraagt voor elke print naar formaat, uitvoer en positie. Aan voor flexibiliteit, uit voor snelheid.
- **Label output**: *Open label in new tab* of *Download label*.
- **Label format**: *A4 (4 per page)* of *A6 (label printer)*.
- **Label position(s) on A4**: *Top left*, *Top right*, *Bottom left*, *Bottom right*. Kies er meer om een vel helemaal te gebruiken.

## 6 · Settings · Customs
Verplicht voor zendingen buiten de EU. Je kunt deze waarden per product aanpassen, zie [9 · Productinstellingen](#9-productinstellingen).

![Het tabblad Customs: Package contents, Customs code en Country of origin.](../../platforms/images/shopware/04-customs-tab.png)

- **Package contents**: *Goods*, *Samples*, *Documents*, *Gifts* of *Return shipment*. De meeste shops gebruiken *Goods*.
- **Customs code**: de HS-code die voor de meeste van je producten geldt. Zoek hem op via [tarief.douane.nl](https://tarief.douane.nl).
- **Country of origin**: waar je producten gemaakt zijn, niet waar je ze opslaat. Controleer dit veld: kies het land zelf.

## 7 · Settings · Checkout
Wat je klant in de checkout ziet.

![Het tabblad Checkout: Enable delivery options, Allowed shipping methods, Price type, Delivery options title, Custom CSS, de weergave van afhaalpunten, belastingvelden, Closed days en Exclude parcel lockers.](../../platforms/images/shopware/05-checkout-tab.png)

### Delivery options
- **Enable delivery options**: de hoofdschakelaar voor de MyParcel-bezorgopties in de checkout. Hij staat aan totdat je hem uitzet.
- **Price type**: *Included* of *Excluded*. Bepaalt of de bezorgprijs in de totaalprijs zit.
- **Delivery options title**: de kop boven de bezorgopties.
- **Custom CSS**: eigen CSS voor de bezorgopties, zodat ze bij je thema passen.
- **Show tax fields at checkout**: btw-velden voor zakelijke klanten.
- **Closed days**: dagen waarop je niet verzendt, zoals feestdagen.
- **Exclude parcel lockers**: verbergt pakketautomaten als afhaalpunt.

### Allowed shipping methods
De plugin maakt geen verzendmethoden. Je gebruikt je eigen Shopware-verzendmethoden en koppelt elke methode aan een MyParcel-pakkettype. **De bezorgopties verschijnen alleen bij een gekoppelde verzendmethode.**

![Allowed shipping methods: de verzendmethode Standard is gekoppeld aan het pakkettype Package.](../../platforms/images/shopware/06-allowed-shipping-methods.png)

1. Klik links op een pakkettype, bijvoorbeeld **Package**.
2. Zet de verzendmethoden aan die met dat pakkettype verzenden.
3. Klik **Save** onderaan het tabblad.

Een verzendmethode kun je aan één pakkettype koppelen. De lijst toont *Already selected under: …* bij een verzendmethode die al aan een ander pakkettype gekoppeld is. Zet **Show assigned** uit om de verzendmethoden te verbergen die aan een ander pakkettype gekoppeld zijn.

De lijst links heeft ook **Default** en **None**. *Default* gebruikt alle pakkettypes van je vervoerders. *None* zet de bezorgopties uit voor de verzendmethode.

### Afhaalpunten
- **Default view**: *List* of *Map*.
- **Allow users to switch between list and map**: *Aanbevolen aan.*

## 8 · Settings · Carriers
Een subtabblad per vervoerder die je MyParcel-contract ondersteunt, bijvoorbeeld PostNL, DPD, DHL For You, DHL Parcel Connect, DHL Europlus, DHL Freight, UPS Standard en UPS Express Saver. Elke vervoerder heeft dezelfde opbouw. Deze handleiding gebruikt **PostNL** als voorbeeld.

![Het tabblad Carriers met een subtabblad per vervoerder, de standaard exportinstellingen en de standaard exportinstellingen voor retouren.](../../platforms/images/shopware/07-carriers-tab.png)

### Default export settings
De opties die de plugin op elke nieuwe zending van deze vervoerder toepast.

- **Activate age check (18+)**: voor alcohol, tabak en vergelijkbare producten.
- **Enable signature**: de ontvanger tekent voor het pakket.
- **Enable only recipient**: niet bij de buren bezorgen.
- **Enable direct return**: het pakket gaat direct terug als bezorgen mislukt.
- **Enable larger than 100 x 70 x 58 cm**: voor grote pakketten. De vervoerder kan een toeslag rekenen.
- **Priority delivery**, **Disable track & trace**, **Activate receiving code**, **Enable insurance**: zet deze aan als je contract ze heeft en je ze voor de meeste zendingen nodig hebt.

### Default export settings for returns
- **Default package type**: het pakkettype van retourzendingen.
- **Enable larger than 100 x 70 x 58 cm**: voor grote retouren.

### Bezorgopties en thuisbezorging
![Bezorgopties van een vervoerder: Enable delivery options, de prijzen voor thuisbezorging, Delivery days window, Drop-off delay en Drop-off possibilities.](../../platforms/images/shopware/08-carrier-home-delivery.png)

- **Enable delivery options**: zonder deze schakelaar verschijnt de vervoerder niet in de checkout.
- **Enable home delivery**: biedt bezorging thuis of op het werk aan.
- **Default package type**: meestal *Default* of *Package*.
- **Digital stamp price**, **Mailbox package price**, **Small package price**: de prijs per pakkettype.
- **Activate international mailbox package** en **Unfranked price**: voor brievenbuspakjes buiten Nederland.
- **Delivery days window**: hoeveel dagen vooruit de klant kan kiezen.
- **Drop-off delay**: het aantal dagen dat je nodig hebt om een order te verwerken.
- **Drop-off possibilities**: de dagen waarop je pakketten afgeeft, met per dag het laatste bestelmoment.

### Bezorgmomenten, verzendopties en afhaalpunten
![Bezorgmomenten, verzendopties en afhaalpunten van een vervoerder, elk met een prijsveld.](../../platforms/images/shopware/09-carrier-delivery-moments.png)

- **Monday delivery**, **Standard delivery**, **Morning delivery**, **Evening delivery**: de bezorgmomenten waaruit de klant kiest, elk met een eigen prijs.
- **Only recipient**, **Allow priority delivery (24 hours)**, **Signature**: de opties die de klant kan toevoegen, elk met een eigen prijs.
- **Enable pickup locations** en **Pickup price**: de klant kan een afhaalpunt kiezen.

::: tip Prijzen in de winkelwagen
Elke toeslag van de gekozen bezorgopties is een aparte regel in de winkelwagen, met de belastingregels van de verzendkosten. Een korting op afhalen maakt de verzendkosten nooit negatief, ook niet na een promotie met gratis verzending.
:::

::: warning Vergeet niet op te slaan
Klik **Save** onderaan het vervoerderstabblad voordat je naar een ander tabblad gaat.
:::

## 9 · Productinstellingen
Open een product en ga naar het tabblad **MyParcel**. Hier wijk je voor dit product af van de algemene instellingen. Elke variant heeft eigen instellingen. Sla op met de knop **Save** van het product.

![Het tabblad MyParcel van een product: MyParcel options, Product delivery options, Product customs options en Product export options.](../../platforms/images/shopware/10-product-myparcel.png)

### MyParcel options
- **Package type**: *Default* of een vast pakkettype voor dit product.
- **Fits**: hoeveel van dit product in één brievenbuspakje passen. `-1` gebruikt de standaardwaarde.

### Product delivery options
- **Drop off delay**: extra dagen om dit product te verwerken, bijvoorbeeld voor producten op bestelling. `-1` gebruikt de standaardwaarde.
- **Disable delivery options**: verbergt de bezorgopties als dit product in de winkelwagen zit. Dan staan de bezorgopties uit voor de hele order.
- **Exclude parcel lockers**: geen pakketautomaten voor dit product.

### Product customs options
- **Country of origin**: overschrijft de waarde op het tabblad [Customs](#6-settings-customs).
- **Customs code**: de HS-code van dit product.
- **External product reference**: een referentie in een extern systeem, bijvoorbeeld de Zonos Catalog Item ID.

### Product export options
Dwing een verzendoptie af voor dit product, zoals **Activate age check (18+)**, **Activate signature** of **Activate insurance**. Laat **Inherit from default** aan om de instelling van de vervoerder te gebruiken.

## 10 · Orders en labels
### Het orderoverzicht
**Orders → Overview** heeft een kolom **MyParcel**. Die toont per zending de vervoerder, de barcode, het pakkettype en de status. Met de knoppen in de kolom bewerk of exporteer je de zending van één order.

![Het orderoverzicht met de kolom MyParcel: vervoerder, barcode, pakkettype en status, plus de knoppen om te bewerken en te exporteren.](../../platforms/images/shopware/11-order-list.png)

Selecteer meer orders om ze in één keer te verwerken. De balk boven de lijst toont **Print**, **Export & print**, **Export** en **Edit**.

![Twee geselecteerde orders met de bulkacties Print, Export & print, Export en Edit.](../../platforms/images/shopware/12-bulk-actions.png)

### Het tabblad MyParcel van een order
Open een order en ga naar het tabblad **MyParcel**.

![Het tabblad MyParcel van een order: de verzendopties, de knoppen Save, Export, Print en Export & print, en de tabel Labels.](../../platforms/images/shopware/13-order-myparcel-tab.png)

- **Carrier**, **Package type** en **Delivery type** van deze zending.
- **Label amount**: het aantal labels dat je print.
- **Length**, **Width**, **Height** (in cm).
- Verzendopties zoals **Only recipient**, **18+ check**, **Receiving code**, **Signature** en **Return**. **Inherit from default** gebruikt de instelling van de vervoerder.
- **Insurance**: het verzekerde bedrag.
- De knoppen **Save**, **Export**, **Print** en **Export & print**.
- De tabel **Labels** met per label de track & trace-code, de status en de laatste update.

::: warning Sla wijzigingen op voor je print
Een veld aangepast? Klik **Save** voordat je print, anders gebruikt MyParcel de oude waarden.
:::

### Workflow: per order
1. Open de order en ga naar het tabblad **MyParcel**.
2. Controleer de vervoerder, het pakkettype en de opties.
3. Klik **Export & print**.

### Workflow: in bulk
1. Selecteer de orders in **Orders → Overview**.
2. Klik **Export & print**.

::: tip Volledig automatisch
Zet *Automated processing* op het tabblad [Orders](#4-settings-orders) op een status, en zet *Concept shipments* uit. Elke order met die status wordt dan zonder extra stap een zending. De plugin controleert niet of de order betaald is.
:::

## 11 · De checkout-ervaring
De bezorgopties verschijnen op de bevestigingspagina van de checkout, onder de verzendmethoden. De klant ziet ze als:

- *Enable delivery options* op het tabblad [Checkout](#7-settings-checkout) aan staat;
- de winkelwagen producten bevat die bezorgd worden, en geen product *Disable delivery options* aan heeft;
- de gekozen verzendmethode gekoppeld is aan een pakkettype in [Allowed shipping methods](#allowed-shipping-methods).

![De checkout van de Shopware Storefront: de verzendmethode Standard met daaronder de MyParcel-bezorgopties: een keuze uit bezorgdagen, de tijdvakken van PostNL, DPD en DHL For You, Signature, Only recipient en de afhaaloptie.](../../platforms/images/shopware/14-checkout-delivery-options.png)

De klant kiest tussen:

- **Delivery at home or at work**: de bezorgdag, daarna de vervoerder en het tijdvak van de bezorging. Elke vervoerder met bezorgopties aan toont zijn eigen tijdvakken. Daaronder staan opties zoals *Signature* en *Only recipient*.
- **Pick up at a pick-up point**: een lijst of kaart met afhaalpunten in de buurt, gemarkeerd als *Most sustainable*. De afhaalpunten staan per vervoerder gegroepeerd. Elk afhaalpunt toont de afstand en de openingstijden.

![De opengeklapte afhaaloptie: de keuze List of Map en de afhaalpunten van DHL For You en DPD, met hun afstand en openingstijden.](../../platforms/images/shopware/15-checkout-pickup-points.png)

Kiest de klant een afhaalpunt, dan blijft het verzendadres van de order het adres van de klant. Het afhaalpunt staat in de MyParcel-gegevens van de order.

::: details Eigen thema?
Het checkoutscript vindt de onderdelen van de checkoutpagina aan de classnamen en ids van het standaard Storefront-thema. Een thema dat die wijzigt, kan in Twig eigen selectors meegeven. Zie [Custom themes in de README](https://github.com/myparcelnl/shopware#custom-themes).
:::

## 12 · Iets werkt niet: diagnose
Loop deze tabel van boven naar beneden door.

| Symptoom | Wat te checken |
| --- | --- |
| **Geen bezorgopties in de checkout** | (1) [§7](#7-settings-checkout): *Enable delivery options* aan? (2) Is de gekozen verzendmethode gekoppeld onder [Allowed shipping methods](#allowed-shipping-methods)? (3) [§8](#8-settings-carriers): minstens één vervoerder met *Enable delivery options* aan? (4) [§9](#9-productinstellingen): geen product in de winkelwagen met *Disable delivery options* aan? |
| **Bezorgopties verschijnen maar bij één verzendmethode** | Elke verzendmethode moet aan een pakkettype gekoppeld zijn. Koppel de andere ook. |
| **Het MyParcel-menu ontbreekt** | De gebruiker heeft de rechten *Use MyParcel* nodig, zie [§3](#3-plugin-koppelen-api-key). |
| **De orderstatus verandert niet** | Shopware wijzigt een status alleen bij een directe overgang. Controleer *Settings → Status management*, zie [§4](#4-settings-orders). |
| **Geen trackingcode in de ordermail** | Zet *Track & Trace in email* of *Track & Trace in account* aan. De standaard mailtemplates tonen geen trackingcodes. Voeg ze toe aan de template, zie [§4](#track-trace). |
| **Instellingen van de oude plugin zijn weg** | Deze plugin leest de gegevens van de oude plugin niet. Voer ze opnieuw in, zie [§2](#2-overstappen-van-de-oude-plugin). |
| **Uploaden van de ZIP mislukt** | Gebruik `MyParcelShopware-<version>.zip` uit de release, niet de ZIP *Source code*. Controleer de [versie-eisen](#1-plugin-installeren). |
| **Alles gaat als pakket, nooit als brievenbuspakje** | [§9](#9-productinstellingen): zet *Package type* op *Mailbox package* en *Fits* op een realistisch aantal. Controleer of de verzendmethode aan *Mailbox package* gekoppeld is. |

## 13 · FAQ

### Werkt de plugin op Shopware 6.5 of 6.6?
Nee. Gebruik voor Shopware 6.5 en 6.6 de oude plugin, [myparcelnl/shopware6](https://github.com/myparcelnl/shopware6).

### Maakt de plugin verzendmethoden aan?
Nee. Gebruik je eigen verzendmethoden en koppel ze in [Allowed shipping methods](#allowed-shipping-methods).

### Kan ik per saleskanaal andere instellingen gebruiken?
Nee. De API-key en de instellingen gelden voor de hele installatie, voor alle saleskanalen.

### Hoe pas ik het afzenderadres op het label aan?
Het afzenderadres komt uit je MyParcel-backoffice (*Shopinstellingen → Algemeen*), niet uit Shopware.

### De klant kiest een afhaalpunt: waar zie ik dat?
In de MyParcel-gegevens van de order en op het label. Het verzendadres van de order blijft het adres van de klant.

### Kost de plugin geld?
Nee. De plugin is gratis. Je betaalt alleen voor de zendingen, tegen je MyParcel-tarief.

## Bronnen & support
- [github.com/myparcelnl/shopware ↗](https://github.com/myparcelnl/shopware): broncode, README en issues.
- [github.com/myparcelnl/shopware/releases ↗](https://github.com/myparcelnl/shopware/releases): changelog & ZIP-downloads.
- [backoffice.myparcel.nl ↗](https://backoffice.myparcel.nl): account, API key, facturatie.
- [Contact MyParcel-support](../../contact.md): **023 - 30 30 315** · [info@myparcel.nl](mailto:info@myparcel.nl).

Deze handleiding beschrijft de [laatste release](https://github.com/myparcelnl/shopware/releases/latest) van de plugin. Veldnamen of hun volgorde kunnen per versie licht afwijken.
