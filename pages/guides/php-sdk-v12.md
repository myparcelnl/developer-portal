---
title: PHP SDK v12
description: "Use myparcelnl/sdk v12 to create shipments, fetch labels, track parcels, handle returns and webhooks, search and validate addresses, check carrier capabilities, and connect a shop with MyParcel Connect to push orders and receive commands."
---

Use this page to integrate with MyParcel through `myparcelnl/sdk` v12: create shipments, fetch labels, follow track and trace, create returns, subscribe to webhooks, search and validate addresses, check what a carrier offers, and connect a shop with MyParcel Connect to push orders and receive commands.

## Requirements

| | Version |
| --- | --- |
| PHP | 8.3 or later |
| Extensions | `ext-openssl`, for MyParcel Connect only |

## Install

```
composer require myparcelnl/sdk:^12.0@beta
```

## Authentication

v12 authenticates in one of two ways:

- **An API key.** Most services on this page take the key of your MyParcel account as their first constructor argument. Use this for an integration against your own shop.
- **MyParcel Connect.** For an integration you publish and other people install. The merchant authorises the shop in their own browser and you never handle their API key. Connect authenticates the e-commerce services only, which today means the order push and the product push. See [MyParcel Connect](#myparcel-connect).

The API key is optional for a factory and for most services. Without one, the SDK reads the `API_KEY` environment variable. `API_KEY_NL` and `API_KEY_BE` are deprecated: the SDK reads them only when `API_KEY` is not set, and then triggers a deprecation warning. A factory without any key throws an `InvalidArgumentException`. A service creates its client at the first request, so the first request throws that exception, not the constructor. `ApiKeyService` and `ShipmentTrackTraceService` have a required API key argument.

## Services

| Service | Use it to |
| --- | --- |
| `ShipmentCreateService` | Create shipments, as concepts or with labels |
| `ShipmentQueryService` | Find shipments by ID, by reference or by the query parameters of `GET /shipments` |
| `ShipmentDeleteService` | Delete concept shipments |
| `ShipmentLabelsService` | Get label PDFs, links or direct downloads |
| `ShipmentPrintService` | Create shipments and print their labels on a printer group |
| `ShipmentTrackTraceService` | Fetch track and trace data |
| `ReturnShipmentService` | Create related or unrelated return shipments |
| `MultiColloShipmentService` | Split a shipment into several colli |
| `WebhookService` | Subscribe to, unsubscribe from and list webhooks |
| `ApiKeyService` | Check an API key and read who it belongs to |
| `CapabilitiesService` | Check what a carrier offers for a given destination, package and set of options |
| `CarrierContractDefinitionsService` | Fetch everything each carrier can offer an account, across all its contracts |
| `ApiMapperService` | Convert carrier, delivery type and package type values between different endpoint definitions |
| `ConnectService` | Connect a shop with MyParcel Connect and keep its access token usable |

To search and validate addresses, use the client of `AddressApiFactory`: see [Search and validate addresses](#search-and-validate-addresses).

## Create a shipment

A shipment is the generated model `ShipmentPostShipmentsRequestV11DataShipmentsItem`. Build it with the generated models and their public properties, which PHP type-checks, and pass an array of shipments to `ShipmentCreateService`:

```php
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\RefShipmentPackageType;
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\RefTypesCarrier;
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\ShipmentPostShipmentsRequestV11DataShipmentsItem as Shipment;
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\ShipmentPostShipmentsRequestV11DataShipmentsItemOptions as ShipmentOptions;
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\ShipmentPostShipmentsRequestV11DataShipmentsItemRecipient as Recipient;
use MyParcelNL\Sdk\Services\Shipment\ShipmentCreateService;

$recipient             = new Recipient();
$recipient->cc         = 'NL';
$recipient->street     = 'Antareslaan';
$recipient->number     = '31';
$recipient->person     = 'John Doe';
$recipient->city       = 'Hoofddorp';
$recipient->postalCode = '2132 JE';

$options              = new ShipmentOptions();
$options->packageType = RefShipmentPackageType::Package;

$shipment            = new Shipment();
$shipment->carrier   = RefTypesCarrier::Postnl;
$shipment->recipient = $recipient;
$shipment->options   = $options;

$service = new ShipmentCreateService('your-api-key');
$mapping = $service->create([$shipment]);
// [shipmentId => referenceIdentifier, ...]
```

A property has the camelCase name of the API field, such as `postalCode` for `postal_code`. Use the enum cases of the generated client for carriers, package types and other fixed values, as in this example, rather than plain numbers. The enums are PHP enums: write `RefTypesCarrier::Postnl`, not the v11 constant `::POSTNL`. The ID enums, such as `RefTypesCarrier` and `RefShipmentPackageType`, hold the IDs the shipment API expects. [Value mapping](#value-mapping) converts a v2 name such as `POSTNL` to an ID.

A flag of the options, such as `$options->signature`, takes `RefTypesIntBoolean::True` or `RefTypesIntBoolean::False`, or the int `1` or `0`. A delivery type is the ID, such as `RefTypesDeliveryType::Standard->value`.

You can also fill a model from an array with the API field names. Use this for input that is already an array, such as a database record or a form. `CoreApiModels::toModel()` reads a nested object, such as the recipient, from a nested array:

```php
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\RefShipmentPackageType;
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\RefTypesCarrier;
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\ShipmentPostShipmentsRequestV11DataShipmentsItem as Shipment;
use MyParcelNL\Sdk\Client\Jane\CoreApiModels;

$shipment = CoreApiModels::toModel([
    'carrier'   => RefTypesCarrier::Postnl->value,
    'options'   => ['package_type' => RefShipmentPackageType::Package->value],
    'recipient' => [
        'cc'          => 'NL',
        'street'      => 'Antareslaan',
        'number'      => '31',
        'person'      => 'John Doe',
        'city'        => 'Hoofddorp',
        'postal_code' => '2132 JE',
    ],
], Shipment::class);
```

`toModel()` does not check the values. A model without additional properties, such as the recipient, drops a key that is not an API field name, also the camelCase name `postalCode`. A model with additional properties, such as the shipment options, sends such a key. A value of the wrong PHP type throws a `TypeError`. When you write a shipment by hand, build it with the generated models and enums, as in the first example: PHP then checks each type, and the enums list the values.

The generated client checks each shipment against the API specification before the request goes out. A shipment that does not match, for example without a recipient, throws a `ValidationException` that lists each problem, and nothing is sent. The API still checks the shipment too.

`create()` returns the ID of each new shipment with its reference identifier. Keep the ID: every other shipment service works with it. A shipment without a reference identifier gets one that starts with `sdk_`.

`create()` also takes a label format, `ShipmentParametersPaperSize::A4` or `ShipmentParametersPaperSize::A6`, or the string `'A4'` or `'A6'`, and, for A4, the label positions as its second and third arguments. Its fourth argument takes the other query parameters of `POST /shipments`, such as `['send_return_mail' => 0]`; the generated client rejects a name or a type that the API specification does not have. `send_return_mail` is the int `1` or `0`, not a `RefTypesIntBoolean` case.

`CoreApiModels::toArray($shipment)` gives the array with the API field names back, for example to log a shipment, and `CoreApiModels::copy($shipment)` copies a shipment with its nested models.

## Find and delete shipments

```php
use MyParcelNL\Sdk\Services\Shipment\ShipmentDeleteService;
use MyParcelNL\Sdk\Services\Shipment\ShipmentQueryService;

$query = new ShipmentQueryService('your-api-key');

$shipment  = $query->find(12345);
$shipments = $query->findMany([12345, 12346]);
$shipments = $query->findByReferenceId('order-42');

(new ShipmentDeleteService('your-api-key'))->deleteMany([12345, 12346]);
```

A shipment you find is the generated `ShipmentDefsShipment`. Read its public properties: `$shipment->barcode`, `$shipment->linkConsumerPortal` and a nested object such as `$shipment->recipient->cc`. Most properties that the API did not send are not set: read them with `??`, such as `$shipment->recipient->street ?? null`.

An enum field, such as `$shipment->carrierId`, holds the enum case, such as `RefTypesCarrier::Postnl`, or the raw value for a value the SDK does not know yet. A flag, such as `$shipment->hidden` or `$shipment->options->signature`, holds `RefTypesIntBoolean::True` or `RefTypesIntBoolean::False`. A case is an object, so `if ($shipment->hidden)` is always true: compare with the case, or read `->value`.

`query()` takes the query parameters of `GET /shipments` as an array:

```php
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\RefTypesCarrier;

$shipments = $query->query([
    'carrier_id' => RefTypesCarrier::Postnl,
    'status'     => [1, 2],
    'hidden'     => false,
]);
```

- A value can be an enum case, such as `RefTypesCarrier::Postnl`, or a boolean. The SDK converts it to the value that the API expects.
- `carrier_id`, `package_type`, `shipment_type`, `shop_id` and `status` also take a list of integers, such as `[1, 2]`. An empty list for one of these keys leaves the filter out.
- A key with a `null` value or an empty string leaves the filter out.
- `query()` throws an `InvalidArgumentException` for a key that `GET /shipments` does not have, and for a type that the API specification does not allow, such as `'hidden' => 1`.
- `query()` also throws an `InvalidArgumentException` for an array for another key, also for an empty array, such as `'barcode' => []`. For a list of shipment IDs, use `findMany()`.

## Labels

```php
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\RefShipmentLabelPrintingPosition;
use MyParcelNL\Sdk\Services\Labels\ShipmentLabelsService;

$labels = new ShipmentLabelsService('your-api-key');

// The PDF itself
$labels->setPdfOfLabels([12345, 12346]);
$pdf = $labels->getLabelPdf();

// A link to the PDF
$labels->setLinkOfLabels([12345], RefShipmentLabelPrintingPosition::TopLeftQuadrant->value);
$url = $labels->getLinkOfLabels();

// Send the PDF to the browser as a download
$labels->downloadPdfOfLabels();
```

An error response, such as a 404 for an unknown shipment, throws a generated exception, such as `GetShipmentsLabelsNotFoundException`. See [Handle errors](#handle-errors).

`downloadPdfOfLabels()` sends the PDF with its own headers and then ends the script with `exit`, so call it last. Pass `true` to open the PDF in the browser instead of downloading it.

The second argument of `setPdfOfLabels()` and `setLinkOfLabels()` sets both the paper format and where the labels go on the page. Use the value of a `RefShipmentLabelPrintingPosition` case for the positions: `TopLeftQuadrant` (1), `TopRightQuadrant` (2), `BottomLeftQuadrant` (3) and `BottomRightQuadrant` (4). Pass the value, such as `RefShipmentLabelPrintingPosition::TopLeftQuadrant->value`, not the case itself: the service reads a number or an array of numbers. The default is the top left quadrant.

| Value | Result |
| --- | --- |
| One position | A4, filling the page from that position onwards. `TopRightQuadrant` prints on positions 2, 3 and 4. |
| An array of positions | A4, on exactly those positions |
| Anything else, such as `false` | A6 |

## Printer groups

`ShipmentPrintService` creates the shipments you pass and sends their labels straight to a printer group, without a PDF in between. It does not print shipments that already exist.

```php
use MyParcelNL\Sdk\Services\Shipment\ShipmentPrintService;

$mapping = (new ShipmentPrintService('your-api-key'))->print([$shipment], 'your-printer-group-id');
// [shipmentId => referenceIdentifier, ...]
```

The account needs a working printer group before this call succeeds. Set it up through the [Printing API](../api/printing.md):

1. Create a printer group with [`POST /create-printer-group`](../api/printing.md#post-create-printer-group).
2. Make the printers known with [`POST /sync-printers`](../api/printing.md#post-sync-printers), then add one to the group with [`POST /assign-printer-to-group`](../api/printing.md#post-assign-printer-to-group).
3. Give the shop access to the group with [`POST /allow-shops-access-to-printer-group`](../api/printing.md#post-allow-shops-access-to-printer-group).
4. Turn on direct printing with [`POST /enable-direct-printing`](../api/printing.md#post-enable-direct-printing).

The account also needs a subscription with direct printing. Without it, the API answers with a 406 and `print()` throws a `PostShipmentsClientErrorException`.

The SDK has no public service to list printer groups. Read the ID of the group from [`GET /printer-groups`](../api/printing.md#get-printer-groups).

## Track and trace

```php
use MyParcelNL\Sdk\Services\TrackTrace\ShipmentTrackTraceService;

$traces = (new ShipmentTrackTraceService('your-api-key'))->fetchTrackTraceData([12345]);
```

Each trace is the generated `ShipmentDefsTrackTrace`, keyed by shipment ID, with the status and the history of the shipment as public properties: `$trace->status` and `$trace->history`. `$trace->linkTracktrace` is the carrier's own tracking URL. A trace has no barcode: read `$shipment->barcode` of a shipment from `ShipmentQueryService`.

## Returns

A related return is linked to a shipment you already sent. An unrelated return stands on its own:

```php
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\RefTypesCarrier;
use MyParcelNL\Sdk\Services\Returns\ReturnShipmentService;

$returns = new ReturnShipmentService('your-api-key');

$related = $returns->createRelated([
    [
        'parent'  => 12345,
        'carrier' => RefTypesCarrier::Postnl->value,
        'name'    => 'John Doe',
        'email'   => 'john@example.com',
    ],
]);

$unrelated = $returns->createUnrelated([
    ['carrier' => RefTypesCarrier::Postnl->value, 'name' => 'John Doe', 'email' => 'john@example.com'],
]);
```

Each return shipment is an array with the API field names, so the carrier is a numeric carrier ID here: the value of a `RefTypesCarrier` case. The generated client checks a return shipment before it sends it. A related return needs `parent`, `carrier`, `email` and `name`, and an unrelated return needs at least the carrier; otherwise the call throws a `ValidationException` and no request goes out. Leave a field out instead of setting it to `null`, and leave out keys the API does not know, because they go into the request.

`createRelated()` takes a second argument, `$sendMail`. Set it to `true` and MyParcel emails the return label to the consumer of the original shipment. It defaults to `false`. Leave it off while you test, or a real customer receives the mail.

## Multi-collo

Split one shipment into several colli that travel together. `splitShipment()` takes the generated shipment model and returns a copy with the secondary shipments, which you pass to `create()`:

```php
use MyParcelNL\Sdk\Services\MultiCollo\MultiColloShipmentService;

$multiCollo = (new MultiColloShipmentService())->splitShipment($shipment, 3);
$mapping    = $service->create([$multiCollo]);
```

## Webhooks

```php
use MyParcelNL\Sdk\Services\Webhook\WebhookService;

$webhooks = new WebhookService('your-api-key');

$id = $webhooks->subscribe(
    WebhookService::HOOK_SHIPMENT_STATUS_CHANGE,
    'https://example.com/webhook'
);

$all = $webhooks->getAll();
$webhooks->unsubscribe($id);
```

`getAll()` returns Jane models: read `$subscription->hook`, `$subscription->url` and `$subscription->id`.

| Constant | Fires when |
| --- | --- |
| `HOOK_SHIPMENT_STATUS_CHANGE` | A shipment changes status |
| `HOOK_SHIPMENT_LABEL_CREATED` | A label is created |
| `HOOK_ORDER_STATUS_CHANGE` | An order changes status |
| `HOOK_SHOP_CARRIER_ACCESSIBILITY_UPDATED` | The carriers available to a shop change |
| `HOOK_SHOP_UPDATED` | A shop is updated |

## Check an API key

```php
use MyParcelNL\Sdk\Services\Auth\ApiKeyService;

$service   = new ApiKeyService('your-api-key');
$isValid   = $service->isValid();
$principal = $service->getPrincipal();
```

`getPrincipal()` returns a `PrincipalShop` or a `PrincipalUser`: Jane models with public properties, such as `$principal->shopIds`. An API key belongs to a shop, so IAM answers with a `PrincipalShop`; a `PrincipalUser` is the answer for a user token.

`isValid()` returns `false` only for a 401. Another error, such as a network error, says nothing about the key, so `isValid()` throws it.

Use this in a settings screen, so a merchant learns that a key is wrong before the first shipment fails.

## Search and validate addresses

`AddressApiFactory::make()` returns a client for the [Address API](../api/address.md). Use it to complete an address while a customer types, or to check an address before you create a shipment.

`make()` takes the API key, the host, the user agent, extra headers and your own Symfony `HttpClientInterface`. All arguments are optional.

### Search addresses

`getAddress()` returns a list of addresses. The query parameters depend on the country. Pass each value as a string, except `limit`. For `countryCode`, use the `value` of the generated enum `Alpha2CountryCode`.

#### Netherlands only

Search with the postal code and the house number:

```php
use MyParcelNL\Sdk\Client\Generated\Jane\AddressApi\Model\Alpha2CountryCode;
use MyParcelNL\Sdk\Services\AddressApi\AddressApiFactory;

$client = AddressApiFactory::make('your-api-key');

$response = $client->getAddress(queryParameters: [
    'countryCode' => Alpha2CountryCode::Nl->value,
    'postalCode'  => '2132JE',
    'houseNumber' => '31',
    'limit'       => 10,
]);

foreach ($response->results as $address) {
    echo $address->street . ' ' . ($address->houseNumber ?? '') . ', ' . $address->city;
}
```

To search for one addition, such as an apartment, add `houseNumberSuffix`. Without a `limit`, the client sends a limit of 5.

#### All other countries

Pass the address as text in `query`. The API ignores `postalCode`, `houseNumber` and `houseNumberSuffix`:

```php
use MyParcelNL\Sdk\Client\Generated\Jane\AddressApi\Model\Alpha2CountryCode;

$response = $client->getAddress(queryParameters: [
    'countryCode' => Alpha2CountryCode::Be->value,
    'query'       => 'Meir 1, Antwerpen',
]);
```

#### Read the results

The class of a result depends on the country:

| Country | Class | Addition to the house number |
| --- | --- | --- |
| Belgium | `AddressBelgium` | `boxNumber` |
| Every other country | `AddressInternational` | `houseNumberSuffix` |
| Netherlands | `AddressNetherlands` | `houseNumberSuffix` |

An address does not always have a `houseNumber`, an addition, a `municipality`, a `latitude` or a `longitude`. Outside the Netherlands and Belgium, the `postalCode` can be missing too. Read these properties with `??`, as the example does.

### Validate an address

`getValidate()` checks one address. `countryCode` is required, and a Dutch address also needs a `houseNumber`:

```php
use MyParcelNL\Sdk\Client\Generated\Jane\AddressApi\Model\Alpha2CountryCode;

$result = $client->getValidate(queryParameters: [
    'countryCode' => Alpha2CountryCode::Nl->value,
    'postalCode'  => '2132JE',
    'houseNumber' => '31',
]);

$isValid = $result->valid;
```

The API checks the format of the address and if the address exists. To check only the format, add `'validationType' => 'FORMAT'`.

### Handle address errors

For an error response, both methods throw an exception that implements `MyParcelNL\Sdk\Client\Generated\Jane\AddressApi\Exception\ApiException`. An API key that is not valid gives an `UnauthorizedException`, and a query that the API does not accept gives a `BadRequestException`. When the API does not answer, they throw a Symfony `TransportExceptionInterface`.

The client checks the names and the types of the query parameters before it sends the request. For a missing `countryCode` in `getValidate()`, an unknown name or a wrong type, it throws an `InvalidArgumentException`.

## Carrier capabilities

`CapabilitiesService` tells you what a carrier offers for a given destination, package and set of options. `get()` takes the generated request model `CapabilitiesPostCapabilitiesRequestV2`. Build it with the generated models and enums. The properties have the camelCase field names of the capabilities API. You do not need to build a shipment first:

```php
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\CapabilitiesPostCapabilitiesRequestV2;
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\CapabilitiesPostCapabilitiesRequestV2Options;
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\CapabilitiesPostCapabilitiesRequestV2PhysicalProperties;
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\CapabilitiesPostCapabilitiesRequestV2PhysicalPropertiesWeight;
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\CapabilitiesPostCapabilitiesRequestV2PhysicalPropertiesWeightUnit;
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\CapabilitiesPostCapabilitiesRequestV2Recipient;
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\RefCapabilitiesSharedCarrierV2;
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\RefShipmentPackageTypeV2;
use MyParcelNL\Sdk\Services\Capabilities\CapabilitiesService;

$recipient              = new CapabilitiesPostCapabilitiesRequestV2Recipient();
$recipient->countryCode = 'NL';

$weight        = new CapabilitiesPostCapabilitiesRequestV2PhysicalPropertiesWeight();
$weight->value = 2000;
$weight->unit  = CapabilitiesPostCapabilitiesRequestV2PhysicalPropertiesWeightUnit::G;

$physicalProperties         = new CapabilitiesPostCapabilitiesRequestV2PhysicalProperties();
$physicalProperties->weight = $weight;

$options                    = new CapabilitiesPostCapabilitiesRequestV2Options();
$options->requiresSignature = new stdClass();

$request                     = new CapabilitiesPostCapabilitiesRequestV2();
$request->recipient          = $recipient;
$request->carrier            = RefCapabilitiesSharedCarrierV2::Postnl;
$request->packageType        = RefShipmentPackageTypeV2::Package;
$request->physicalProperties = $physicalProperties;
$request->options            = $options;

$response = (new CapabilitiesService())->get($request);

foreach ($response->results as $result) {
    $result->carrier;            // RefCapabilitiesSharedCarrierV2::Postnl, or the raw string
    $result->contract->id;
    $result->packageTypes;       // [RefShipmentPackageTypeV2::Package, ...]
    $result->deliveryTypes;
    $result->options;            // per option: isRequired, isSelectedByDefault, requires, excludes
    $result->physicalProperties; // the limits, such as the maximum weight
    $result->collo->max;
}
```

The request also takes a delivery type, a direction, a sender and a pickup location: `$request->deliveryType`, `$request->direction`, `$request->sender` and `$request->pickup`. The generated client checks the request before it goes out: a value that the API specification does not know, such as an unknown carrier, throws a `ValidationException`.

For input that is already an array, `CoreApiModels::toModel()` fills the request from an array with the same camelCase names, such as `['recipient' => ['countryCode' => 'NL'], 'carrier' => 'POSTNL']`.

The response is the generated `CapabilitiesResponsesCapabilitiesV2`, with one result per carrier contract. A package type, a delivery type and an option in one result belong together, so read the result of the carrier and contract you want to use. A carrier, package type or delivery type is an enum case, or the raw string for a value that the SDK does not know yet. `array_keys(CoreApiModels::toArray($result->options))` gives the API names of the options, such as `requiresSignature`.

If you already have a shipment model, `fromShipment($shipment)` builds the request from its recipient country and physical properties.

::: warning Known issue
`CapabilitiesService` has no API key argument of its own. `HttpCapabilitiesClient`, which sends the requests of the service, takes the API key as its first constructor argument. To pass an API key, give the service that client:

```php
use MyParcelNL\Sdk\Services\Capabilities\CapabilitiesService;
use MyParcelNL\Sdk\Services\CoreApi\HttpCapabilitiesClient;

$service = new CapabilitiesService(new HttpCapabilitiesClient('your-api-key'));
```

Without that client, the service reads the key from the `API_KEY`, `API_KEY_NL` or `API_KEY_BE` environment variable at the first request. Without a key, that request throws an `InvalidArgumentException`.
:::

The options of a capabilities request have other names than the options of a shipment. `ShipmentOptionMapper::v2PropertyFromName()` takes the name of a shipment option in `POST /shipments`, such as `signature` or `only_recipient`. It returns the property of `CapabilitiesPostCapabilitiesRequestV2Options` for that option, such as `requiresSignature` or `recipientOnlyDelivery`. It returns `null` for an option that a capabilities request cannot send, such as `tracked`, so your application can report it. This checks option names only. It does not check option values, and it does not tell you which options a carrier offers.

## Contract definitions

`CarrierContractDefinitionsService` returns, for each carrier, everything an account can use across all its contracts: the package types, delivery types, shipment options, transaction types and the maximum number of colli. It is the superset of the capabilities of the account, not a list of the contracts themselves. Use it to build carrier settings or to find out which carriers an account can use. Use `CapabilitiesService` when the answer depends on a destination, a package or a set of options.

```php
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Model\CapabilitiesPostContractDefinitionsRequestV2Carrier;
use MyParcelNL\Sdk\Services\Capabilities\CarrierContractDefinitionsService;

$service = new CarrierContractDefinitionsService('your-api-key');

$all    = $service->getContractDefinitions();
$inPost = $service->getContractDefinitions(CapabilitiesPostContractDefinitionsRequestV2Carrier::Inpost);
```

The API key is optional. Without one, the first request reads `API_KEY`, `API_KEY_NL` or `API_KEY_BE`.

The service returns the Jane models as they are. Read their public properties, such as `$definition->carrier` and `$definition->packageTypes`. A carrier, package type, delivery type or transaction type is an enum case, such as `RefCapabilitiesSharedCarrierV2::Postnl`, or the raw string for a value that the SDK does not know yet. Compare with the enum case, because `->value` fails on a raw string.

## Value mapping

The API writes one carrier, delivery type or package type in three ways. `ApiMapperService` converts between them:

| Kind of value | Where the API uses it | DHL For You |
| --- | --- | --- |
| Legacy name | The delivery options: `GET /delivery_options` | `dhlforyou` |
| ID | The shipments, such as `carrier` in `POST /shipments` | `9` |
| v2 name | The capabilities and the contract definitions, such as `carrier` in a capabilities request | `DHL_FOR_YOU` |

Each method names the value it returns and the value it takes: `idFromLegacyName()` takes a legacy name and returns the ID.

```php
use MyParcelNL\Sdk\Services\Mapping\ApiMapperService;

$mapper = ApiMapperService::forCarrier();

$mapper->idFromLegacyName('dhlforyou');  // 9
$mapper->v2NameFromId(9);               // 'DHL_FOR_YOU'
$mapper->legacyNameFromV2Name('DPD');   // 'dpd'
```

Use `forDeliveryType()` or `forPackageType()` for the other two. A conversion returns `null` when there is no mapping. `allRows()` returns the whole map for one category, and `allDomains()` returns all three. The rows are keyed by the case name of the generated enums, such as `DhlForYou`.

Shipment options have their own mapper, because an option has a name and no ID. `ShipmentOptionMapper` takes the name of an option in `POST /shipments` and returns the property of that option in the capabilities request model `CapabilitiesPostCapabilitiesRequestV2Options`:

```php
use MyParcelNL\Sdk\Services\Mapping\ShipmentOptionMapper;

$options = new ShipmentOptionMapper();

$options->v2PropertyFromName('signature');          // 'requiresSignature'
$options->v2PropertyFromName('only_recipient');     // 'recipientOnlyDelivery'
$options->v2PropertyFromName('requires_signature'); // 'requiresSignature'
$options->v2PropertyFromName('tracked');            // null
```

It also takes the name of the capabilities API, in camelCase or in snake_case, as the third line shows. It returns `null` for a name that it does not know, and for an option that a capabilities request cannot send.

## Handle errors

The shipment, label, track and trace, return, webhook, capabilities and contract definition services can fail in three ways. Each way has its own exception:

| What happened | Exception | What to do |
| --- | --- | --- |
| Your input does not match the API specification, for example a shipment without a recipient. | `ValidationException` | Correct the input. No request went out. `getViolationList()` gives each field and its problem. |
| The API answered with an error. | An exception that implements `ApiException` | Read the HTTP status and the message of the response. The second table shows what each status tells you. |
| The API did not answer, for example because of a timeout. | A Symfony `TransportExceptionInterface` | Send the request again later. |

Catch them in this order:

```php
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Exception\ApiException;
use MyParcelNL\Sdk\Client\Generated\Jane\CoreApi\Runtime\Normalizer\ValidationException;
use MyParcelNL\Sdk\Services\Shipment\ShipmentCreateService;
use Symfony\Contracts\HttpClient\Exception\TransportExceptionInterface;

try {
    $mapping = (new ShipmentCreateService('your-api-key'))->create([$shipment]);
} catch (ValidationException $exception) {
    // Your input is wrong. No request went out.
    foreach ($exception->getViolationList() as $violation) {
        $problems[] = $violation->getPropertyPath() . ': ' . $violation->getMessage();
    }
} catch (ApiException $exception) {
    // The API answered with an error.
    $response = $exception->getResponse();
    $status   = $response->getStatusCode();
    $body     = json_decode($response->getContent(false), true);
    $message  = $body['message'] ?? $body['detail'] ?? null;
} catch (TransportExceptionInterface $exception) {
    // The API did not answer. Send the request again later.
}
```

The message of an error is in `message`. An error in the `application/problem+json` format has it in `detail`, so read both, as the example does. `errors` lists the separate problems of the request.

The HTTP status tells you what to do:

| Status | What it tells you | What to do |
| --- | --- | --- |
| 401 | The API does not accept the API key. | Check the key: see [Check an API key](#check-an-api-key). |
| 422 | The API refuses the data of the request, for example a shipment that the carrier does not accept. | Show the message to the user. Send the request again with corrected data. |
| Another 4xx | The request cannot succeed as it is, for example a 404 for a shipment that does not exist. | Do not send the same request again. |
| 5xx | An error at MyParcel. | Send the request again later. |

Read the status with `getResponse()->getStatusCode()`, not with `getCode()`: `getCode()` is `0` for some of these exceptions.

After a timeout of `create()`, the shipments can exist in the API. Give each shipment a reference identifier, and look for it with `findByReferenceId()` before you create it again.

To handle one case separately, catch its exception before `ApiException`. The class name has the request and the status: `PostShipmentsUnprocessableEntityException` is a 422 for `POST /shipments`. A status without its own class has the class of its range: `PostShipmentsClientErrorException` for another 4xx, and `PostShipmentsServerErrorException` for a 5xx.

`ApiKeyService` has its own exception classes, in the namespace `MyParcelNL\Sdk\Client\Generated\Jane\IamApi\Exception`. For an API key that is not valid, `isValid()` returns `false` and `getPrincipal()` throws a `GetWhoamiUnauthorizedException`. For another error response, both methods throw an exception that implements the `ApiException` of that namespace. They throw a `TransportExceptionInterface` when the API does not answer.

## Advanced

### Send extra headers

`ShipmentApiFactory::make()` builds the generated client that the services send their requests with. Its fourth argument holds headers to send on every request, such as `x-dmp-*` API feature flags, and its fifth argument takes your own Symfony `HttpClientInterface`. Pass the client to a service as its second constructor argument:

```php
use MyParcelNL\Sdk\Services\CoreApi\ShipmentApiFactory;
use MyParcelNL\Sdk\Services\Shipment\ShipmentCreateService;

$api = ShipmentApiFactory::make('your-api-key', null, null, ['x-dmp-example' => 'true']);

$service = new ShipmentCreateService('your-api-key', $api);
```

The second and third arguments of `make()` override the API host and the user agent. With a client, a service does not use its own API key and host arguments.

This works for every service that takes the client: creating, finding and deleting shipments, track and trace, labels, direct print, returns, webhooks and contract definitions. For capabilities, pass the client to `HttpCapabilitiesClient`: `new CapabilitiesService(new HttpCapabilitiesClient(null, $api))`.

A client that you pass keeps its own User-Agent: `setUserAgent()` and `setUserAgentForProposition()` on the service do not change it. Give that client its User-Agent as the third argument of `make()`. Without a client, a service sends its own User-Agent, with the value at the first request, so call `setUserAgentForProposition()` before the first request. `ShipmentCreateService` and `ShipmentPrintService` also send the User-Agent of the service as `user_agent` in the request body, with every client.

### Test your integration

Most services take the Jane client as their second constructor argument. In your own tests, build that client with a Symfony `MockHttpClient` as the fifth argument of `ShipmentApiFactory::make()`, so no test reaches the real API and the mock sees the request that goes out. For `ApiKeyService`, build the client with `IamApiFactory::make()`, which takes the same arguments.

| Class | Constructor arguments after the API key |
| --- | --- |
| `ShipmentCreateService`, `ShipmentQueryService`, `ShipmentDeleteService`, `ShipmentTrackTraceService`, `ShipmentLabelsService`, `ShipmentPrintService`, `ReturnShipmentService`, `WebhookService`, `CarrierContractDefinitionsService`, `HttpCapabilitiesClient` | Jane `Client`, host |
| `ApiKeyService` | the Jane IAM `Client`, host |

`CapabilitiesService` takes a `CapabilitiesClientInterface` as its only argument. `HttpCapabilitiesClient` implements that interface.

## Upgrading from v11

v12 needs PHP 8.3 or later, up from 7.4 in v11, and has some breaking changes of its own. [Upgrading to v12 ↗](https://github.com/myparcelnl/sdk/blob/beta/UPGRADE.md) in the SDK repository lists every change. The [PHP SDK v11](php-sdk-v11.md) page documents v11.

## MyParcel Connect

### When to use Connect

Connect is for an integration you publish and other people install: a plugin, an app, or a hosted
service that any merchant connects to their own MyParcel account. Each merchant authorises it
themselves in their own browser, and each shop ends up with its own credentials, so you never ask a
merchant for an API key and you hold no secret that belongs to them.

It is not for a one-to-one integration against a shop you run yourself. There, a shop API key from
your own MyParcel backoffice does the same work with far fewer moving parts: no route to publish, no
storage to write, and no token to refresh. Reach for Connect when you do not know, at the time you
write the code, whose shop it will run against.

Connect authenticates the e-commerce services: the order push in this section, and the product push.
Every other service on this page still authenticates with an API key, and you cannot use Connect
for those yet.

### Connect requirements

The shop's MyParcel account must have order management, which is order v2. `GET /whoami` reports it
as `ORDER_MANAGEMENT` in its `features` array, and the SDK exposes that call as
`ApiKeyService::getPrincipal()`: `$principal->features ?? []` then holds the enum case
`Feature::OrderManagement`. An account without it authorises at MyParcel and is then refused,
so the callback returns `access_denied` rather than a token. `LEGACY_ORDER_MANAGEMENT` is a
different feature and does not count.

Connect needs `ext-openssl`. It is a Composer suggestion rather than a requirement, because only Connect needs it. Call `ConnectService::isSupported()` before you offer the feature, so a settings screen can say why it is unavailable instead of showing a button that throws.

Connect came in v11 and replaces nothing, so you can adopt it without migrating the rest.

### How connecting a shop works

Connect is OAuth 2.0 with proof of possession. Three things follow from that, and they are all you need to know to use it:

- **The merchant authorises the shop in a browser.** You send them to MyParcel, they log in there, and MyParcel sends them back to a callback URL on the shop. You never see or store their password, and there is no API key to copy.
- **The shop gets its own key pair.** The SDK makes it on the first call and signs every request with it, so a stolen access token cannot be used without the key.
- **The access token is short-lived.** The SDK refreshes it for you when it is close to expiry, including in cron jobs and webhook handlers.

### What you provide

You provide two things:

**A `ConnectConfig`**, holding the platform you integrate and a key that encrypts what you store:

```php
use MyParcelNL\Sdk\Model\Connect\ConnectConfig;

$config = new ConnectConfig($platform, $encryptionKey);
```

- `$platform` picks the e-commerce service the SDK calls. [`ConnectPlatform::getAllowableEnumValues()` ↗](https://github.com/myparcelnl/sdk/blob/beta/src/Model/Connect/ConnectPlatform.php) returns the values it accepts.
- `$encryptionKey` encrypts the private key and the access token before the SDK hands them to your storage. Keep it out of the database, for example in an environment variable or a secret manager. A key stored next to the data it protects protects nothing.

Each `with` method returns a copy, so a config can be shared:

```php
$config = $config
    ->withExpiryLeewaySeconds(30)             // how early to refresh the token
    ->withScopes([/* see ConnectScope */]);   // narrow the permissions you ask for
```

**A storage class**, implementing [`ConnectStorageInterface` ↗](https://github.com/myparcelnl/sdk/blob/beta/src/Services/Connect/ConnectStorageInterface.php). The SDK keeps no state of its own: it calls your storage to read and write the shop's connection.

You implement all seven of its methods, a load and a save for each of three records plus a `clear()`.
Each one is close to a single line, because every record has a `toArray()` and a static
`fromArray()`: your side of it is deciding where the array goes and reading it back. Use whatever
your application already keeps settings in, such as a database table or your platform's own settings
store. [`FileConnectStorage` ↗](https://github.com/myparcelnl/sdk/blob/beta/dev/connect-poc/FileConnectStorage.php)
implements every method, so you can read the shape in one file. Read it as an example and not as a
pattern to copy: it keeps the records in a JSON file, its writes take no lock, and two requests at
the same time lose one of them.

The three records do not last equally long, and [the interface ↗](https://github.com/myparcelnl/sdk/blob/beta/src/Services/Connect/ConnectStorageInterface.php) documents where each one belongs:

| Record | Keep it | If you lose it |
| --- | --- | --- |
| Installation | As long as the shop exists | The shop becomes a new shop to MyParcel and the merchant reconnects |
| Token | Until the shop disconnects | One refresh |
| Nonces | About an hour | One extra round trip |

::: warning Keep the storage private
Treat these records the way you treat any other credential store. The SDK encrypts the private key
and the access token before they reach you. On its own, a leaked record hands over no usable token.
But the encryption is only as strong as the key you keep elsewhere. The rest of each record, the
connection ID, the token's scope and expiry, and the nonces, is stored as is.

Keep the records where your web server cannot serve them, keep them out of logs, and treat a backup
of them as a backup of a credential. If the storage and the encryption key leak together, the holder
has the shop's identity at MyParcel. There is no revoke endpoint to call: `uninstall()` followed by
a fresh connect gives the shop a new key pair, and the old access token stays valid until it
expires.
:::

No method takes a shop identifier, so one storage instance holds one shop's connection. In a plugin
that is what you want, because the plugin already runs inside one shop. If you serve several shops
from one application, build a storage and a `ConnectService` per shop and let your storage scope its
reads and writes to that shop.

### Connect a shop

Build the service, then give your app two routes.

```php
use MyParcelNL\Sdk\Services\Connect\ConnectService;

$connect = new ConnectService($config, $storage);
```

To set a proxy, a CA bundle or a timeout of your own, pass a Symfony `HttpClientInterface` as the third argument.

**Your own route** starts the flow. `start()` returns a URL, and you send the browser to it:

```php
header('Location: ' . $connect->start($shopName, $shopUrl));
```

- `$shopName` is what the merchant sees at MyParcel, 1 to 64 characters.
- `$shopUrl` is the shop's own HTTPS base URL, with no query and no fragment. Take it from configuration your application owns. Never build it from the request, because it is where MyParcel delivers a one-time code.
- Pass your plugin version as a third argument if you have one.

It must be a top-level browser navigation. MyParcel sets a cookie that its own callback checks, and an iframe or a server-side fetch loses it.

::: warning Authorise both routes
Put the flow behind your platform's own administrator check, the way you would any other shop setting. Anyone who reaches an unprotected start route can connect the shop to their own MyParcel account.
:::

**A route on `ConnectService::CALLBACK_PATH`** finishes it. MyParcel builds the return URL as your shop URL plus that path, so the path is not yours to choose. Pass the whole query and store the result:

```php
// $query holds the callback's query parameters, read from your framework's request object.
$state = $connect->handleCallback($query);
```

`handleCallback()` checks the callback against the flow it started, trades its code for an access token, and stores everything through your storage. After it returns, the shop is connected. You do not need a `state` parameter or a CSRF token of your own: the SDK issues and verifies a single-use nonce for that.

Hand the values over unchanged. The SDK treats them as untrusted. It compares the nonce in constant
time before it reads anything else. It ignores a parameter that is not a string. It refuses a
callback whose nonce it did not issue, has already used, or has expired. Filtering or escaping the
values first can only break that comparison.

### Manage the connection

Every call in this section is on the `ConnectService` you built above:

| `ConnectService` method | Use it for |
| --- | --- |
| `isConnected()` | Whether this shop has a usable connection. Answered from storage. |
| `getAccessToken()` | A token that is valid now. Refreshes when needed. |
| `refresh()` | Force a new token. Signed calls already do this for you. |
| `disconnect()` | Drop the token, keep the key pair, so connecting again restores the same connection. |
| `uninstall()` | Delete everything, including the key pair. For plugin removal. |

`disconnect()` removes the shop's own copy of the token.

Keep the connection ID from the installation record. MyParcel puts it on requests it sends you, and there is no way to read it back without reconnecting.

### Errors

Everything the SDK refuses, and everything MyParcel refuses, arrives as `MyParcelNL\Sdk\Exception\ConnectException`:

```php
use MyParcelNL\Sdk\Exception\ConnectException;

try {
    $connect->handleCallback($query);
} catch (ConnectException $exception) {
    $exception->getMessage();         // what went wrong
    $exception->getErrorCode();       // the error code MyParcel sent, when it sent one
    $exception->getStatusCode();      // the HTTP status, when there was one
    $exception->getResponseBody();    // the parsed response body
}
```

A merchant who cancels the login also triggers this exception, because MyParcel reports the
cancellation in the callback query. Its error code is `access_denied`, which also covers an account
without order management, so check the account's features before you tell the merchant they
cancelled.

### Push orders

`EcommerceApiFactory::make()` returns the generated e-commerce client for a connected shop. The client signs every secured call. Do not build the client yourself: a client that you build sends its calls without a signature, and MyParcel answers 401.

```php
use MyParcelNL\Sdk\Client\Generated\Jane\EcommerceApi\Model\Order;
use MyParcelNL\Sdk\Client\Generated\Jane\EcommerceApi\Model\OrderStatus;
use MyParcelNL\Sdk\Services\Ecommerce\EcommerceApiFactory;

$order            = new Order();
$order->orderedAt = new DateTimeImmutable('now');
$order->sourceId  = 'ORDER-2026-01042';
$order->status    = OrderStatus::Open;

$api      = EcommerceApiFactory::make($connect);
$response = $api->postWebhookOrder(requestBody: [$order]);
```

`orderedAt`, `sourceId` and `status` are required. The status is `OrderStatus::Open` or `OrderStatus::Canceled`. For an order without one of them, the client throws a `ValidationException` and sends nothing. Send the ID that the order has in your shop as `sourceId`, so that you can recognize the order later.

The SDK reads the stored token, refreshes it when it is close to expiry, and signs the request. When MyParcel answers 401, the SDK refreshes the token and sends the request one more time. You do not need to do anything else to authenticate the call.

To set a timeout or a proxy of your own, pass a Symfony `HttpClientInterface` as the fourth argument of `make()`.

You can send up to 50 orders in one request. The client sends the orders as a JSON list, whatever the keys of the array. For an empty array, it sends the request without a body. The client does not check how many orders the array holds.

#### Add the order lines

Put the order lines of the order in `lines` before you push the order. An order line needs a `sourceId`, a product with a `name` and a `sourceId`, and a `quantity`. The price is optional.

```php
use MyParcelNL\Sdk\Client\Generated\Jane\EcommerceApi\Model\Money;
use MyParcelNL\Sdk\Client\Generated\Jane\EcommerceApi\Model\OrderLine;
use MyParcelNL\Sdk\Client\Generated\Jane\EcommerceApi\Model\OrderLineProduct;

$product           = new OrderLineProduct();
$product->name     = 'Blue T-shirt';
$product->sourceId = 'PRODUCT-311';

$price           = new Money();
$price->currency = 'EUR';
$price->micros   = 24950000;   // EUR 24.95

$line           = new OrderLine();
$line->sourceId = 'LINE-5001';
$line->product  = $product;
$line->quantity = 2;
$line->price    = $price;

$order->lines = [$line];
```

Send the ID that the order line has in your shop as `sourceId` of the line. MyParcel names the line by this ID in a command, see [Order shipments](#order-shipments). A price is a `Money` model. It holds the amount in whole micros, so one euro is 1,000,000.

#### Read the result of each order

MyParcel processes an order push asynchronously. MyParcel does not answer with an HTTP error when it does not accept one or all of the orders. The answer has one item for each order that you sent. An accepted item means that the order is in the queue of MyParcel. Every other item is a problem that says what is wrong with that order.

An order does not show in the Backoffice until MyParcel has processed it. MyParcel reports the shipments of the order to you with a command, see [Receiving commands](#receiving-commands).

```php
use MyParcelNL\Sdk\Services\Ecommerce\PushResultReader;

foreach ((new PushResultReader())->read($response) as $result) {
    if ($result->isAccepted()) {
        continue;
    }

    $problem = $result->getProblem();
    // $problem->title is a short summary, and $problem->detail says what is wrong with this order.

    foreach ($problem->errors ?? [] as $error) {
        // $error->pointer is a JSON pointer into the request, such as /body/1 for the second order.
        // $error->detail says what is wrong.
    }
}
```

`PushResultReader::read()` returns one `PushResult` for each item of the answer:

| Method | What it returns |
|--------|-----------------|
| `isAccepted()` | `true` when MyParcel accepted the order |
| `getProblem()` | The generated model of the problem: `ProblemDetailsClient`, `ProblemDetailsInvalidRequestSyntax` or `ProblemDetailsInternalServerError` from `MyParcelNL\Sdk\Client\Generated\Jane\EcommerceApi\Model`. Each has `title` and `detail`. The first two also have `errors`, one for each field that is wrong. `null` for an accepted order |

An accepted item carries no order ID. You have no identifier of MyParcel to link to, which is why `sourceId` matters.

#### Update an order

To update an order, push it again with the same `sourceId`. For example, when the merchant cancels the order in the shop:

```php
$order->status = OrderStatus::Canceled;

$response = $api->postWebhookOrder(requestBody: [$order]);
```

MyParcel accepts the update, but does not act on it yet.

#### When a push fails

The client checks an order against the API specification before it sends the order. For an order that does not match, the client throws a `ValidationException`, and no request goes out:

```php
use MyParcelNL\Sdk\Client\Generated\Jane\EcommerceApi\Runtime\Normalizer\ValidationException;

try {
    $response = $api->postWebhookOrder(requestBody: [$order]);
} catch (ValidationException $exception) {
    foreach ($exception->getViolationList() as $violation) {
        // $violation->getPropertyPath() names the field, such as [status].
        // $violation->getMessage() says what is wrong.
    }
}
```

A push can also fail in these ways:

| What happened | What the SDK throws |
|---------------|---------------------|
| The shop is not connected, or MyParcel no longer has the connection. | A `ConnectException`. See [Errors](#errors). |
| The order cannot be encoded as JSON, such as a text with invalid UTF-8. | A Symfony `NotEncodableValueException` or the `ValidationException`. No request goes out. |
| MyParcel answered with an error for the whole request. | An exception that implements `MyParcelNL\Sdk\Client\Generated\Jane\EcommerceApi\Exception\ApiException`, such as `PostWebhookOrderBadRequestException` for a 400. |
| The request did not reach MyParcel, or it timed out. | A Symfony `TransportExceptionInterface`. |

### Receiving commands

MyParcel sends commands to your plugin, for example when order lines of an order are shipped. Each
command is a signed `POST` request to one URL in your plugin: the command endpoint. Your plugin
checks the request, stores the command, replies, and then does the work.

Once a shop receives commands, stop listening to the shipment webhooks and events of the Shipment API
for that shop. The commands carry the same information, and handling both ships every order twice.

#### Give MyParcel your command endpoint

Pass the URL as `commandEndpoint` when you start the connect flow:

```php
header('Location: ' . $connect->start(
    shopName: $shopName,
    shopUrl: $shopUrl,
    version: '1.2.3',
    commandEndpoint: 'https://shop.example.com/myparcel/commands',
));
```

- The URL must be https, at most 250 characters, and without a fragment. A query string is allowed,
  for example `https://shop.example.com/?route=myparcel/commands`.
- It must be canonical: a lowercase host, no default port (`:443`), a path that starts with `/`, and
  no user name or password. `start()` throws a `ConnectException` for a URL that breaks one of these
  rules.
- Without a command endpoint, the shop gets no commands.

MyParcel takes the URL when the connect flow completes. The SDK then stores it with the
installation, and `$connect->getCommandEndpoint()` returns it from storage. A reconnect replaces it,
also with `null` when you leave it out. `disconnect()` removes it. `$connect->getConnectionId()`
returns the connection ID the same way; every command carries it.

#### The request MyParcel sends

Your plugin listens on the command endpoint you passed to `start()`. MyParcel sends each command to
that URL as an incoming request:

| Part              | Value                                                                                                                                                                                                                                                                         |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Method            | `POST`                                                                                                                                                                                                                                                                        |
| URL               | The `commandEndpoint` you passed to `start()`. All commands come in on this one URL.                                                                                                                                                                                          |
| `Content-Type`    | `application/json`                                                                                                                                                                                                                                                            |
| `Content-Digest`  | `sha-256=:…:`, the base64 SHA-256 of the raw body bytes ([RFC 9530](https://www.rfc-editor.org/rfc/rfc9530))                                                                                                                                                                  |
| `Signature-Input` | One member with the label `myparcel`: the covered components `("@method" "@target-uri" "content-type" "content-digest")` and the parameters `created`, `expires` (`created` + 60), `keyid` and `alg="ecdsa-p256-sha256"` ([RFC 9421](https://www.rfc-editor.org/rfc/rfc9421)) |
| `Signature`       | `myparcel=:…:`, the base64 ECDSA P-256 SHA-256 signature, 64 bytes `r‖s`                                                                                                                                                                                                      |
| Body              | UTF-8 JSON: the command fields, plus `commandId`, `connectionId` and `type`                                                                                                                                                                                                   |
| Timeout           | MyParcel waits 10 seconds for your reply                                                                                                                                                                                                                                      |
| Redirects         | MyParcel does not follow redirects                                                                                                                                                                                                                                            |

Every command body has three fields:

- `type` names the command, for example `ORDER_SHIPMENTS`. Use it to pick the handler.
- `connectionId` is the connection between the shop and MyParcel. It must equal the connection ID
  you stored when the shop connected. A reconnect gives a new one.
- `commandId` identifies one command. MyParcel sends the same value each time it sends that command
  again. Do not parse it.

Use only the body for business data. The signature covers the body, through `Content-Digest`, but not
the other headers or the query string.

#### Check every request

Before you act on a request, prove that it comes from MyParcel and is meant for this shop.
`CommandRequestVerifier` runs the checks for you:

```php
use MyParcelNL\Sdk\Exception\CommandCheckUnavailableException;
use MyParcelNL\Sdk\Exception\UnauthorizedCommandException;
use MyParcelNL\Sdk\Services\Ecommerce\CommandRequestVerifier;

$rawBody  = file_get_contents('php://input');
$verifier = new CommandRequestVerifier($connect, $jwksStorage);

try {
    $verifier->verify($_SERVER['REQUEST_METHOD'], getallheaders(), $rawBody);
} catch (UnauthorizedCommandException $exception) {
    return 401;   // A check failed. MyParcel drops the command.
} catch (CommandCheckUnavailableException $exception) {
    return 503;   // The key set could not be fetched. MyParcel sends the command again.
}
```

- `$connect` is your `ConnectService`. The verifier reads the stored command endpoint and connection
  ID from it, and the Connect host the key set comes from.
- `$jwksStorage` is a class you write, see [Store the key set](#store-the-key-set).
- `verify()` takes the method, the headers and the raw body. Pass the headers as your framework
  gives them: names in any casing, and a header that arrived more than once as a list. Pass the body
  bytes exactly as received. The digest is over those bytes, so a decoded and re-encoded body fails
  the check.
- `verify()` returns when every check passed, and throws when one did not. Never put the exception
  message in the response: it names the failed check, for your own log.

##### What the verifier checks

The signature follows these standards:

- [RFC 9421 HTTP Message Signatures ↗](https://www.rfc-editor.org/rfc/rfc9421) for `Signature-Input`
  and `Signature`, with ECDSA P-256 SHA-256.
- [RFC 9530 Digest Fields ↗](https://www.rfc-editor.org/rfc/rfc9530) for `Content-Digest`.
- [RFC 8941 Structured Field Values ↗](https://www.rfc-editor.org/rfc/rfc8941) for the syntax of
  all three headers.
- [RFC 7517 JSON Web Key ↗](https://www.rfc-editor.org/rfc/rfc7517) for the key set that holds the
  public key, at `/.well-known/jwks.json` on the Connect host.

The verifier runs these checks, in this order. The cheap ones come first, so a request that is not
even shaped like a command costs no network call:

1. `Signature-Input` and `Signature` are RFC 8941 dictionaries with exactly one member each, labelled
   `myparcel`. Header lines that arrived more than once are joined with a comma first.
2. The covered components are exactly `("@method" "@target-uri" "content-type" "content-digest")`,
   in this order, without parameters.
3. `alg` is `ecdsa-p256-sha256`. `created` and `expires` are integers, `keyid` is a string.
4. Time: `created` is within 60 seconds of the clock, in both directions. `expires` is in the
   future. `expires - created` is at most 60. There is no extra tolerance.
5. `Content-Digest` has exactly one member, `sha-256`, equal to the SHA-256 of the raw body.
6. `keyid` is the `kid` of a key in MyParcel's key set with `kty: EC`, `crv: P-256` and
   `alg: ES256`. The key set comes from `/.well-known/jwks.json` on the Connect host, never from a
   URL in the request.
7. The signature verifies over the signature base. `@target-uri` is your stored command endpoint,
   `$connect->getCommandEndpoint()`, not a URL rebuilt from the request.
8. The body is a JSON object, and its `connectionId` equals `$connect->getConnectionId()`.

A failed check throws `UnauthorizedCommandException`. The SDK throws
`CommandCheckUnavailableException` instead when it cannot finish a check because the key set could
not be fetched, so you reply `503` and MyParcel tries again. A `401` there would drop the command
for good.

The verifier proves who sent the request, not that it is new. MyParcel resends a command after a
timeout, and a captured request stays valid for up to 60 seconds. Dropping duplicates is your job:
see [Store the command, then reply](#store-the-command-then-reply).

##### Store the key set

MyParcel signs with a private key and publishes the public half in a key set. The verifier keeps
that set in a storage class you write, implementing
[`JwksStorageInterface` ↗](https://github.com/myparcelnl/sdk/blob/beta/src/Services/Connect/JwksStorageInterface.php).
It has two methods, a load and a save for one record, `JwksCache`. Like the Connect records it has a
`toArray()` and a static `fromArray()`, so each method is close to one line:

```php
use MyParcelNL\Sdk\Model\Connect\JwksCache;
use MyParcelNL\Sdk\Services\Connect\JwksStorageInterface;

final class TransientJwksStorage implements JwksStorageInterface
{
    public function loadJwks(): ?JwksCache
    {
        $raw = get_transient('myparcel_jwks');

        return $raw ? JwksCache::fromArray(json_decode($raw, true)) : null;
    }

    public function saveJwks(JwksCache $jwks): void
    {
        set_transient('myparcel_jwks', json_encode($jwks->toArray()), HOUR_IN_SECONDS);
    }
}
```

Nothing in the record is a secret, and it is safe to lose: the next command fetches the set again.
The SDK applies these rules, so you do not have to:

- A stored set is used for at most one hour. After that, the next command fetches it again.
- A `keyid` that is not in the stored set makes the SDK fetch the set again, at most once a minute.
  A `keyid` that is still unknown after that is a failed check.
- A fetch that fails, or answers without a usable key, is not stored, and the request gets a `503`.

#### Read the command

After `verify()` returns, `CommandReader` turns the body into the model for its type:

```php
use MyParcelNL\Sdk\Client\Generated\Jane\EcommerceApi\Model\OrderShipmentsCommand;
use MyParcelNL\Sdk\Exception\InvalidCommandException;
use MyParcelNL\Sdk\Exception\UnknownCommandException;
use MyParcelNL\Sdk\Services\Ecommerce\CommandReader;

try {
    $command = (new CommandReader())->read($rawBody);
} catch (UnknownCommandException $exception) {
    // A type this SDK version does not know. $exception->getType() names it.
    return 404;
} catch (InvalidCommandException $exception) {
    return 400;
}

if (!$command instanceof OrderShipmentsCommand) {
    // A type the SDK knows, but your plugin does not handle.
    return 404;
}
```

`read()` takes the raw body exactly as you received it. It does not check the signature or the
connection ID: that is what `verify()` did.

All four exceptions implement `CommandResponseInterface`, whose `getStatusCode()` returns the status
to reply with: `401` for `UnauthorizedCommandException`, `503` for `CommandCheckUnavailableException`,
`404` for `UnknownCommandException` and `400` for `InvalidCommandException`. One catch block then
replies for all of them, as the example below does.

An enum value that the SDK does not know yet stays the raw string. For example, `$command->order->status`
is an `OrderShipmentsOrderStatus` for a known status, and a string for a status that MyParcel adds
later. Handle both, so a new value does not stop your plugin.

#### Store the command, then reply

MyParcel sends each command at least once, and sometimes more than once. A resend has a new signature
and a new `created`, but the same `commandId`.

- **Drop duplicates.** Store each `connectionId` and `commandId` pair for at least 14 days, in one
  atomic insert-if-absent. If the pair is already stored, reply `202` and do nothing else.
- **Store the pair and the command in one transaction.** If you cannot store the command, roll back
  the pair and reply `503`. A pair without its command loses the command, because the resend then
  looks like a duplicate.
- **Reply first, work later.** Store the command and reply `202` within the 10 seconds. Do the work,
  for example an order status change that sends an email, after the reply.

For example, with a table in your own storage that has the `connectionId` and `commandId` pair as its
key, and the raw body in the same row. Your controller then reads, stores and replies:

```php
use MyParcelNL\Sdk\Client\Generated\Jane\EcommerceApi\Model\OrderShipmentsCommand;
use MyParcelNL\Sdk\Exception\CommandResponseInterface;
use MyParcelNL\Sdk\Services\Ecommerce\CommandReader;
use MyParcelNL\Sdk\Services\Ecommerce\CommandRequestVerifier;

function receiveCommand(string $method, array $headers, string $rawBody): int
{
    try {
        (new CommandRequestVerifier($connect, $jwksStorage))->verify($method, $headers, $rawBody);
        $command = (new CommandReader())->read($rawBody);
    } catch (CommandResponseInterface $exception) {
        return $exception->getStatusCode();   // 401, 503, 404 or 400. Log the message, never send it.
    }

    if (!$command instanceof OrderShipmentsCommand) {
        return 404;   // Your plugin does not handle this type.
    }

    try {
        // Store the row only if the pair is new. A duplicate changes nothing.
        $commands->insertIfNew($command->connectionId, $command->commandId, $rawBody);
    } catch (YourStorageException $exception) {
        return 503;   // MyParcel sends the command again later.
    }

    return 202;       // Also for a duplicate.
}
```

A scheduled job does the work later, and removes old rows:

```php
foreach ($commands->unprocessed() as $row) {
    $command = (new CommandReader())->read($row->body);

    // Mark the lines in $command->shipment->orderLines as shipped,
    // on the order with ID $command->order->sourceId.

    $commands->markProcessed($row);
}

$commands->deleteProcessedOlderThan('14 days');
```

#### Replies

MyParcel ignores the response body. It sends a command again only after a timeout, a network error,
`408`, `429` or a `5xx`. For every other status it drops the command for good.

| Status                                | Use it when                                                                    | MyParcel                      |
| ------------------------------------- | ------------------------------------------------------------------------------ | ----------------------------- |
| `202` (or another `2xx`)              | You stored the command, or it is a duplicate                                   | Done                          |
| `401`                                 | `verify()` threw `UnauthorizedCommandException`                                | Logs it and drops the command |
| `404`                                 | `read()` threw `UnknownCommandException`, your plugin does not handle the type, or the order is unknown | Logs it and drops the command |
| `400`                                 | `read()` threw `InvalidCommandException`                                       | Logs it and drops the command |
| Another `4xx`, such as `409` or `422` | Your plugin refuses the command                                                | Logs it and drops the command |
| `408`, `429`                          | Your plugin is busy                                                            | Sends it again later          |
| `503` (or another `5xx`)              | `verify()` threw `CommandCheckUnavailableException`, or your own storage failed | Sends it again later          |
| `3xx`                                 | Do not use                                                                     | Drops the command             |

Reply `5xx`, not `401`, when your plugin cannot finish a check because of its own failure. The SDK
makes that split for you with the two exceptions. A `401` drops the command for good.

Do not log the `Signature` header, and check that the request logging of your framework does not
write request headers.

#### Order shipments

MyParcel sends `ORDER_SHIPMENTS` when order lines of an order are shipped. One command holds one
shipment.

```json
{
  "type": "ORDER_SHIPMENTS",
  "order": { "sourceId": "1001", "status": "PARTIALLY_SHIPPED" },
  "shipment": {
    "shipmentId": "154873263",
    "orderLines": [{ "sourceId": "5001", "quantity": 2 }]
  },
  "commandId": "6f1c2d3e-4a5b-4c6d-8e7f-0a1b2c3d4e5f",
  "connectionId": "9c9e0d2c-2c0a-4bfa-97cf-8a4f42a0f001"
}
```

| Field                            | Model property                                 | Meaning                                                                              |
| -------------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------ |
| `order.sourceId`                 | `$command->order->sourceId`                    | The order ID in your shop                                                            |
| `order.status`                   | `$command->order->status`                      | An `OrderShipmentsOrderStatus`, or the raw string for a status the SDK does not know |
| `shipment.shipmentId`            | `$command->shipment->shipmentId`               | The shipment ID of the Shipment API, as a string                                     |
| `shipment.orderLines[].sourceId` | `$command->shipment->orderLines[$i]->sourceId` | The order line ID in your shop                                                       |
| `shipment.orderLines[].quantity` | `$command->shipment->orderLines[$i]->quantity` | The shipped quantity of that line                                                    |

Create one shipment in your shop with these order lines and quantities. If your shop cannot ship
separate order lines, mark the order as shipped.

The command does not hold the shipment details, such as the carrier or the barcode. To get them,
call `GET /shipments/{ids}` of the [Shipment API](../api/myparcel.md) with the `shipmentId`. That call needs an API
key: see [Authentication](#authentication).

A plugin that does not handle `ORDER_SHIPMENTS` replies `404`.

### A working example

[`dev/connect-poc` ↗](https://github.com/myparcelnl/sdk/tree/beta/dev/connect-poc) in the SDK repository is a page that runs this whole flow: it connects a shop, refreshes and drops the token, and pushes an order you can edit. Its `index.php` puts every call above in the order they happen. It ships with the source and not with the package, so `composer require` does not pull it in.

Its default setup uses MyParcel's own development infrastructure. Outside MyParcel, follow [Without traefik ↗](https://github.com/myparcelnl/sdk/tree/beta/dev/connect-poc#without-traefik) in its README: run the page with PHP's built-in server and give it an HTTPS URL that reaches your machine, such as one from ngrok or Cloudflare Tunnel.
