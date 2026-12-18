---
title: Shopware 6.7
description: "De zéro à un colis expédié sur Shopware 6.7 : installez le plugin, connectez votre compte MyParcel, liez vos modes de livraison et envoyez votre premier label. Avec démarrage rapide, référence des réglages, réglages produit et commande, le checkout et un tableau de diagnostic."
---

::: tip En bref
Le plugin MyParcel connecte votre boutique Shopware 6.7 à MyParcel. Les clients choisissent un moment de livraison ou un point relais dans le checkout, vous créez et imprimez les labels depuis l'admin Shopware, et le plugin peut ajouter le code-barres à la commande comme code de suivi. Aucun code nécessaire, tout se fait depuis l'admin.
:::

::: warning Shopware 6.5 ou 6.6 ?
Ce manuel concerne le plugin pour **Shopware 6.7**, [myparcelnl/shopware](https://github.com/myparcelnl/shopware). Pour Shopware 6.5 et 6.6, utilisez l'ancien plugin, [myparcelnl/shopware6](https://github.com/myparcelnl/shopware6), et son [manuel](https://developer.myparcel.nl/nl/documentatie/15.shopware.html). Vous passez de l'ancien plugin à celui-ci ? Lisez d'abord [Passer de l'ancien plugin](#2-passer-de-lancien-plugin).
:::

Dans ce manuel, les libellés de Shopware et du plugin sont en anglais, comme sur les captures d'écran.

## Démarrage rapide, votre premier colis en 15 minutes
De quoi expédier votre première vraie commande dès aujourd'hui. Pour une configuration plus poussée, voir [Que cherchez-vous ?](#que-cherchez-vous) ci-dessous.

1. **Compte.** Vous n'avez pas encore de compte MyParcel ? Créez-en un sur [myparcel.nl/register](https://www.myparcel.nl/register).
2. **Copier la clé API.** Connectez-vous à [backoffice.myparcel.nl](https://backoffice.myparcel.nl) → *Paramètres de la boutique → Intégration* → copiez la clé API.
3. **Installer le plugin.** Téléchargez `MyParcelShopware-<version>.zip` depuis la [dernière release](https://github.com/myparcelnl/shopware/releases/latest). Dans Shopware : **Extensions → My extensions → Upload extension** → choisissez le ZIP. Cliquez sur **Install** et activez le plugin.
4. **Connecter le plugin.** Allez dans **Settings → Extensions → MyParcel**, cliquez sur **Edit API key**, collez votre clé et enregistrez. En haut s'affiche alors *Connected to MyParcel*.
5. **Lier un mode de livraison.** Dans l'onglet **Checkout**, sous *Allowed shipping methods*, liez votre mode de livraison à un type de colis, par exemple *Standard* à *Package*. Cliquez sur **Save**.
6. **Premier label.** Ouvrez une commande payée, allez dans l'onglet **MyParcel** et cliquez sur **Export & print**. Votre PDF s'ouvre.

::: tip C'est terminé lorsque vous voyez ceci
- En haut des réglages du plugin : *Connected to MyParcel*
- Dans le checkout : les options de livraison MyParcel sous les modes de livraison
- Dans la liste des commandes : le code-barres de votre envoi de test dans la colonne *MyParcel*
:::

## Que cherchez-vous ?
| Que voulez-vous faire ? | Aller à |
| --- | --- |
| Première configuration | [Démarrage rapide](#dmarrage-rapide-votre-premier-colis-en-15-minutes) |
| Passer de l'ancien plugin pour Shopware 6.5 ou 6.6 | [2 · Passer de l'ancien plugin](#2-passer-de-lancien-plugin) |
| Afficher les options de livraison dans le checkout | [7 · Réglages · Checkout](#7-rglages-checkout) |
| Rechercher un réglage précis | [4 · Réglages · Orders](#4-rglages-orders) à [8 · Réglages · Carriers](#8-rglages-carriers) |
| Un réglage différent par produit | [9 · Réglages produit](#9-rglages-produit) |
| Créer et imprimer des labels | [10 · Commandes et labels](#10-commandes-et-labels) |
| Ce que le client voit dans le checkout | [11 · L'expérience du checkout](#11-lexprience-du-checkout) |
| Quelque chose ne fonctionne pas | [12 · Quelque chose ne fonctionne pas, diagnostic](#12-quelque-chose-ne-fonctionne-pas-diagnostic) |
| Réponse à une question fréquente | [13 · FAQ](#13-faq) |

## 1 · Installer le plugin
::: warning Versions requises
Le plugin fonctionne sur **Shopware 6.7.12** et les versions 6.7 plus récentes. À partir de la version 1.1, il nécessite **PHP 8.3 à 8.5** ; la version 1.0 fonctionne aussi avec PHP 8.2. Voir les [requirements dans le README](https://github.com/myparcelnl/shopware#requirements).
:::

Avant de commencer dans Shopware, réglez ceci dans votre back-office MyParcel :

1. **Adresse de facturation et de retour**, *Paramètres de la boutique → Général*. Elle apparaît sur chaque label.
2. **Activer les transporteurs**, *Paramètres de la boutique → Transporteurs*. Seuls les transporteurs activés apparaîtront ensuite dans le plugin.
3. **Générer une clé API**, *Paramètres de la boutique → Intégration*.

Installez ensuite le plugin :

1. Téléchargez `MyParcelShopware-<version>.zip` depuis la [dernière release](https://github.com/myparcelnl/shopware/releases/latest). N'utilisez pas le ZIP *Source code* : il ne contient ni fichiers compilés ni dépendances.
2. Dans l'admin Shopware, allez dans **Extensions → My extensions** et cliquez sur **Upload extension**. Choisissez le ZIP.
3. Cliquez sur **Install** à côté de MyParcel, puis activez le plugin.

Pour mettre à jour, chargez de la même façon le ZIP de la nouvelle release et cliquez sur **Update**.

::: details Installer depuis la console
Décompressez le ZIP dans `custom/plugins`, pour obtenir `custom/plugins/MyParcelShopware`. Lancez ensuite, à la racine de votre boutique, les commandes de la [section d'installation du README](https://github.com/myparcelnl/shopware#installation).
:::

## 2 · Passer de l'ancien plugin
L'ancien plugin, [myparcelnl/shopware6](https://github.com/myparcelnl/shopware6), ne fonctionne pas sur Shopware 6.7. Ce plugin est un nouveau plugin, pas une mise à jour de l'ancien. Vous remplacez l'ancien plugin et vous configurez celui-ci à nouveau.

::: warning Ce qui n'est pas repris
Ce plugin ne lit pas les données de l'ancien plugin. Vous saisissez à nouveau la clé API, les réglages et les réglages MyParcel de vos produits. Les envois créés avec l'ancien plugin restent dans votre compte MyParcel, mais ce plugin ne les affiche pas sur les commandes.
:::

1. **Avant de mettre à jour Shopware**, notez les réglages de l'ancien plugin. Créez les envois des commandes en cours avec l'ancien plugin.
2. Désactivez et désinstallez l'ancien plugin (*MyParcel*, nom technique `MyPaShopware`).
3. Mettez à jour Shopware vers la 6.7.12 ou une version 6.7 plus récente.
4. [Installez ce plugin](#1-installer-le-plugin) et [connectez votre compte](#3-connecter-le-plugin-cl-api).
5. Saisissez à nouveau vos réglages dans **Settings → Extensions → MyParcel**.
6. Liez vos modes de livraison à un type de colis, voir [Allowed shipping methods](#allowed-shipping-methods). L'ancien plugin a créé un mode de livraison *MyParcel* (ou *SendMyParcel*). La désinstallation ne le supprime pas : vous pouvez le lier ou utiliser le vôtre.
7. Saisissez à nouveau les réglages MyParcel de vos produits, dans l'onglet **MyParcel** de la page produit.
8. Votre thème ou un modèle d'e-mail utilise des templates ou des données de l'ancien plugin ? Supprimez ces parties.
9. Passez une commande de test et créez un envoi pour celle-ci.

Toutes les étapes se trouvent dans [UPGRADE.md](https://github.com/myparcelnl/shopware/blob/main/UPGRADE.md).

## 3 · Connecter le plugin (clé API)
Ouvrez **Settings → Extensions → MyParcel**. Vous pouvez aussi cliquer sur **Open extension** dans le menu contextuel du plugin, dans **Extensions → My extensions**.

![La barre de connexion du plugin : le statut Connected to MyParcel et les boutons Edit API key, Edit webhooks et Debugging.](../../platforms/images/shopware/01-connection-bar.png)

1. Cliquez sur **Edit API key**.
2. Collez la clé de votre back-office MyParcel.
3. Enregistrez. Le statut passe à *Connected to MyParcel*.

La clé API et tous les réglages s'appliquent à toute l'installation Shopware, pour tous les canaux de vente. Un compte belge utilise automatiquement SendMyParcel.

::: tip Qui peut ouvrir le plugin ?
Un utilisateur a besoin du droit **Use MyParcel**. Réglez-le dans **Settings → Users & permissions → Roles → Detailed privileges**. Un utilisateur admin l'a déjà.
:::

::: warning Ça ne fonctionne pas ?
Causes les plus fréquentes : un espace copié avant ou après la clé · une clé d'un autre compte MyParcel · l'utilisateur n'a pas le droit *Use MyParcel*.
:::

## 4 · Réglages · Orders
Le premier onglet règle le passage des commandes de Shopware vers MyParcel.

![L'onglet Orders : General, Order status automation, Track & Trace, Default weights et Order notes.](../../platforms/images/shopware/02-orders-tab.png)

### General
- **Concept shipments**. Activé : l'envoi reste un brouillon dans MyParcel, et vous pouvez encore le modifier. Désactivé : l'envoi est enregistré tout de suite auprès du transporteur. *Activé pendant la configuration, désactivé une fois que tout tourne bien.*
- **Automated processing** : le statut de commande auquel le plugin exporte une commande vers MyParcel : *None*, *Open*, *In Progress*, *Done* ou *Cancelled*. Le plugin ne vérifie pas si la commande est payée. Commencez par *None*.
- **Send return email** : quand vous créez un label de retour, MyParcel l'envoie au client par e-mail.
- **Save customer address to address book** : les adresses des commandes vont dans votre carnet d'adresses MyParcel.
- **Share customer information** : envoie l'adresse e-mail et le numéro de téléphone du client à MyParcel. MyParcel utilise l'adresse e-mail pour son e-mail Track & Trace. *Recommandé activé.*

### Order status automation
Liez les événements MyParcel aux statuts de commande Shopware, pour que le statut suive le colis sans travail manuel.

- **Order status on label create** : le statut de commande quand un label est créé, par exemple *In Progress*.
- **Order status when label scanned** : le statut de commande quand le transporteur scanne le label.
- **Order status when delivered** : le statut de commande quand le colis est livré, par exemple *Done*.
- **Send notification after** : quand l'e-mail Track & Trace est envoyé.

::: warning Shopware n'accepte que les transitions directes
Shopware change le statut de commande seulement s'il existe une transition directe du statut actuel vers le nouveau. Sinon, la commande garde son statut. Vérifiez les transitions dans **Settings → Status management**.
:::

### Track & Trace
- **Track & Trace in email** : le Track & Trace dans les e-mails de votre boutique.
- **Track & Trace in account** : le Track & Trace dans le compte client.

Les deux réglages sont désactivés par défaut. Quand l'un d'eux est activé et qu'un envoi reçoit un code-barres, le plugin ajoute le code-barres aux codes de suivi de la livraison de la commande. Shopware utilise un seul champ pour les e-mails et le compte client, donc les deux réglages ont le même effet. Shopware affiche ces codes dans l'admin et dans le compte client, avec l'URL de suivi du mode de livraison. Les modèles d'e-mail par défaut de Shopware n'affichent pas les codes de suivi. Pour les ajouter à un modèle, voir [Tracking codes dans le README](https://github.com/myparcelnl/shopware#tracking-codes).

### Default weights
Le poids à vide de l'emballage. Le plugin l'ajoute au poids des produits de chaque envoi de ce type de colis.

| Réglage | Poids à vide typique |
| --- | --- |
| Base weight of a parcel (g) | 200 – 400 g |
| Base weight of a small package (g) | 100 – 200 g |
| Base weight of a mailbox package (g) | 50 – 100 g |
| Base weight of a digital stamp (g) | 10 – 30 g |

### Order notes
- **Barcode in note** : ajoute le code-barres Track & Trace à la note de commande. Pratique pour les préparateurs de commandes.

## 5 · Réglages · Labels
L'apparence des labels et leur impression.

![L'onglet Labels : Description, Direct Print, Prompt for label position et les valeurs par défaut pour la sortie, le format et la position du label.](../../platforms/images/shopware/03-labels-tab.png)

- **Description** : texte libre sur le label, par exemple une référence interne.
- **Direct Print** : crée le label et l'imprime sur votre groupe d'imprimantes dès que vous exportez un envoi. *Recommandé activé* avec une imprimante d'étiquettes.
- **Prompt for label position** : demande le format, la sortie et la position avant chaque impression. Activé pour la flexibilité, désactivé pour la rapidité.
- **Label output** : *Open label in new tab* ou *Download label*.
- **Label format** : *A4 (4 per page)* ou *A6 (label printer)*.
- **Label position(s) on A4** : *Top left*, *Top right*, *Bottom left*, *Bottom right*. Sélectionnez-en plusieurs pour utiliser toute la feuille.

## 6 · Réglages · Customs
Obligatoire pour les envois hors de l'UE. Vous pouvez modifier ces valeurs par produit, voir [9 · Réglages produit](#9-rglages-produit).

![L'onglet Customs : Package contents, Customs code et Country of origin.](../../platforms/images/shopware/04-customs-tab.png)

- **Package contents** : *Goods*, *Samples*, *Documents*, *Gifts* ou *Return shipment*. La plupart des boutiques utilisent *Goods*.
- **Customs code** : le code SH qui s'applique à la plupart de vos produits. Recherchez-le sur [tarief.douane.nl](https://tarief.douane.nl).
- **Country of origin** : le pays où vos produits sont fabriqués, pas celui où vous les stockez. Vérifiez ce champ : choisissez vous-même le pays.

## 7 · Réglages · Checkout
Ce que votre client voit dans le checkout.

![L'onglet Checkout : Enable delivery options, Allowed shipping methods, Price type, Delivery options title, Custom CSS, l'affichage des points relais, les champs de TVA, Closed days et Exclude parcel lockers.](../../platforms/images/shopware/05-checkout-tab.png)

### Delivery options
- **Enable delivery options** : l'interrupteur principal des options de livraison MyParcel dans le checkout. Il reste activé jusqu'à ce que vous le désactiviez.
- **Price type** : *Included* ou *Excluded*. Indique si le prix de livraison est inclus dans le prix total.
- **Delivery options title** : le titre au-dessus des options de livraison.
- **Custom CSS** : votre propre CSS pour les options de livraison, pour les adapter à votre thème.
- **Show tax fields at checkout** : les champs de TVA pour les clients professionnels.
- **Closed days** : les jours où vous n'expédiez pas, comme les jours fériés.
- **Exclude parcel lockers** : masque les consignes à colis comme point relais.

### Allowed shipping methods
Le plugin ne crée pas de modes de livraison. Vous utilisez vos propres modes de livraison Shopware et vous liez chacun à un type de colis MyParcel. **Les options de livraison n'apparaissent que pour un mode de livraison lié.**

![Allowed shipping methods : le mode de livraison Standard est lié au type de colis Package.](../../platforms/images/shopware/06-allowed-shipping-methods.png)

1. Cliquez à gauche sur un type de colis, par exemple **Package**.
2. Activez les modes de livraison qui expédient avec ce type de colis.
3. Cliquez sur **Save** en bas de l'onglet.

Un mode de livraison peut être lié à un seul type de colis. La liste affiche *Already selected under: …* pour un mode de livraison déjà lié à un autre type de colis. Désactivez **Show assigned** pour masquer les modes de livraison liés à un autre type de colis.

La liste de gauche contient aussi **Default** et **None**. *Default* utilise tous les types de colis de vos transporteurs. *None* désactive les options de livraison pour le mode de livraison.

### Points relais
- **Default view** : *List* ou *Map*.
- **Allow users to switch between list and map** : *Recommandé activé.*

## 8 · Réglages · Carriers
Un sous-onglet par transporteur que votre contrat MyParcel prend en charge, par exemple PostNL, DPD, DHL For You, DHL Parcel Connect, DHL Europlus, DHL Freight, UPS Standard et UPS Express Saver. Chaque transporteur a la même structure. Ce manuel prend **PostNL** comme exemple.

![L'onglet Carriers avec un sous-onglet par transporteur, les réglages d'export par défaut et les réglages d'export par défaut pour les retours.](../../platforms/images/shopware/07-carriers-tab.png)

### Default export settings
Les options que le plugin applique à chaque nouvel envoi de ce transporteur.

- **Activate age check (18+)** : pour l'alcool, le tabac et les produits similaires.
- **Enable signature** : le destinataire signe pour le colis.
- **Enable only recipient** : pas de livraison chez les voisins.
- **Enable direct return** : le colis revient tout de suite si la livraison échoue.
- **Enable larger than 100 x 70 x 58 cm** : pour les grands colis. Le transporteur peut facturer un supplément.
- **Priority delivery**, **Disable track & trace**, **Activate receiving code**, **Enable insurance** : activez-les si votre contrat les inclut et si vous en avez besoin pour la plupart des envois.

### Default export settings for returns
- **Default package type** : le type de colis des envois de retour.
- **Enable larger than 100 x 70 x 58 cm** : pour les grands retours.

### Options de livraison et livraison à domicile
![Les options de livraison d'un transporteur : Enable delivery options, les prix de la livraison à domicile, Delivery days window, Drop-off delay et Drop-off possibilities.](../../platforms/images/shopware/08-carrier-home-delivery.png)

- **Enable delivery options** : sans cet interrupteur, le transporteur n'apparaît pas dans le checkout.
- **Enable home delivery** : propose la livraison à domicile ou au travail.
- **Default package type** : en général *Default* ou *Package*.
- **Digital stamp price**, **Mailbox package price**, **Small package price** : le prix par type de colis.
- **Activate international mailbox package** et **Unfranked price** : pour les colis boîte aux lettres hors des Pays-Bas.
- **Delivery days window** : combien de jours à l'avance le client peut choisir.
- **Drop-off delay** : le nombre de jours dont vous avez besoin pour traiter une commande.
- **Drop-off possibilities** : les jours où vous déposez les colis, avec l'heure limite de commande par jour.

### Moments de livraison, options d'envoi et points relais
![Les moments de livraison, les options d'envoi et les points relais d'un transporteur, chacun avec un champ de prix.](../../platforms/images/shopware/09-carrier-delivery-moments.png)

- **Monday delivery**, **Standard delivery**, **Morning delivery**, **Evening delivery** : les moments de livraison que le client peut choisir, chacun avec son propre prix.
- **Only recipient**, **Allow priority delivery (24 hours)**, **Signature** : les options que le client peut ajouter, chacune avec son propre prix.
- **Enable pickup locations** et **Pickup price** : le client peut choisir un point relais.

::: tip Les prix dans le panier
Chaque supplément des options de livraison choisies est une ligne séparée dans le panier, avec les règles de TVA des frais de livraison. Une remise pour le retrait en point relais ne rend jamais les frais de livraison négatifs, même après une promotion de livraison gratuite.
:::

::: warning N'oubliez pas d'enregistrer
Cliquez sur **Save** en bas de l'onglet du transporteur avant d'aller vers un autre onglet.
:::

## 9 · Réglages produit
Ouvrez un produit et allez dans l'onglet **MyParcel**. Ici, vous modifiez les réglages généraux pour ce produit. Chaque variante a ses propres réglages. Enregistrez avec le bouton **Save** du produit.

![L'onglet MyParcel d'un produit : MyParcel options, Product delivery options, Product customs options et Product export options.](../../platforms/images/shopware/10-product-myparcel.png)

### MyParcel options
- **Package type** : *Default* ou un type de colis fixe pour ce produit.
- **Fits** : combien de ce produit tiennent dans un colis boîte aux lettres. `-1` utilise la valeur par défaut.

### Product delivery options
- **Drop off delay** : des jours en plus pour traiter ce produit, par exemple pour les produits faits sur commande. `-1` utilise la valeur par défaut.
- **Disable delivery options** : masque les options de livraison quand ce produit est dans le panier. Les options de livraison sont alors désactivées pour toute la commande.
- **Exclude parcel lockers** : pas de consignes à colis pour ce produit.

### Product customs options
- **Country of origin** : remplace la valeur de l'onglet [Customs](#6-rglages-customs).
- **Customs code** : le code SH de ce produit.
- **External product reference** : une référence dans un système externe, par exemple le Zonos Catalog Item ID.

### Product export options
Imposez une option d'envoi pour ce produit, comme **Activate age check (18+)**, **Activate signature** ou **Activate insurance**. Laissez **Inherit from default** activé pour utiliser le réglage du transporteur.

## 10 · Commandes et labels
### La liste des commandes
**Orders → Overview** a une colonne **MyParcel**. Elle affiche pour chaque envoi le transporteur, le code-barres, le type de colis et le statut. Avec les boutons de la colonne, vous modifiez ou exportez l'envoi d'une commande.

![La liste des commandes avec la colonne MyParcel : transporteur, code-barres, type de colis et statut, plus les boutons pour modifier et exporter.](../../platforms/images/shopware/11-order-list.png)

Sélectionnez plusieurs commandes pour les traiter en une fois. La barre au-dessus de la liste affiche **Print**, **Export & print**, **Export** et **Edit**.

![Deux commandes sélectionnées avec les actions groupées Print, Export & print, Export et Edit.](../../platforms/images/shopware/12-bulk-actions.png)

### L'onglet MyParcel d'une commande
Ouvrez une commande et allez dans l'onglet **MyParcel**.

![L'onglet MyParcel d'une commande : les options d'envoi, les boutons Save, Export, Print et Export & print, et le tableau Labels.](../../platforms/images/shopware/13-order-myparcel-tab.png)

- **Carrier**, **Package type** et **Delivery type** de cet envoi.
- **Label amount** : le nombre de labels à imprimer.
- **Length**, **Width**, **Height** (en cm).
- Les options d'envoi comme **Only recipient**, **18+ check**, **Receiving code**, **Signature** et **Return**. **Inherit from default** utilise le réglage du transporteur.
- **Insurance** : le montant assuré.
- Les boutons **Save**, **Export**, **Print** et **Export & print**.
- Le tableau **Labels** avec, pour chaque label, le code Track & Trace, le statut et la dernière mise à jour.

::: warning Enregistrez avant d'imprimer
Vous avez modifié un champ ? Cliquez sur **Save** avant d'imprimer, sinon MyParcel utilise les anciennes valeurs.
:::

### Workflow, par commande
1. Ouvrez la commande et allez dans l'onglet **MyParcel**.
2. Vérifiez le transporteur, le type de colis et les options.
3. Cliquez sur **Export & print**.

### Workflow, en masse
1. Sélectionnez les commandes dans **Orders → Overview**.
2. Cliquez sur **Export & print**.

::: tip Entièrement automatique
Réglez *Automated processing* de l'onglet [Orders](#4-rglages-orders) sur un statut et désactivez *Concept shipments*. Chaque commande avec ce statut devient alors un envoi sans étape en plus. Le plugin ne vérifie pas si la commande est payée.
:::

## 11 · L'expérience du checkout
Les options de livraison apparaissent sur la page de confirmation du checkout, sous les modes de livraison. Le client les voit quand :

- *Enable delivery options* est activé dans l'onglet [Checkout](#7-rglages-checkout) ;
- le panier contient des produits à livrer, et aucun produit n'a *Disable delivery options* activé ;
- le mode de livraison choisi est lié à un type de colis dans [Allowed shipping methods](#allowed-shipping-methods).

![Le checkout de la Storefront Shopware : le mode de livraison Standard avec en dessous les options de livraison MyParcel : un choix de jours de livraison, les créneaux horaires de PostNL, DPD et DHL For You, Signature, Only recipient et l'option de retrait.](../../platforms/images/shopware/14-checkout-delivery-options.png)

Le client choisit entre :

- **Delivery at home or at work** : le jour de livraison, puis le transporteur et le créneau horaire de la livraison. Chaque transporteur avec les options de livraison activées affiche ses propres créneaux. En dessous se trouvent des options comme *Signature* et *Only recipient*.
- **Pick up at a pick-up point** : une liste ou une carte avec les points relais proches, marqués *Most sustainable*. Les points relais sont groupés par transporteur. Chaque point relais affiche sa distance et ses horaires d'ouverture.

![L'option de retrait ouverte : le choix List ou Map et les points relais de DHL For You et DPD, avec leur distance et leurs horaires d'ouverture.](../../platforms/images/shopware/15-checkout-pickup-points.png)

Pour un point relais, l'adresse de livraison de la commande reste l'adresse du client. Le point relais se trouve dans les données MyParcel de la commande.

::: details Thème personnalisé ?
Le script du checkout trouve les éléments de la page par les noms de classe et les ids du thème Storefront par défaut. Un thème qui les modifie peut donner ses propres sélecteurs dans Twig. Voir [Custom themes dans le README](https://github.com/myparcelnl/shopware#custom-themes).
:::

## 12 · Quelque chose ne fonctionne pas, diagnostic
Parcourez ce tableau de haut en bas.

| Symptôme | Que vérifier |
| --- | --- |
| **Pas d'options de livraison dans le checkout** | (1) [§7](#7-rglages-checkout) : *Enable delivery options* activé ? (2) Le mode de livraison choisi est-il lié sous [Allowed shipping methods](#allowed-shipping-methods) ? (3) [§8](#8-rglages-carriers) : au moins un transporteur avec *Enable delivery options* activé ? (4) [§9](#9-rglages-produit) : aucun produit du panier avec *Disable delivery options* activé ? |
| **Les options de livraison n'apparaissent que pour un mode de livraison** | Chaque mode de livraison doit être lié à un type de colis. Liez aussi les autres. |
| **Le menu MyParcel manque** | L'utilisateur a besoin du droit *Use MyParcel*, voir [§3](#3-connecter-le-plugin-cl-api). |
| **Le statut de commande ne change pas** | Shopware change un statut seulement avec une transition directe. Vérifiez *Settings → Status management*, voir [§4](#4-rglages-orders). |
| **Pas de code de suivi dans l'e-mail de commande** | Activez *Track & Trace in email* ou *Track & Trace in account*. Les modèles d'e-mail par défaut n'affichent pas les codes de suivi. Ajoutez-les au modèle, voir [§4](#track-trace). |
| **Les réglages de l'ancien plugin ont disparu** | Ce plugin ne lit pas les données de l'ancien plugin. Saisissez-les à nouveau, voir [§2](#2-passer-de-lancien-plugin). |
| **Le chargement du ZIP échoue** | Utilisez `MyParcelShopware-<version>.zip` de la release, pas le ZIP *Source code*. Vérifiez les [versions requises](#1-installer-le-plugin). |
| **Tout part en colis, jamais en colis boîte aux lettres** | [§9](#9-rglages-produit) : réglez *Package type* sur *Mailbox package* et *Fits* sur un nombre réaliste. Vérifiez que le mode de livraison est lié à *Mailbox package*. |

## 13 · FAQ

### Le plugin fonctionne-t-il sur Shopware 6.5 ou 6.6 ?
Non. Pour Shopware 6.5 et 6.6, utilisez l'ancien plugin, [myparcelnl/shopware6](https://github.com/myparcelnl/shopware6).

### Le plugin crée-t-il des modes de livraison ?
Non. Utilisez vos propres modes de livraison et liez-les dans [Allowed shipping methods](#allowed-shipping-methods).

### Puis-je utiliser des réglages différents par canal de vente ?
Non. La clé API et les réglages s'appliquent à toute l'installation, pour tous les canaux de vente.

### Comment changer l'adresse de l'expéditeur sur le label ?
L'adresse de l'expéditeur vient de votre back-office MyParcel (*Paramètres de la boutique → Général*), pas de Shopware.

### Le client choisit un point relais : où le voir ?
Dans les données MyParcel de la commande et sur le label. L'adresse de livraison de la commande reste l'adresse du client.

### Le plugin est-il payant ?
Non. Le plugin est gratuit. Vous payez seulement les envois, au tarif MyParcel.

## Ressources & support
- [github.com/myparcelnl/shopware ↗](https://github.com/myparcelnl/shopware), code source, README et issues.
- [github.com/myparcelnl/shopware/releases ↗](https://github.com/myparcelnl/shopware/releases), changelog & téléchargements ZIP.
- [backoffice.myparcel.nl ↗](https://backoffice.myparcel.nl), compte, clé API, facturation.
- [Contacter le support MyParcel](../../contact.md), **023 - 30 30 315** · [info@myparcel.nl](mailto:info@myparcel.nl).

Ce manuel décrit la [dernière release](https://github.com/myparcelnl/shopware/releases/latest) du plugin. Les noms ou l'ordre des champs peuvent légèrement varier d'une version à l'autre.
