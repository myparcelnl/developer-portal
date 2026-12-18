---
title: Shopware 6.7
description: "From zero to a shipped parcel on Shopware 6.7: install the plugin, connect your MyParcel account, link your shipping methods and send your first label. Includes quickstart, settings reference, product and order settings, the checkout and a diagnostics table."
---

::: tip In short
The MyParcel plugin connects your Shopware 6.7 shop to MyParcel. Customers pick a delivery moment or pickup location in the checkout, you create and print labels from the Shopware admin, and the plugin can add the barcode to the order as a tracking code. No code needed: everything runs from the admin.
:::

::: warning Shopware 6.5 or 6.6?
This manual is for the plugin for **Shopware 6.7**, [myparcelnl/shopware](https://github.com/myparcelnl/shopware). For Shopware 6.5 and 6.6, use the old plugin, [myparcelnl/shopware6](https://github.com/myparcelnl/shopware6), and its [manual](https://developer.myparcel.nl/nl/documentatie/15.shopware.html). Moving from the old plugin? Read [Moving from the old plugin](#2-moving-from-the-old-plugin) first.
:::

## Quickstart: your first parcel in 15 minutes
Enough to ship your first real order today. For deeper configuration, see [Looking for…](#looking-for) below.

1. **Account.** Don't have a MyParcel account yet? Create one at [myparcel.nl/register](https://www.myparcel.nl/register).
2. **Copy the API key.** Log in to [backoffice.myparcel.nl](https://backoffice.myparcel.nl) → *Shop settings → Integration* → copy the API key.
3. **Install the plugin.** Download `MyParcelShopware-<version>.zip` from the [latest release](https://github.com/myparcelnl/shopware/releases/latest). In Shopware: **Extensions → My extensions → Upload extension** → select the ZIP. Click **Install** and activate the plugin.
4. **Connect the plugin.** Go to **Settings → Extensions → MyParcel**, click **Edit API key**, paste your key and save. The status at the top shows *Connected to MyParcel*.
5. **Link a shipping method.** On the **Checkout** tab, under *Allowed shipping methods*, link your shipping method to a package type, for example *Standard* to *Package*. Click **Save**.
6. **First label.** Open a paid order, go to the **MyParcel** tab and click **Export & print**. Your PDF opens.

::: tip You're done when you see this
- At the top of the plugin settings: *Connected to MyParcel*
- In the checkout: the MyParcel delivery options below the shipping methods
- In the order list: the barcode of your test shipment in the *MyParcel* column
:::

## Looking for…
| What do you want to do? | Go to |
| --- | --- |
| First-time setup | [Quickstart](#quickstart-your-first-parcel-in-15-minutes) |
| Move from the old plugin for Shopware 6.5 or 6.6 | [2 · Moving from the old plugin](#2-moving-from-the-old-plugin) |
| Show delivery options in the checkout | [7 · Settings · Checkout](#7-settings-checkout) |
| Look up a specific setting | [4 · Settings · Orders](#4-settings-orders) to [8 · Settings · Carriers](#8-settings-carriers) |
| A different setting per product | [9 · Product settings](#9-product-settings) |
| Create and print labels | [10 · Orders and labels](#10-orders-and-labels) |
| What the customer sees in the checkout | [11 · The checkout experience](#11-the-checkout-experience) |
| Something's not working | [12 · Something's not working: diagnostics](#12-somethings-not-working-diagnostics) |
| Answer to a frequently asked question | [13 · FAQ](#13-faq) |

## 1 · Installing the plugin
::: warning Version requirements
The plugin works on **Shopware 6.7.12** and newer 6.7 versions. From plugin version 1.1 it needs **PHP 8.3 to 8.5**; version 1.0 also works on PHP 8.2. See the [requirements in the README](https://github.com/myparcelnl/shopware#requirements).
:::

Before you start in Shopware, take care of these things in your MyParcel backoffice:

1. **Billing and return address**: *Shop settings → General*. This appears on every label.
2. **Activate carriers**: *Shop settings → Carriers*. Only enabled carriers appear in the plugin later.
3. **Generate an API key**: *Shop settings → Integration*.

Then install the plugin:

1. Download `MyParcelShopware-<version>.zip` from the [latest release](https://github.com/myparcelnl/shopware/releases/latest). Do not use the *Source code* ZIP: it has no built files and no dependencies.
2. In the Shopware admin, go to **Extensions → My extensions** and click **Upload extension**. Select the ZIP.
3. Click **Install** next to MyParcel, and then activate it.

To update, upload the ZIP of the new release in the same way and click **Update**.

::: details Installing from the console
Extract the ZIP into `custom/plugins`, so that you get `custom/plugins/MyParcelShopware`. Then run the commands from the [installation section of the README](https://github.com/myparcelnl/shopware#installation) in the root of your shop.
:::

## 2 · Moving from the old plugin
The old plugin, [myparcelnl/shopware6](https://github.com/myparcelnl/shopware6), does not work on Shopware 6.7. This plugin is a new plugin, not an update of the old one. You replace the old plugin and set this one up again.

::: warning What does not come along
This plugin does not read the data of the old plugin. You enter the API key, the settings and the MyParcel settings of your products again. Shipments that you made with the old plugin stay in your MyParcel account, but this plugin does not show them on the orders.
:::

1. **Before you update Shopware**, write down the settings of the old plugin. Create the shipments of open orders with the old plugin.
2. Deactivate and uninstall the old plugin (*MyParcel*, technical name `MyPaShopware`).
3. Update Shopware to 6.7.12 or a newer 6.7 version.
4. [Install this plugin](#1-installing-the-plugin) and [connect your account](#3-connecting-the-plugin-api-key).
5. Enter your settings again in **Settings → Extensions → MyParcel**.
6. Link your shipping methods to a package type, see [Allowed shipping methods](#allowed-shipping-methods). The old plugin created a shipping method named *MyParcel* (or *SendMyParcel*). The uninstall does not remove it, so you can link that one or use your own.
7. Enter the MyParcel settings of your products again, on the **MyParcel** tab of the product page.
8. Does your theme or a mail template use templates or data of the old plugin? Remove those parts.
9. Place a test order and create a shipment for it.

The full steps are in [UPGRADE.md](https://github.com/myparcelnl/shopware/blob/main/UPGRADE.md).

## 3 · Connecting the plugin (API key)
Open **Settings → Extensions → MyParcel**. You can also click **Open extension** in the context menu of the plugin in **Extensions → My extensions**.

![The connection bar of the plugin: the status Connected to MyParcel and the buttons Edit API key, Edit webhooks and Debugging.](./images/shopware/01-connection-bar.png)

1. Click **Edit API key**.
2. Paste the key from your MyParcel backoffice.
3. Save. The status changes to *Connected to MyParcel*.

The API key and all settings apply to the whole Shopware installation, for all sales channels. A Belgian account uses SendMyParcel automatically.

::: tip Who can open the plugin?
A user needs the **Use MyParcel** permission. Set it in **Settings → Users & permissions → Roles → Detailed privileges**. An admin user has it.
:::

::: warning Not working?
Most common causes: a space copied before or after the key · a key from a different MyParcel account · the user has no *Use MyParcel* permission.
:::

## 4 · Settings · Orders
The first tab sets how orders flow from Shopware to MyParcel.

![The Orders tab: General, Order status automation, Track & Trace, Default weights and Order notes.](./images/shopware/02-orders-tab.png)

### General
- **Concept shipments**. On: the shipment stays a concept in MyParcel, and you can still change it. Off: the shipment is registered with the carrier at once. *On while you set up, off once everything runs steadily.*
- **Automated processing**: the order status at which the plugin exports an order to MyParcel: *None*, *Open*, *In Progress*, *Done* or *Cancelled*. The plugin does not check if the order is paid. Start with *None*.
- **Send return email**: when you create a return label, MyParcel sends it to the customer by email.
- **Save customer address to address book**: addresses of orders go to your MyParcel address book.
- **Share customer information**: sends the email address and phone number of the customer to MyParcel. MyParcel uses the email address for its Track & Trace mail. *Recommended on.*

### Order status automation
Link MyParcel events to Shopware order statuses, so the status follows the parcel without manual work.

- **Order status on label create**: the order status when a label is created, for example *In Progress*.
- **Order status when label scanned**: the order status when the carrier scans the label.
- **Order status when delivered**: the order status when the parcel is delivered, for example *Done*.
- **Send notification after**: when the Track & Trace email is sent.

::: warning Shopware only allows direct transitions
Shopware changes the order status only when there is a direct transition from the current status to the new one. If there is none, the order keeps its status. Check the transitions in **Settings → Status management**.
:::

### Track & Trace
- **Track & Trace in email**: Track & Trace in the emails of your shop.
- **Track & Trace in account**: Track & Trace in the customer account.

Both settings are off by default. When one of them is on and a shipment gets a barcode, the plugin adds the barcode to the tracking codes of the order delivery. Shopware uses one field for the emails and the customer account, so the two settings have the same effect. Shopware shows these codes in the admin and in the customer account, with the tracking URL of the shipping method. The default mail templates of Shopware do not show tracking codes. To add them to a mail template, see [Tracking codes in the README](https://github.com/myparcelnl/shopware#tracking-codes).

### Default weights
The empty weight of the packaging. The plugin adds it to the product weight of each shipment with that package type.

| Setting | Typical empty weight |
| --- | --- |
| Base weight of a parcel (g) | 200 – 400 g |
| Base weight of a small package (g) | 100 – 200 g |
| Base weight of a mailbox package (g) | 50 – 100 g |
| Base weight of a digital stamp (g) | 10 – 30 g |

### Order notes
- **Barcode in note**: adds the Track & Trace barcode to the order note. Handy for warehouse pickers.

## 5 · Settings · Labels
How labels look and how they are printed.

![The Labels tab: Description, Direct Print, Prompt for label position and the defaults for label output, format and position.](./images/shopware/03-labels-tab.png)

- **Description**: free text on the label, for example an internal reference.
- **Direct Print**: creates the label and prints it on your printer group as soon as you export a shipment. *Recommended on* with a label printer.
- **Prompt for label position**: asks for format, output and position before each print. On for flexibility, off for speed.
- **Label output**: *Open label in new tab* or *Download label*.
- **Label format**: *A4 (4 per page)* or *A6 (label printer)*.
- **Label position(s) on A4**: *Top left*, *Top right*, *Bottom left*, *Bottom right*. Select more than one to use a sheet fully.

## 6 · Settings · Customs
Required for shipments outside the EU. You can change these values per product, see [9 · Product settings](#9-product-settings).

![The Customs tab: Package contents, Customs code and Country of origin.](./images/shopware/04-customs-tab.png)

- **Package contents**: *Goods*, *Samples*, *Documents*, *Gifts* or *Return shipment*. Most shops use *Goods*.
- **Customs code**: the HS code that applies to most of your products. Look it up at [tarief.douane.nl](https://tarief.douane.nl).
- **Country of origin**: where your products are made, not where you store them. Check this field: select the country yourself.

## 7 · Settings · Checkout
What your customer sees in the checkout.

![The Checkout tab: Enable delivery options, Allowed shipping methods, Price type, Delivery options title, Custom CSS, pickup location view, tax fields, Closed days and Exclude parcel lockers.](./images/shopware/05-checkout-tab.png)

### Delivery options
- **Enable delivery options**: the main switch for the MyParcel delivery options in the checkout. It is on until you turn it off.
- **Price type**: *Included* or *Excluded*. Shows whether the delivery price is included in the total price.
- **Delivery options title**: the heading above the delivery options.
- **Custom CSS**: your own CSS for the delivery options, to match your theme.
- **Show tax fields at checkout**: VAT fields for business customers.
- **Closed days**: dates on which you do not ship, such as holidays.
- **Exclude parcel lockers**: hides parcel lockers as a pickup location.

### Allowed shipping methods
The plugin creates no shipping methods. You use your own Shopware shipping methods and link each one to a MyParcel package type. **The delivery options only show for a linked shipping method.**

![Allowed shipping methods: the shipping method Standard is linked to the package type Package.](./images/shopware/06-allowed-shipping-methods.png)

1. Click a package type on the left, for example **Package**.
2. Turn on the shipping methods that ship with that package type.
3. Click **Save** at the bottom of the tab.

A shipping method can be linked to one package type. The list shows *Already selected under: …* for a shipping method that is linked to another package type. Turn off **Show assigned** to hide the shipping methods that are linked to another package type.

The list on the left also has **Default** and **None**. *Default* uses all package types of your carriers. *None* turns off the delivery options for the shipping method.

### Pickup locations
- **Default view**: *List* or *Map*.
- **Allow users to switch between list and map**: *Recommended on.*

## 8 · Settings · Carriers
One sub-tab for each carrier that your MyParcel contract supports, for example PostNL, DPD, DHL For You, DHL Parcel Connect, DHL Europlus, DHL Freight, UPS Standard and UPS Express Saver. Every carrier has the same structure. This manual uses **PostNL** as the example.

![The Carriers tab with a sub-tab per carrier, the default export settings and the default export settings for returns.](./images/shopware/07-carriers-tab.png)

### Default export settings
The options that the plugin applies to every new shipment of this carrier.

- **Activate age check (18+)**: for alcohol, tobacco and similar products.
- **Enable signature**: the recipient signs for the parcel.
- **Enable only recipient**: no delivery to the neighbours.
- **Enable direct return**: the parcel goes back at once when delivery fails.
- **Enable larger than 100 x 70 x 58 cm**: for large parcels. The carrier can charge a surcharge.
- **Priority delivery**, **Disable track & trace**, **Activate receiving code**, **Enable insurance**: turn these on when your contract has them and you need them for most shipments.

### Default export settings for returns
- **Default package type**: the package type of return shipments.
- **Enable larger than 100 x 70 x 58 cm**: for large returns.

### Delivery options and home delivery
![Delivery options of a carrier: Enable delivery options, the home delivery prices, Delivery days window, Drop-off delay and Drop-off possibilities.](./images/shopware/08-carrier-home-delivery.png)

- **Enable delivery options**: without this switch the carrier does not show in the checkout.
- **Enable home delivery**: offers delivery at home or at work.
- **Default package type**: usually *Default* or *Package*.
- **Digital stamp price**, **Mailbox package price**, **Small package price**: the price per package type.
- **Activate international mailbox package** and **Unfranked price**: for mailbox packages outside the Netherlands.
- **Delivery days window**: how many days ahead the customer can choose.
- **Drop-off delay**: the number of days you need to process an order.
- **Drop-off possibilities**: the days you hand in parcels, with the last order time per day.

### Delivery moments, shipment options and pickup locations
![Delivery moments, shipment options and pickup locations of a carrier, each with a price field.](./images/shopware/09-carrier-delivery-moments.png)

- **Monday delivery**, **Standard delivery**, **Morning delivery**, **Evening delivery**: the delivery moments the customer can choose, each with its own price.
- **Only recipient**, **Allow priority delivery (24 hours)**, **Signature**: the options the customer can add, each with its own price.
- **Enable pickup locations** and **Pickup price**: lets the customer choose a pickup location.

::: tip Prices in the cart
Each fee of the chosen delivery options is a separate line in the cart, with the tax rules of the shipping costs. A pickup discount never makes the shipping costs negative, also not after a free-shipping promotion.
:::

::: warning Don't forget to save
Click **Save** at the bottom of the carrier tab before you go to another tab.
:::

## 9 · Product settings
Open a product and go to the **MyParcel** tab. Here you change the global settings for this product. Each variant has its own settings. Save with the **Save** button of the product.

![The MyParcel tab of a product: MyParcel options, Product delivery options, Product customs options and Product export options.](./images/shopware/10-product-myparcel.png)

### MyParcel options
- **Package type**: *Default* or a fixed package type for this product.
- **Fits**: how many of this product fit in one mailbox package. `-1` uses the default.

### Product delivery options
- **Drop off delay**: extra days to process this product, for example for products made to order. `-1` uses the default.
- **Disable delivery options**: hides the delivery options when this product is in the cart. Then the delivery options are off for the whole order.
- **Exclude parcel lockers**: no parcel lockers for this product.

### Product customs options
- **Country of origin**: overrides the value on the [Customs](#6-settings-customs) tab.
- **Customs code**: the HS code of this product.
- **External product reference**: a reference in an external system, for example the Zonos Catalog Item ID.

### Product export options
Force a shipment option for this product, such as **Activate age check (18+)**, **Activate signature** or **Activate insurance**. Leave **Inherit from default** on to use the setting of the carrier.

## 10 · Orders and labels
### The order list
**Orders → Overview** has a **MyParcel** column. It shows the carrier, the barcode, the package type and the status of each shipment. Use the buttons in the column to edit or export the shipment of one order.

![The order list with the MyParcel column: carrier, barcode, package type and status, plus the buttons to edit and export.](./images/shopware/11-order-list.png)

Select more orders to process them at once. The bar above the list shows **Print**, **Export & print**, **Export** and **Edit**.

![Two selected orders with the bulk actions Print, Export & print, Export and Edit.](./images/shopware/12-bulk-actions.png)

### The MyParcel tab of an order
Open an order and go to the **MyParcel** tab.

![The MyParcel tab of an order: the shipment options, the buttons Save, Export, Print and Export & print, and the Labels table.](./images/shopware/13-order-myparcel-tab.png)

- **Carrier**, **Package type** and **Delivery type** of this shipment.
- **Label amount**: the number of labels to print.
- **Length**, **Width**, **Height** (in cm).
- Shipment options such as **Only recipient**, **18+ check**, **Receiving code**, **Signature** and **Return**. **Inherit from default** uses the carrier setting.
- **Insurance**: the insured amount.
- The buttons **Save**, **Export**, **Print** and **Export & print**.
- The **Labels** table with the Track & Trace code, the status and the last update of each label.

::: warning Save changes before printing
Changed a field? Click **Save** before you print, otherwise MyParcel uses the old values.
:::

### Workflow: per order
1. Open the order and go to the **MyParcel** tab.
2. Check the carrier, package type and options.
3. Click **Export & print**.

### Workflow: in bulk
1. In **Orders → Overview**, select the orders.
2. Click **Export & print**.

::: tip Fully automatic
Set *Automated processing* on the [Orders](#4-settings-orders) tab to a status, and turn *Concept shipments* off. Every order with that status then becomes a shipment without an extra step. The plugin does not check if the order is paid.
:::

## 11 · The checkout experience
The delivery options show on the checkout confirm page, below the shipping methods. The customer sees them when:

- *Enable delivery options* on the [Checkout](#7-settings-checkout) tab is on;
- the cart has products to deliver, and no product has *Disable delivery options* on;
- the chosen shipping method is linked to a package type in [Allowed shipping methods](#allowed-shipping-methods).

![The checkout of the Shopware Storefront: the shipping method Standard with below it the MyParcel delivery options: a choice of delivery days, the time slots of PostNL, DPD and DHL For You, Signature, Only recipient and the pickup option.](./images/shopware/14-checkout-delivery-options.png)

The customer chooses between:

- **Delivery at home or at work**: the delivery day, then the carrier and the time slot of the delivery. Each carrier with delivery options on shows its own time slots. Below them are options such as *Signature* and *Only recipient*.
- **Pick up at a pick-up point**: a list or a map with pickup locations nearby, marked *Most sustainable*. The locations are grouped per carrier. Each location shows its distance and its opening hours.

![The open pickup option: the List and Map switch and the pickup locations of DHL For You and DPD, with their distance and opening hours.](./images/shopware/15-checkout-pickup-points.png)

For a pickup location, the shipping address of the order stays the address of the customer. The pickup location is in the MyParcel data of the order.

::: details Custom theme?
The checkout script finds the parts of the checkout page by the class names and ids of the default Storefront theme. A theme that changes them can give its own selectors in Twig. See [Custom themes in the README](https://github.com/myparcelnl/shopware#custom-themes).
:::

## 12 · Something's not working: diagnostics
Run through this table from top to bottom.

| Symptom | What to check |
| --- | --- |
| **No delivery options in the checkout** | (1) [§7](#7-settings-checkout): *Enable delivery options* on? (2) Is the chosen shipping method linked under [Allowed shipping methods](#allowed-shipping-methods)? (3) [§8](#8-settings-carriers): at least one carrier with *Enable delivery options* on? (4) [§9](#9-product-settings): no product in the cart with *Disable delivery options* on? |
| **Delivery options show for one shipping method only** | Each shipping method must be linked to a package type. Link the others too. |
| **The MyParcel menu is missing** | The user needs the *Use MyParcel* permission, see [§3](#3-connecting-the-plugin-api-key). |
| **The order status does not change** | Shopware only changes a status with a direct transition. Check *Settings → Status management*, see [§4](#4-settings-orders). |
| **No tracking code in the order mail** | Turn on *Track & Trace in email* or *Track & Trace in account*. The default mail templates do not show tracking codes. Add them to the template, see [§4](#track-trace). |
| **Settings of the old plugin are gone** | This plugin does not read the data of the old plugin. Enter them again, see [§2](#2-moving-from-the-old-plugin). |
| **Upload of the ZIP fails** | Use `MyParcelShopware-<version>.zip` from the release, not the *Source code* ZIP. Check the [requirements](#1-installing-the-plugin). |
| **Everything ships as a parcel, never as a mailbox package** | [§9](#9-product-settings): set *Package type* to *Mailbox package* and *Fits* to a realistic number. Check that the shipping method is linked to *Mailbox package*. |

## 13 · FAQ

### Does the plugin work on Shopware 6.5 or 6.6?
No. Use the old plugin, [myparcelnl/shopware6](https://github.com/myparcelnl/shopware6), for Shopware 6.5 and 6.6.

### Does the plugin create shipping methods?
No. Use your own shipping methods and link them in [Allowed shipping methods](#allowed-shipping-methods).

### Can I use different settings per sales channel?
No. The API key and the settings apply to the whole installation, for all sales channels.

### How do I change the sender address on the label?
The sender address comes from your MyParcel backoffice (*Shop settings → General*), not from Shopware.

### Customer picks a pickup location: where do I see it?
In the MyParcel data of the order and on the label. The shipping address of the order stays the address of the customer.

### Does the plugin cost money?
No. The plugin is free. You only pay for the shipments at your MyParcel rate.

## Resources & support
- [github.com/myparcelnl/shopware ↗](https://github.com/myparcelnl/shopware): source code, README and issues.
- [github.com/myparcelnl/shopware/releases ↗](https://github.com/myparcelnl/shopware/releases): changelog and ZIP downloads.
- [backoffice.myparcel.nl ↗](https://backoffice.myparcel.nl): account, API key, billing.
- [Contact MyParcel support](../contact.md): **023 - 30 30 315** · [info@myparcel.nl](mailto:info@myparcel.nl).

This manual describes the [latest release](https://github.com/myparcelnl/shopware/releases/latest) of the plugin. Field names or their order can differ slightly between versions.
