---
title: WooCommerce
description: "Van nul naar verzonden pakket op WooCommerce: installeer de plugin, koppel je MyParcel-account, kies een shop-profiel en je verstuurt vandaag nog je eerste label. Met snelstart, shop-profielen, settings-naslag, dagelijkse workflow en een diagnose-tabel."
---

::: tip In het kort
De MyParcel-plugin verbindt je WooCommerce-shop met MyParcel. Klanten kiezen in de checkout een bezorgmoment of afhaalpunt, jij print labels vanuit WordPress en track & trace gaat automatisch naar de klant. Geen code nodig: alles via de WordPress-admin.
:::

## Snelstart: in 15 minuten je eerste pakket
Genoeg om vandaag je eerste echte order te versturen. Dieper configureren doe je via [Wat zoek je?](#wat-zoek-je) hieronder.

1. **Account.** Heb je nog geen MyParcel-account? Maak er een aan via [myparcel.nl/register](https://www.myparcel.nl/register).
2. **API-key kopiëren.** Log in op [backoffice.myparcel.nl](https://backoffice.myparcel.nl) → *Shopinstellingen → Integratie* → kopieer de API-key.
3. **Plugin installeren.** Bekijk in [§2](#2-plugin-installeren) welke versie bij je shop past. In WordPress: **Plugins → Nieuwe plugin** → zoek op *MyParcel* → **Nu installeren** → **Activeren**.
4. **Plugin koppelen.** Open **WooCommerce → MyParcel**, klik **API key wijzigen**, plak de key en klik **Opslaan**. De status-badge moet *Gekoppeld met MyParcel* tonen.
5. **Eerste label.** Open een betaalde order, scroll naar het MyParcel-blok en klik **Exporteer en print**. Je PDF-label rolt eruit.

::: tip Klaar als je dit ziet
- Bovenaan de plugin: groene status *Gekoppeld met MyParcel*
- Een testorder kun je exporteren naar MyParcel
- Je PDF-label opent (of komt in de download-map)
:::

## Wat zoek je?
| Wat wil je doen? | Ga naar |
| --- | --- |
| Voor het eerst opzetten | [Snelstart](#snelstart-in-15-minuten-je-eerste-pakket) |
| Ook koppelen via de backoffice (sales channel) | [Sales channel via de MyParcel Backoffice](#sales-channel-via-de-myparcel-backoffice) |
| Aanbevolen instellingen voor jouw type shop | [4 · Welk shop-profiel ben jij?](#4-welk-shop-profiel-ben-jij) |
| Een specifieke instelling opzoeken | [5 · Settings · Bestellingen](#5-settings-bestellingen) tot [9 · Settings · Vervoerders](#9-settings-vervoerders) |
| Per product een afwijkende instelling | [10 · Productinstellingen](#10-productinstellingen) |
| Wat een klant in de checkout ziet | [13 · De checkout-ervaring](#13-de-checkout-ervaring) |
| Bulkverwerking voor 50+ orders/dag | [14 · Dagelijks gebruik](#14-dagelijks-gebruik) |
| Iets werkt niet | [15 · Iets werkt niet: diagnose](#15-iets-werkt-niet-diagnose) |
| Antwoord op een veelgestelde vraag | [16 · FAQ](#16-faq) |
| De plugin aanpassen met code (filters en actions) | [17 · Voor developers: filters en actions](#17-voor-developers-filters-en-actions) |

## 1 · Voorbereiden in je MyParcel-account
Voordat je in WooCommerce begint, regel je vier dingen in je MyParcel-backoffice:

1. **Factuur- en retouradres**: *Shopinstellingen → Algemeen*. Dit komt op al je labels.
2. **Vervoerders activeren**: *Shopinstellingen → Vervoerders*. Alleen aangevinkte vervoerders verschijnen later in de plugin.
3. **API key genereren**: *Shopinstellingen → Integratie*.
4. **Orderinformatie importeren** (optioneel): aanzetten als je [Ordermodus](#5-settings-bestellingen) wilt gebruiken.

## 2 · Plugin installeren
::: warning Versie-eisen
Welke versie van de plugin je kunt gebruiken, hangt af van je PHP-, WordPress- en WooCommerce-versie:

| Plugin | PHP | WordPress | WooCommerce |
| --- | --- | --- | --- |
| Versie 7 | 8.3 t/m 8.6 | 6.8 of hoger | 5.0.0 of hoger |
| Versie 6 | 7.4 t/m 8.5 | 5.2 of hoger | 5.0.0 of hoger |

Versie 7 krijgt de nieuwste functies. Versie 6 krijgt alleen nog kritieke fixes en beveiligingsupdates.

De WordPress-pluginstore kan een oudere versie aanbieden. Staat de versie die bij je shop past er niet in? Download die versie dan via [github.com/myparcelnl/woocommerce/releases](https://github.com/myparcelnl/woocommerce/releases) en installeer hem handmatig.

Wil je van versie 6 naar versie 7? Zet je shop eerst op PHP 8.3 of hoger en WordPress 6.8 of hoger, en installeer daarna versie 7. Kan dat nog niet? Blijf dan op versie 6.
:::

1. In WordPress-admin: **Plugins → Nieuwe plugin**.
2. Zoek op *MyParcel*.
3. Bij *WooCommerce MyParcel* op **Nu installeren**, daarna **Activeren**.
4. Er verschijnt een nieuw menu-item **WooCommerce → MyParcel**.

::: details Liever handmatig installeren?
Download de release-ZIP van de versie die bij je shop past via [github.com/myparcelnl/woocommerce/releases](https://github.com/myparcelnl/woocommerce/releases) en upload via **Plugins → Nieuwe plugin → Plugin uploaden**.
:::

## Sales channel via de MyParcel Backoffice
::: warning Voor je dit instelt
Een sales channel is optioneel en nog niet beschikbaar op elk account. De plugin werkt ook zonder. Een sales channel voegt directe order-synchronisatie toe, en in sommige situaties ontstaan er dubbele orders. Zie [14 · Dagelijks gebruik](#14-dagelijks-gebruik) om dat te voorkomen.
:::

Naast het koppelen van de plugin met je API key (zie [Plugin koppelen](#3-plugin-koppelen-api-key)) kun je WooCommerce ook registreren als **Sales channel** in je MyParcel-backoffice. De plugin verzorgt de WooCommerce-checkout en -instellingen; de sales channel laat MyParcel rechtstreeks via de REST API met je shop praten en je bestellingen ophalen.

::: tip Wat doet elke koppeling?
- De **plugin + API key** (zie [Plugin koppelen](#3-plugin-koppelen-api-key)) voegt bezorgopties toe aan de WooCommerce-checkout en laat je verzenden vanuit WordPress beheren.
- De **Sales channel** (deze sectie) laat MyParcel je bestellingen rechtstreeks uit WooCommerce ophalen en beheer je vanuit de backoffice.
:::

### De sales channel aanmaken
1. Log in op [backoffice.myparcel.com](https://backoffice.myparcel.com) en ga naar **Shop settings → Sales Channels** (Shopinstellingen → Verkoopkanalen).
2. Klik rechtsboven op **Add sales channel** (Verkoopkanaal toevoegen).

![Het overzicht Sales Channels in de MyParcel-backoffice, met rechtsboven de knop Add sales channel.](../../platforms/images/woocommerce/backoffice-sales-channels.png)

3. Vul een **Name** (Naam) in waaraan je het kanaal herkent (bijv. *Mijn WooCommerce-shop*).
4. Kies bij **Type of sales channel** (Type verkoopkanaal) voor **WooCommerce**.
5. Vul je **Webshop URL** in: het adres van je WooCommerce-shop (bijvoorbeeld `https://jouw-shop.nl`).
6. Klik op **Save** (Opslaan). Het kanaal wordt aangemaakt en krijgt een label **Missing data** (Gegevens ontbreken) tot je de inloggegevens toevoegt.

![Een WooCommerce sales channel toevoegen: kies het type en vul je webshop-URL in, klik dan op Save.](../../platforms/images/woocommerce/backoffice-add-channel.png)

### Het kanaal authenticeren (consumer key & secret)
WooCommerce laat MyParcel je bestellingen lezen met een **Consumer key** en **Consumer secret** uit zijn REST API.

1. Ga in je **WooCommerce**-beheer naar **WooCommerce → Settings → Advanced → REST API** en klik op **Add key**. Geef een omschrijving, zet **Permissions** op *Read/Write* en genereer de sleutel. WooCommerce toont de Consumer key en Consumer secret maar één keer, dus kopieer ze nu.
2. Open in de backoffice het kanaal en klik op **Set credentials** (Gegevens instellen).
3. Plak in de dialoog **Replace key and secret** (Key en secret vervangen) de **Consumer key** en **Consumer secret**.
4. Klik op **Connect** (Verbinden).

![De dialoog "Replace key and secret" vraagt om je WooCommerce Consumer key en Consumer secret.](../../platforms/images/woocommerce/backoffice-credentials.png)

Zodra de verbinding er is, verdwijnt het label **Missing data**, toont het kanaal **Connected** (Verbonden) en begint MyParcel je WooCommerce-bestellingen te synchroniseren.

::: warning Lukt verbinden niet?
Meest voorkomende oorzaken: een extra spatie meegeplakt bij de key of secret · de REST API-sleutel is met alleen *Read* aangemaakt in plaats van *Read/Write* · de **Webshop URL** wijst naar een andere shop of mist `https://`.
:::

### Wat gebeurt er als je een zending exporteert
Je exporteert en print een zending vanuit de bestellingenlijst of vanaf de order-detailpagina ([§12](#12-de-order-detailpagina)). Wat je in je MyParcel-backoffice krijgt, hangt af van wat er eerst was: de zending of de order.

| Wat je doet | Wat er in de backoffice gebeurt |
| --- | --- |
| Je exporteert de zending **voordat** de sales channel de order heeft geïmporteerd | Eén order, gekoppeld aan je zending, onder **Actief**, zonder de optionele metadata zoals producten (afhankelijk van account features), omdat de zending al bestond voordat de sales channel de order synchroniseerde. |
| Je exporteert de zending **nadat** de sales channel de order heeft geïmporteerd | Twee orders: de geïmporteerde order mét metadata, plus een tweede order uit je export, onder **Actief** en zonder metadata. |
| Je exporteert geen zending vanuit de plugin | Eén order via de sales channel, onder **Te importeren** of **Actief**, afhankelijk van instellingen in de backoffice. |

::: warning Exporteer niet vanuit de plugin
Gebruik je een sales channel? Maak de zending dan aan en print het label vanuit de MyParcel-backoffice. Alleen zo houd je één order met alle gegevens. Zie [§14 · Dagelijks gebruik](#14-dagelijks-gebruik).
:::

## 3 · Plugin koppelen (API-key)
Open **WooCommerce → MyParcel**. Bovenaan zie je drie knoppen (*API key wijzigen*, *Webhooks wijzigen*, *Debugopties*) plus de status-badge.

![MyParcel koppelingsbalk: Gekoppeld met MyParcel + drie actieknoppen.](../../platforms/images/woocommerce/connection-bar.svg) De koppelingsbalk verschijnt op élke plugin-pagina.

1. Klik **API key wijzigen**.
2. Plak de key uit je MyParcel-backoffice.
3. Klik **Opslaan**. Binnen enkele seconden wisselt de status naar *Gekoppeld met MyParcel*.

::: warning Werkt het niet?
Meest voorkomende oorzaken: niet op *Opslaan* geklikt · spatie meegekopieerd vóór/na de key · key van een andere shop · plugin draait op andere omgeving (live vs sandbox) dan je MyParcel-account.
:::

### Wat doet de plugin in je WordPress-admin?
| Waar? | Wat kun je er? |
| --- | --- |
| **WooCommerce → MyParcel** | Settingspagina met vijf tabs (Bestellingen, Labels, Douane, Checkout, Vervoerders). |
| **WooCommerce → Bestellingen** | Extra kolom *MyParcel* per order + bulk-acties voor exporteren & printen. |
| **Order-detailpagina** | *MyParcel*-box om per order vervoerder/pakkettype/verzekering in te stellen en labels aan te maken. |
| **Product-detailpagina** | *MyParcel*-tab in *Productgegevens* voor product-specifieke instellingen. |

## 4 · Welk shop-profiel ben jij?
Vier typische profielen met aanbevolen settings. Eén kiezen, instellingen overnemen, dan met [5 · Settings](#5-settings-bestellingen) finetunen.

### Klein: paar orders per dag, alleen NL
| Instelling | Aanbevolen | Waarom |
| --- | --- | --- |
| Ordermodus | Aan | Volledige order naar MyParcel |
| Concept zendingen | Aan | Houdt je in controle terwijl je leert |
| Automatisch verwerken | Geen | Per order zelf op *Exporteren* klikken |
| Label formaat | A4 (4 per pagina) | Geen labelprinter nodig |
| Alleen PostNL | Aan | Standaard NL-vervoerder |
| Verzekering: *Verzekeren vanaf €* | 250 | Pakketten boven €250 automatisch verzekerd |

### Drukke shop: 50+ orders/dag
| Instelling | Aanbevolen | Waarom |
| --- | --- | --- |
| Concept zendingen | Uit | Sneller: labels direct definitief |
| Automatisch verwerken | *In behandeling* | Geen klikken meer per order |
| Label formaat | A6 (Zebra/Brother labelprinter) | Sneller printen |
| Meteen afdrukken | Aan | Print-flow zonder klikken |
| Bulk-export | 2–3× per dag | Op de orderlijst |
| Verwerkingstijd | 2 dagen in piek | Realistisch venster voor klant |
| PostNL + DHL For You | Beide aan | Brede dekking |

### Brievenbus-only: koffie, kaarten, cosmetica
| Instelling | Aanbevolen | Waarom |
| --- | --- | --- |
| Verzendklasse `Brievenbus` | Aanmaken in *WooCommerce → Verzending → Verzendklasses* | Producten daaraan koppelen |
| *Checkout → Toegestane verzendmethoden* | Methode → *Brievenbuspakket* | Eén methode per pakkettype |
| Bezorgopties tonen | Uit | Bij brievenbus geen tijdkeuze |
| Verzekering | Uit | Niet beschikbaar voor brievenbuspakje |

### Dure sieraden / hoogwaardige producten
| Instelling | Aanbevolen | Waarom |
| --- | --- | --- |
| Standaard handtekening | Aan | Bezorger laat klant tekenen |
| Standaard alleen ontvanger | Aan | Geen buren |
| Verzekering | Vanaf €0, tot €2500, percentage 100% | Volledige dekking |
| Avondbezorging + afhaalpunten | Uit | Vermindert verlies/diefstal |
| Aparte adresvelden + Adressenwidget | Aan | Minimale typfouten |

### Internationaal verzenden
| Instelling | Aanbevolen | Waarom |
| --- | --- | --- |
| Deel klantinformatie | Aan | Telefoon vereist voor douane |
| Douane-tab | Volledig invullen | HS-code, herkomstland, *Goederen* |
| DHL Parcel Connect | Aan | Voor Europa |
| UPS / DHL Express | Aan | Voor wereldwijd |

## 5 · Settings · Bestellingen
De eerste en belangrijkste tab: hier bepaal je hoe orders door je shop stromen.

![Bestellingen-tab: Algemeen, Automatisering orderstatus, Track & Trace, Standaard gewichten, Bestelnotities.](../../platforms/images/woocommerce/bestellingen.jpg)

### Algemeen
- **Ordermodus**. Aan: volledige order (klantdata, productregels, notities) naar MyParcel. Uit: alleen een label. *Aanbevolen aan*, mits *Orderinformatie importeren* in MyParcel ook aan staat.
- **Concept zendingen**. Aan: zending blijft concept in MyParcel. Uit: direct aanmelden bij vervoerder. *Aan tijdens setup, uit als alles draait.*
- **Automatisch verwerken**: Welke WooCommerce-status triggert automatische export? *Geen* / *Wachtend op betaling* / *In behandeling* / *Afgerond*. Begin met *Geen*.
- **Stuur retour e-mail**: Als je een retourlabel aanmaakt, stuurt MyParcel het per e-mail naar de klant. *Aanbevolen voor mode/schoenen.*
- **Klantadres opslaan in adresboek**: Adressen belanden in je MyParcel-adresboek.
- **Deel klantinformatie**: E-mail + telefoon naar MyParcel. Nodig voor track & trace-mail én verplicht voor internationaal. *Aanbevolen aan.*

### Automatisering orderstatus
Laat de WooCommerce-orderstatus automatisch meelopen met het verzendproces.

- **Bestelstatus bij label aanmaken**: typisch *In behandeling*.
- **Bestelstatus bij label scannen**: typisch *Afgerond*.
- **Bestelstatus bij bezorging**: bij *Afgerond* (als nog niet eerder).
- **Stuur notificatie na**: welke statusovergang een WooCommerce-mail triggert.

### Track & Trace
- **Track & Trace in e-mail**: link in WooCommerce order-bevestiging. *Aanbevolen aan.*
- **Track & Trace in account**: link op *Mijn account*-pagina van klant.

### Standaard gewichten
Elk pakkettype heeft een leeg-gewicht. MyParcel telt dit op bij het productgewicht.

| Pakkettype | Typisch leeg-gewicht |
| --- | --- |
| Pakket (bruine doos) | 200 – 400 g |
| Klein pakket | 100 – 200 g |
| Brievenbuspakje | 50 – 100 g |
| Digitale postzegel | 10 – 30 g |

### Bestelnotities
- **Barcode in notitie**: Track & Trace-code als orderopmerking.
- **Barcode in notitie titel**: prefix vóór de code. Standaard: `Track & Trace code:`.

## 6 · Settings · Labels
Alles wat te maken heeft met het etiket zelf: tekst, formaat en print-gedrag.

![Labels-tab: Omschrijving (met variabelen), Meteen afdrukken, Label positie opvragen, Label uitvoer en Label formaat.](../../platforms/images/woocommerce/labels-tab.svg)

### Omschrijving op het label
Variabelen worden automatisch ingevuld bij het aanmaken van het label:

| Variabele | Wordt |
| --- | --- |
| `[DELIVERY_DATE]` | Bezorgdatum |
| `[ORDER_ID]` | WooCommerce-ordernummer |
| `[PRODUCT_ID]` | Product-ID |
| `[PRODUCT_NAME]` | Productnaam |
| `[PRODUCT_QTY]` | Aantal |
| `[PRODUCT_SKU]` | SKU |
| `[CUSTOMER_NOTE]` | Opmerking van de klant |

**Voorbeelden:** `Order [ORDER_ID]` · `[ORDER_ID] · [PRODUCT_QTY]× [PRODUCT_NAME]`

### Printgedrag
- **Meteen afdrukken**: toon PDF direct na export.
- **Label positie opvragen**: vraag telkens welke posities op een A4 je wilt gebruiken.

### Standaardwaarden
- **Label uitvoer**: *Open in nieuw tabblad* (handmatig printen via browser) of *Download label*.
- **Label formaat**: *A4 (4 per pagina)* voor standaardprinter, *A6 (labelprinter)* voor Zebra/Brother.

## 7 · Settings · Douane
Verplicht bij zendingen buiten de EU (VK, Zwitserland, VS, Noorwegen, Canada…). Deze waarden komen op het CN22/CN23-formulier dat aan het label vastzit.

![Douane-tab met drie velden: Inhoud pakket, HS-code, Herkomstland.](../../platforms/images/woocommerce/douane-tab.svg)

- **Inhoud pakket**: *Goederen* (standaard voor webshops), *Documenten*, *Cadeau*, *Commercieel monster*, *Retourzending*.
- **HS-code**: geharmoniseerde douanecode. Zoek op [tarief.douane.nl](https://tarief.douane.nl). Voorbeelden: `6109.10` (T-shirts), `9503.00` (speelgoed), `3304.99` (make-up).
- **Herkomstland**: waar het product vandaan komt (niet waar je het opslaat).

## 8 · Settings · Checkout
Wat je klant ziet en kan kiezen bij het afrekenen.

![Checkout-tab: adresvelden, bezorgopties-widget, mapping van verzendmethoden, prijsweergave, afhaalpunten.](../../platforms/images/woocommerce/checkout-tab.svg)

### Adresvelden
- **Gebruik aparte adresvelden**: splitst Straat in Straat + Huisnummer + Toevoeging. *Aanbevolen aan*, voorkomt onbestelbare pakketten.
- **MyParcel Adressenwidget (BETA)**: autocomplete op NL-postcode + huisnummer.

### Bezorgopties
- **Bezorgopties tonen**: master-schakelaar voor de checkout-widget. *Aanbevolen aan.*
- **Bezorgopties tonen voor backorders**: ook tonen bij niet-op-voorraad producten.
- **Positie in checkout**: *Na factuuradres*, *Na verzendadres*, of *Na orderopmerking*.
- **Toegestane verzendmethoden**: koppel elke WooCommerce-verzendmethode aan een pakkettype (*Standaard*, *Pakket*, *Klein pakket*, *Brievenbuspakket*, *Digitale postzegel*, *Ongefrankeerd*). *Eén methode = één pakkettype.*
- **Prijs type**: *Inbegrepen* (totaalprijs) of *Meerkosten* (alleen het verschil).
- **Bezorgopties titel**: kop boven de widget.
- **Custom CSS**: eigen styling.

::: tip Zakelijk en particulier zien andere opties
Vanaf plugin-versie 6.8.0 biedt de checkout zakelijke klanten de bezorgopties die hun vervoerder werkelijk voor zakelijke zendingen heeft, en dat zijn niet altijd dezelfde als voor particulieren. De plugin leidt dit af uit de bedrijfsnaam in het bezorgadres: staat die ingevuld, dan telt de order als zakelijk. Er valt niets in te stellen, het volgt de vervoerder. De technische kant staat bij de [Delivery Options-widget](/platforms/delivery-options.html#business-and-consumer-delivery-options).
:::

### Afhaalpunten
- **Standaard weergave**: *Kaart* of *Lijst*.
- **Gebruikers kunnen wisselen tussen lijst en kaart**: *Aanbevolen aan.*
- **Pakautomaten uitsluiten**: verberg onbemande automaten.
- **Gesloten dagen**: dagen waarop je niet verzendt.

## 9 · Settings · Vervoerders
Per vervoerder een eigen sub-tab. Welke verschijnen hangt af van wat je op je MyParcel-account hebt geactiveerd.

![Carrier-subtabs: CheapCargo, DPD, UPS, DHL Europlus, DHL Parcel Connect, PostNL (actief), GLS, DHL For You.](../../platforms/images/woocommerce/carrier-subtabs.svg)

::: tip Alle vervoerders gelijk opgebouwd
Hieronder loop ik **PostNL** als voorbeeld door: DHL For You, DHL Parcel Connect, DPD, UPS, GLS en Trunkrs werken identiek (met elk hun eigen specifieke opties).
:::

### Standaard export instellingen
- **Activeer leeftijdscontrole (18+)**: verplicht voor alcohol/tabak.
- **Activeer handtekening**: bezorger laat tekenen.
- **Activeer alleen ontvanger**: geen buren.
- **Activeer direct retour**: ongeleverd direct terug naar jou.
- **Activeer groter dan 100 × 70 × 58 cm**: grote pakketten (toeslag).
- **Activeer tracked** / **Activeer ontvangstcode**: extra trackingopties.

### Verzekering
- **Activeer verzekering**: master-toggle.
- **Verzekeren vanaf (€)**: drempelbedrag.
- **Verzekeren tot**: maximumdekking NL.
- **Verzekeren tot (EU)** / **(EU + Rest Wereld)**: maxima per regio.
- **Verzekeren voor percentage**: bv. 100% van orderwaarde.

::: note Verzekerde bedragen kunnen afwijken
De plugin ververst de vervoerdersgegevens periodiek, en bedragen die een vervoerder niet meer aanbiedt vallen uit de lijst. Wat jij ziet kan dus afwijken van de bedragen die in deze handleiding als voorbeeld staan.
:::

::: details Bezorgopties: alle velden
**Opties voor thuisbezorging**
- **Thuisbezorging inschakelen**: master-toggle.
- **Bezorgdagen venster**: 1 t/m 14 dagen vooruit.
- **Verwerkingstijd**: werkdagen tussen bestelling en aanleveren.
- **Sluitingstijd**: per dag instelbaar.
- **Verzendmogelijkheden**: per dag aanvinken of je verzendt.

**Bezorgmomenten**
- **Standaard bezorging** + Standaard bezorgprijs.
- **Ochtendbezorging** + Prijs ochtendbezorging.
- **Avondbezorging** + Prijs avondbezorging.
- **Maandagbezorging** + Prijs maandagbezorging.
- **Sameday-bezorging** + Prijs sameday-bezorging, voor vervoerders die dat aanbieden. Vanaf 6.9.0 verschijnen deze instellingen ook bij vervoerders die sameday als bezorgvorm aanbieden, zoals Trunkrs. Daarvoor kwam zo'n vervoerder helemaal niet in de subtabs voor.

**Verzendopties**
- **Alleen ontvanger** + toeslag.
- **Handtekening** + toeslag.
- **Prio (24 uur) toestaan** + toeslag: expresbezorging.

**Opties voor afhaallocaties**
- **Afhaallocaties inschakelen**.
- **Prijs afhalen**: positief = toeslag, negatief = korting.
:::

::: warning Vergeet niet op te slaan
Klik altijd op **Opslaan** onderaan elke vervoerder-tab vóór je naar een andere tab wisselt.
:::

## 10 · Productinstellingen
Op elk product staat een extra tabblad **MyParcel** onder *Productgegevens*. Hier overschrijf je de globale instellingen uit [Vervoerders](#9-settings-vervoerders) en [Douane](#7-settings-douane) per product. Elk veld heeft een 🔒 slot-icoon. Klik open om de globale waarde los te koppelen.

![Productgegevens → MyParcel-tab met pakkettype, In mailbox, bezorgopties, douane- en exportopties.](../../platforms/images/woocommerce/product-tab.svg)

### MyParcel opties
- **Pakkettype**: overschrijft het standaard pakkettype voor dit product.
- **In mailbox**: hoeveel van dit product samen in één brievenbuspakje passen. `-1` = niet-mailbox. Voorbeeld: stickers waarvan er 50 in een brievenbuspakje passen → zet `50`. Bestelt klant 51 stuks, dan gaat de order automatisch als Pakket.

### Product bezorgopties
- **Verzending vertragen**: extra werkdagen vóór dit product uit de deur kan. Voor made-to-order, externe magazijnen, etc.
- **Verzendopties uitschakelen**: verbergt de hele MyParcel-bezorgwidget bij het afrekenen als dit product in het mandje zit. Voor virtuele producten of cadeaubonnen.
- **Pakautomaten uitsluiten**: verbergt DHL/PostNL-pakautomaten als afhaalpunt voor dit product.

### Product douane opties
- **Land van herkomst**: specifieker dan de globale waarde. Bv. globaal *Nederland*, dropship-product *China*.
- **Douane code (HS-code)**: product-specifieke HS-code.

### Product export opties (allemaal met slot-override)
- **Activeer leeftijdscontrole (18+)**: bv. voor alcohol.
- **Activeer direct retour**: ongeleverd direct retour.
- **Activeer verzekering**: dit product altijd verzekeren.
- **Activeer groter dan 100 × 70 × 58 cm of zwaarder dan 23 kg**: voor oversized.
- **Activeer alleen ontvanger** / **Activeer handtekening** / **Activeer Prio (24 uur)**.
- **Activeer tracked** / **Activeer ontvangstcode**.
- **Vers bezorgen** / **Bevroren bezorgen**: voor food-shops.

::: tip Het slot-icoon 🔒
Slot dicht = product gebruikt globale instelling. Slot open = product-specifieke waarde actief.
:::

## 11 · De bestellingenlijst
Op **WooCommerce → Bestellingen** voegt de plugin een kolom *MyParcel* toe en bulk-acties. Per order zie je in één oogopslag of het al aangemaakt is en welke status het heeft.

![Orderlijst met extra MyParcel-kolom: barcode + Printen-knop bij geëxporteerde orders, Exporteren-knop bij nieuwe.](../../platforms/images/woocommerce/orderlist-column.svg)

### Bulkacties
Vink orders aan en kies in de *Bulkacties*-dropdown:

- **MyParcel: Exporteren**: maakt zendingen aan bij MyParcel (concept of direct).
- **MyParcel: Exporteren & Printen**: als hierboven, plus meteen een gecombineerd PDF.

::: tip 25 of meer labels printen
Bij 25 of meer zendingen maakt MyParcel de PDF op de achtergrond aan. Tot de PDF klaar is, zie je een melding met een laadindicator. Bij *Open in nieuw tabblad* verschijnt daarna een melding met een knop: klik erop om de labels te openen. Je browser opent na het wachten niet zelf een nieuw tabblad. Bij *Download label* downloadt de PDF vanzelf. Beschikbaar vanaf 6.11.0.
:::

::: tip Bulk-flow voor 50+ orders/dag
Verwerk al je dag-orders in één klik. Combineer met *Automatisch verwerken* op *In behandeling* en de plugin werkt vrijwel volledig zelfstandig.
:::

## 12 · De order-detailpagina
Op de detailpagina van een individuele order verschijnt een **MyParcel**-box waarin je álle verzendopties voor die order fijnregelt.

![MyParcel-box op order-detailpagina met radio-knoppen voor vervoerder, pakkettype, bezorgwijze, aantal labels, verzekering en vier actieknoppen.](../../platforms/images/woocommerce/order-metabox.svg)

### Wat staat er in de box?
- **Vervoerder**: radio met alle beschikbare vervoerders. MyParcel kiest automatisch de meest geschikte; je kunt per order overriden.
- **Pakkettype**: overschrijven voor deze order (bv. brievenbuspakje voor een kleine bestelling).
- **Bezorgwijze**: *Standaard bezorging* of *Afhalen* bij een afhaalpunt.
- **Aantal labels**: splits een grote bestelling over meerdere pakketten? Zet `2` of `3`.
- **Verzekering**: override de globale regels voor deze order.
- **Zaterdagbezorging** / **Handtekening vereist**: toggles met slot.

### De vier actieknoppen
- **Opslaan**: bewaart instellingen zonder de zending aan te melden.
- **Exporteren**: meldt de zending aan bij MyParcel. Genereert een barcode.
- **Printen**: print het label van een al geëxporteerde zending.
- **Exporteer en print**: alles in één klik.

### De Labels-tabel onderaan de box
Zodra een order is geëxporteerd verschijnt onder de knoppen een tabel met alle labels.

![Labels-tabel onder de MyParcel-box: Track & Trace, Status, Laatst bijgewerkt, Acties.](../../platforms/images/woocommerce/labels-table.svg)

::: tip Acties-dropdown per label
*Label herprinten* · *Retourlabel genereren* · *Zending annuleren* (alleen mogelijk zolang het pakket nog niet is gescand door de vervoerder).
:::

## 13 · De checkout-ervaring
Wat je klant ziet zodra het bezorgadres is ingevuld: verschijnt zodra ten minste één vervoerder is ingeschakeld én de WooCommerce-verzendmethode aan een MyParcel-pakkettype is gekoppeld ([§8](#8-settings-checkout)).

De klant kiest een vervoerder en bezorgmoment uit een **datum-carrousel**, een **tijdvak** en eventueel **extra opties** (handtekening, alleen ontvanger). Onder thuisbezorging staat een **Ophalen bij een afhaallocatie**-blok met interactieve kaart, openingstijden en lijst/kaart-toggle.

Zakelijke en particuliere klanten zien hier niet per se dezelfde bezorgmomenten. Vult de klant een bedrijfsnaam in, dan telt de order als zakelijk, zie [§8](#8-settings-checkout).

## 14 · Dagelijks gebruik

::: warning Gebruik je een sales channel?
Is er ook een [sales channel](#sales-channel-via-de-myparcel-backoffice) gekoppeld? Maak de zending dan aan en print het label vanuit de MyParcel-backoffice, niet vanaf hier: dat voorkomt dubbele orders in de MyParcel-backoffice. De rest van deze pagina werkt zoals beschreven.
:::

### Workflow 1: per order
1. Open *WooCommerce → Bestellingen* en klik een order.
2. Onderaan: **MyParcel**-box → kies vervoerder, pakkettype, etc.
3. Klik **Exporteer en print**.
4. PDF wordt geopend/gedownload. Plak het label op de doos.

### Workflow 2: bulk (10+ orders/dag)
1. Op de orderlijst, vink orders aan.
2. *Bulkacties* → **MyParcel: Exporteren & Printen**.
3. Klik *Toepassen*. Eén gecombineerd PDF met alle labels.

::: tip Belasting-moment
Je wordt pas belast wanneer een zending daadwerkelijk aan de vervoerder wordt overgedragen. Digitale postzegels zijn de uitzondering: die worden bij export direct afgerekend.
:::

### Retouren
Drie manieren, van meest naar minst geautomatiseerd:

1. **Retourlabel per e-mail**: zet *Bestellingen → Algemeen → Stuur retour e-mail* aan. Als je een retourlabel aanmaakt, stuurt MyParcel het per e-mail naar de klant.
2. **Handmatig retour-label**: in de MyParcel-box op de order, kies *Retour genereren*. Stuur het label zelf naar de klant.
3. **Retour-portaal**: zet in je MyParcel-backoffice aan. Klant gaat naar een URL, vult ordernummer in, krijgt meteen een label.

## 15 · Iets werkt niet: diagnose
Werkt iets niet zoals verwacht? Loop deze tabel van boven naar onder door: drie op de vier issues zijn binnen 5 minuten opgelost.

| Symptoom | Wat te checken |
| --- | --- |
| **Geen status-badge of *Niet gekoppeld*** | (1) Plugin geactiveerd? (2) Passen je PHP-, WordPress- en WooCommerce-versie bij de plugin? Zie [§2](#2-plugin-installeren) en *WooCommerce → Status*. (3) Server-, LiteSpeed/Redis- én browser-cache geleegd? |
| **WordPress installeert of activeert de plugin niet en meldt dat je PHP- of WordPress-versie te laag is** | Controleer je PHP- en WordPress-versie. Versie 7 heeft PHP 8.3 of hoger en WordPress 6.8 of hoger nodig, zie [§2](#2-plugin-installeren). |
| **Widget verschijnt niet op checkout** | (1) [§8](#8-settings-checkout): *Bezorgopties tonen* aan? (2) Elke verzendmethode gekoppeld aan een pakkettype? (3) Standaard shortcode-checkout (`[woocommerce_checkout]`)? (4) JS-error in browser-console (F12)? |
| **Labels worden niet aangemaakt** | (1) Status-badge nog groen? (2) Order heeft een verzend- + klantadres? (3) Verzendmethode aanwezig (lokaal afhalen telt niet)? (4) Product-gewicht ingevuld? (5) Foutmelding bij de zending in de MyParcel-backoffice? |
| **Track & trace niet in de e-mail** | (1) [§5](#5-settings-bestellingen): *Track & Trace in e-mail* aan? (2) Order al geëxporteerd? Zonder barcode geen link. (3) Mail verstuurd? (*WooCommerce → Status → Logs*) (4) Spam-folder van klant? |
| **Adres verkeerd op het label** | (1) Zet *Gebruik aparte adresvelden* aan ([§8](#8-settings-checkout)). (2) Gebruik de *MyParcel Adressenwidget* voor NL. (3) Het label toont het *Verzendadres*, niet het factuuradres. |
| **Alles wordt Pakket, nooit Brievenbus** | (1) [§8](#8-settings-checkout): brievenbus-methode mag niet óók onder *Pakket* staan. (2) Eén verzendmethode = één pakkettype. (3) Gebruik verzendklasses om producten aan pakkettypes te koppelen. |
| **Conflict met andere plugin** | Deactiveer andere shipping-/checkout-plugins één voor één om te isoleren. Postcode-checker plugins kunnen straat/huisnummer-velden splitsen die MyParcel verwacht. |

## 16 · FAQ

### Kost de plugin geld?
Nee. Je betaalt alleen voor de zendingen via MyParcel.

### Kan ik twee MyParcel-accounts aan één WooCommerce-shop koppelen?
Niet uit de doos: één API key per shop. Voor twee merken: draai twee aparte WooCommerce-shops.

### Hoe verander ik mijn afzenderadres op het label?
Dat staat in je MyParcel-backoffice (*Shopinstellingen → Algemeen → Adresgegevens*), niet in de plugin. Wijzigingen zijn direct actief.

### Welke statussen voor "Automatisch verwerken"?
Mollie/iDEAL? Orders gaan direct naar *In behandeling*. Overboeking en handmatige verwerking? *Afgerond*.

### Kan ik meer dan 4 labels per A4 printen?
Nee, A4 is altijd 4 per pagina. Overweeg een A6-labelprinter bij 20+ orders/dag.

### Werkt het met Afterpay/Klarna?
Ja, MyParcel staat los van je betaalprovider.

### Klant kiest een afhaalpunt: hoe zie ik dat op het label?
Het afhaalpunt wordt automatisch als ontvangstadres meegestuurd naar MyParcel.

### Avondbezorging is niet zichtbaar voor bepaalde adressen
Adres-afhankelijk, bepaald door de vervoerder, niet de plugin.

### Ik zie dubbele DPD-tabs
Geen bug: MyParcel onderscheidt twee DPD-contracten. Zet alleen je actieve contract aan.

### Kan ik pakketten laten ophalen door de vervoerder?
Ja, onder *Vervoerders → \[carrier\] → Activeer pakket laten ophalen door vervoerder*.

### Plugin-update gedaan en nu werkt iets niet meer
Rol terug via [WP Rollback](https://wordpress.org/plugins/wp-rollback/) of de GitHub-release. Meld de bug op [github.com/myparcelnl/woocommerce/issues](https://github.com/myparcelnl/woocommerce/issues).

## 17 · Voor developers: filters en actions
Met deze WordPress hooks pas je aan wat de plugin doet, vanuit je thema of vanuit een kleine eigen plugin. Je moet weten hoe je PHP-code toevoegt aan een WordPress-site met [`add_filter()`](https://developer.wordpress.org/reference/functions/add_filter/) en [`add_action()`](https://developer.wordpress.org/reference/functions/add_action/).

### Het adres aanpassen dat de plugin naar MyParcel stuurt
Sommige shops slaan het adres niet op in de standaard WooCommerce-velden. De shop zet bijvoorbeeld het huisnummer in *Apartment, suite, unit, etc.* (adresregel 2) of in een eigen checkout-veld. MyParcel krijgt dan een adres zonder huisnummer, en het label mislukt.

Met de filter `mpwc_checkout_wc_address_fields` corrigeer je het adres voordat de plugin het voor MyParcel klaarmaakt. Wat `$fields` bevat, hangt af van de checkout:

- **Adressenwidget:** voor een order die met de MyParcel Adressenwidget is geplaatst, `street`, `number` en `numberSuffix` uit de widget.
- **Aparte adresvelden:** voor een order die met de aparte adresvelden is geplaatst, bevat `address1` de straat, het huisnummer en de toevoeging, gescheiden door spaties.
- **Geen van beide:** `address1` en `address2` zoals de klant ze heeft ingevuld.

Een andere checkout plugin kan deze velden aanpassen voordat jouw filter draait. Test je filter met de checkout van je shop.

Dit voorbeeld zet adresregel 2 achter adresregel 1:

```php
add_filter('mpwc_checkout_wc_address_fields', function (array $fields, $object, string $addressType) {
    if (! empty($fields['address2'])) {
        $fields['address1'] = trim($fields['address1'] . ' ' . $fields['address2']);
        $fields['address2'] = null;
    }

    return $fields;
}, 10, 3);
```

De filter krijgt vier argumenten:

| Argument | Wat erin zit |
| --- | --- |
| `$fields` | Het adres als array, met de keys `email`, `phone`, `person`, `address1`, `address2`, `cc` (de landcode), `city`, `company`, `postalCode`, `region` en `state`. Bij een order die de klant plaatste met de MyParcel Adressenwidget zijn de keys `email`, `phone`, `person`, `street`, `number`, `numberSuffix`, `boxNumber`, `streetAdditionalInfo`, `cc`, `city`, `postalCode`, `region`, `state` en `isBusiness`. |
| `$object` | De `WC_Order` als de plugin een order leest, of de `WC_Customer` als de plugin de cart leest in de checkout. Lees je eigen velden uit dit object, bijvoorbeeld met `$object->get_meta()`. |
| `$addressType` | `shipping` of `billing`. De filter draait voor beide adressen. |
| `$source` | `order` als de plugin een order leest, of `customer` als de plugin de cart leest in de checkout. Gebruik dit argument in plaats van de class van `$object` om te zien waar het adres vandaan komt. Om het te krijgen, registreer je de filter met `4` toegestane argumenten: `add_filter('mpwc_checkout_wc_address_fields', $callback, 10, 4)`. |

Wat er gebeurt met het adres dat je teruggeeft:

- **`street` vervangt `address1`:** als het adres een `street` heeft, stuurt de plugin `street`, `number` en `numberSuffix` naar MyParcel en negeert ze `address1` en `address2`. Geef je beide sets terug, dan gebruikt de plugin dus `street`, `number` en `numberSuffix`.
- **Aparte adresvelden:** als de order waarden uit de aparte adresvelden heeft, voegt de plugin die na jouw filter toe als `street`, `number` en `numberSuffix`, tenzij je deze keys zelf teruggeeft. Omdat `street` `address1` vervangt, heeft een wijziging in alleen `address1` dan geen effect. Geef zelf `street`, `number` en `numberSuffix` terug.
- **Nederland en België:** als de plugin een order zonder straat, huisnummer of toevoeging leest, splitst ze `address1` na jouw filter in straat, huisnummer en toevoeging.
- **Jouw waarden gaan voor:** een waarde die je teruggeeft vervangt de waarde uit de aparte adresvelden en uit de EORI- en BTW-nummervelden.
- **Zakelijk of particulier:** de plugin gebruikt `company` om te bepalen of de order zakelijk is. Geef een bedrijfsnaam terug om de order zakelijk te maken. Een `isBusiness`-waarde heeft geen effect.
- **Geen array teruggegeven:** als je filter geen array teruggeeft, gebruikt de plugin het adres zonder jouw wijzigingen en schrijft ze een waarschuwing in de log.
- **Meer dan één call:** de filter kan in één request vaker draaien voor dezelfde order. Geef bij dezelfde invoer hetzelfde resultaat terug, en sla geen data op en stuur geen requests vanuit de filter.

Deze filter is beschikbaar in plugin-versies die na 6.10.3 zijn uitgebracht.

### De delivery options aanpassen als een order wordt geplaatst
Met de filter `mpwc_checkout_place_order_delivery_options` pas je de delivery options van een nieuwe order aan, voordat de plugin ze bij de order opslaat. De filter draait als de klant de order plaatst, in de klassieke checkout en in het Checkout-blok van WooCommerce. Als een betaling mislukt en de klant de order opnieuw plaatst, draait de filter opnieuw voor dezelfde order. Geef bij dezelfde invoer hetzelfde resultaat terug, en sla geen data op en stuur geen requests vanuit de filter.

Een pakkettype dat je op de order-detailpagina wijzigt, blijft staan. Er is één uitzondering: als een callback van `mpwc_checkout_order_delivery_options` `packageType` zet, vervangt die waarde het opgeslagen pakkettype elke keer dat de plugin de order leest.

Dit voorbeeld geeft elke order met de verzendmethode `flat_rate` het pakkettype `mailbox`, behalve als de klant een afhaalpunt koos:

```php
add_filter('mpwc_checkout_place_order_delivery_options', function (array $deliveryOptions, WC_Order $order) {
    if ('pickup' === ($deliveryOptions['deliveryType'] ?? null)) {
        return $deliveryOptions;
    }

    foreach ($order->get_shipping_methods() as $shippingLine) {
        if ('flat_rate' === $shippingLine->get_method_id()) {
            $deliveryOptions['packageType'] = 'mailbox';
        }
    }

    return $deliveryOptions;
}, 10, 2);
```

De filter krijgt deze argumenten. Registreer de filter met `2` toegestane argumenten, anders krijgt je callback `$order` niet:

| Argument | Wat erin zit |
| --- | --- |
| `$deliveryOptions` | De delivery options die de checkout meestuurde, als array. Erin zit wat de delivery options widget teruggeeft in de `event.detail` van `myparcel_updated_delivery_options`, zie [Delivery Options](../../platforms/delivery-options.md). De array is leeg als de checkout geen delivery options meestuurde, bijvoorbeeld omdat de checkout ze niet toont. |
| `$order` | De `WC_Order` die de klant plaatst. |

Geef de array met je wijzigingen terug. Enkele keys van de array:

| Key | Wat erin zit |
| --- | --- |
| `packageType` | Het pakkettype van de order. Zet het op een van deze namen: `package`, `mailbox`, `letter`, `digital_stamp`, `package_small`, `pallet` of `envelope`. De lijst komt uit [`ApiMapperService` in de PHP SDK v11 ↗](https://github.com/myparcelnl/sdk/blob/main/src/Services/Mapping/ApiMapperService.php). De namen zijn hoofdlettergevoelig: de plugin kent `MAILBOX` niet. Als de plugin de naam niet kent, krijgt de order het pakkettype `package`. |
| `deliveryType` | `pickup` als de klant een afhaalpunt koos. Niet elk pakkettype kan naar een afhaalpunt. Controleer deze key voordat je `packageType` wijzigt, zoals het voorbeeld doet. |
| `carrier` | Een naam in kleine letters, zoals `postnl`. |

Wat de plugin doet met de delivery options die je teruggeeft:

- **Lege array:** als je een lege array teruggeeft, slaat de plugin de delivery options uit de checkout niet op bij de order. De order heeft dan de standaard delivery options, zoals het pakkettype `package`.
- **Geen array teruggegeven:** als je filter geen array teruggeeft, slaat de plugin de delivery options zonder jouw wijzigingen op en schrijft ze een waarschuwing in de log.
- **Export:** niet elke vervoerder kan elk pakkettype versturen. Als je de order exporteert, controleert de plugin het pakkettype tegen de vervoerder, de bestemming en het gewicht. Als het pakkettype niet past, gebruikt de plugin een ander pakkettype van de vervoerder dat wel past, of `package` als geen pakkettype past. De plugin toont daarbij geen melding.
- **Checkout:** de filter verandert niet wat de checkout toont. Gebruik `mpwc_checkout_show_delivery_options` om de delivery options te verbergen.
- **Ordertotaal:** de filter verandert het ordertotaal niet. De prijs van de delivery options in het ordertotaal blijft zoals de checkout die berekende.

Deze filter is beschikbaar in plugin-versies die na 6.14.2 zijn uitgebracht.

### Alle filters

| Filter | Wat hij aanpast | Standaardwaarde | Extra argumenten |
| --- | --- | --- | --- |
| `mpwc_checkout_wc_address_fields` | Het adres dat de plugin naar MyParcel stuurt. Zie [Het adres aanpassen dat de plugin naar MyParcel stuurt](#het-adres-aanpassen-dat-de-plugin-naar-myparcel-stuurt). | Het adres uit de order of de cart | `$object`, `$addressType`, `$source` |
| `mpwc_checkout_show_delivery_options` | Of de checkout de delivery options toont. De filter draait alleen als *Bezorgopties tonen* aan staat. | `true` als de cart een product heeft dat niet virtueel is en niet op backorder staat. Met *Bezorgopties tonen voor backorders* aan telt een product op backorder ook mee. | geen |
| `mpwc_checkout_delivery_options_position` | De WooCommerce hook waarbij de klassieke checkout de delivery options toont. | De instelling *Positie in checkout* | geen |
| `mpwc_checkout_order_delivery_options` | De delivery options van een order, als de plugin de order leest. | De opgeslagen delivery options van de order | `$order` (`WC_Order`) |
| `mpwc_checkout_place_order_delivery_options` | De delivery options van een nieuwe order, voordat de plugin ze opslaat. Zie [De delivery options aanpassen als een order wordt geplaatst](#de-delivery-options-aanpassen-als-een-order-wordt-geplaatst). | De delivery options die de checkout meestuurde | `$order` (`WC_Order`) |
| `mpwc_checkout_separate_address_fields_priority` | De priority waarmee de plugin de velden voor straat, huisnummer en toevoeging toevoegt aan de klassieke checkout. | `10` | geen |
| `mpwc_checkout_tax_fields_priority` | De priority waarmee de plugin de EORI- en BTW-nummervelden toevoegt aan de klassieke checkout. | `10` | geen |
| `mpwc_checkout_field_street_class` | De CSS-classes van het straatveld. | `['form-row-third', 'first']` | geen |
| `mpwc_checkout_field_number_class` | De CSS-classes van het huisnummerveld. | `['form-row-third']` | geen |
| `mpwc_checkout_field_number_suffix_class` | De CSS-classes van het toevoegingsveld. | `['form-row-third', 'last']` | geen |
| `mpwc_checkout_field_eori_number_class` | De CSS-classes van het EORI-nummerveld. | `['form-row']` | geen |
| `mpwc_checkout_field_vat_number_class` | De CSS-classes van het BTW-nummerveld. | `['form-row']` | geen |
| `mpwc_checkout_field_street_priority` | De positie van het straatveld in het formulier. | `60` | geen |
| `mpwc_checkout_field_number_priority` | De positie van het huisnummerveld in het formulier. | `61` | geen |
| `mpwc_checkout_field_number_suffix_priority` | De positie van het toevoegingsveld in het formulier. | `62` | geen |
| `mpwc_checkout_field_eori_number_priority` | De positie van het EORI-nummerveld in het formulier. | `900` | geen |
| `mpwc_checkout_field_vat_number_priority` | De positie van het BTW-nummerveld in het formulier. | `901` | geen |
| `mpwc_track_trace_in_email_priority` | De priority waarmee de plugin de Track & Trace-link toevoegt aan de order-e-mail. | `10` | geen |
| `mpwc_track_trace_in_order_details_priority` | De priority waarmee de plugin de Track & Trace-link toevoegt aan de orderdetails in *Mijn account*. | `10` | geen |
| `mpwc_track_trace_in_my_account_priority` | De priority waarmee de plugin de Track & Trace-knop toevoegt aan de orderlijst in *Mijn account*. | `10` | geen |
| `mpwc_track_trace_in_email_text` | De tekst vóór de Track & Trace-link in de order-e-mail. | De vertaalde Track & Trace-tekst | `$shipment` (de laatste zending met een Track & Trace-link) |
| `mpwc_track_trace_in_order_details_text` | De tekst vóór de Track & Trace-link in de orderdetails. | De vertaalde Track & Trace-tekst | `$shipment` (de laatste zending met een Track & Trace-link) |
| `mpwc_track_trace_label` | Het label van de Track & Trace-knop in de orderlijst in *Mijn account*. | De vertaalde Track & Trace-tekst | `$shipment` (de laatste zending met een Track & Trace-link) |

### Actions

| Action | Wanneer hij draait |
| --- | --- |
| `woocommerce_myparcel_before_delivery_options` | Vlak voordat de plugin de delivery options toont in de checkout. |
| `woocommerce_myparcel_after_delivery_options` | Vlak nadat de plugin de delivery options toont in de checkout. |

Gebruik deze actions om je eigen HTML rond de delivery options te zetten.

## Bronnen & support
- [github.com/myparcelnl/woocommerce ↗](https://github.com/myparcelnl/woocommerce): broncode, releases, issues.
- [wordpress.org/plugins/woocommerce-myparcel ↗](https://wordpress.org/plugins/woocommerce-myparcel/): plugin-listing.
- [backoffice.myparcel.nl ↗](https://backoffice.myparcel.nl): account, API key, facturatie.
- [Contact MyParcel-support](../../contact.md): **023 - 30 30 315** · [info@myparcel.nl](mailto:info@myparcel.nl).

Deze handleiding beschrijft de [laatste release](https://github.com/myparcelnl/woocommerce/releases/latest) van de plugin. Veldnamen of hun volgorde kunnen per versie licht afwijken; de hoofdindeling van de plugin blijft hetzelfde.
