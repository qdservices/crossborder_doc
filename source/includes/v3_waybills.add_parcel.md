## Create and add a Parcel to a Waybill

```shell
curl "https://crossborder.omniship.eu/api/v3/waybills/4dcdea18-afb4-4c38-8541-9b83056a5667/parcels"
  -X POST
  -H "Authorization: Bearer FkihCtzyXWvutSRUaaEupN8hvABcDefgHI6lJKvv"
  -H "Content-Type: application/json"
  -d '{
	"transactionType": "B2C",
	"finalMileTrackingNumber": "1Z1V510W6898496192",
	"bigBagBarcode": "DE202301009-001",
	"sellerDetails": {
		"name": "Shenzhen Duhua technology Co., LTD",
		"street": "Room 402, Building 2, Building B, No. 23 Wanli Road, Henggang Street",
		"zipcode": "51800",
		"city": "Shenzen",
		"countryCode": "CN",
		"iossNumber": "1ZoTwmSCWm/iQY3utehUVQ=="
	},
	"buyerDetails": {
		"name": "juan luis garcia azpitarte",
		"street": "pol. ind. calle tinajuela 39 18657 niguelas Granada Spain",
		"zipcode": "18657",
		"city": "Niguelas",
		"countryCode": "ES"
	},
	"packageWeight": 23.5,
	"items": [{
		"hsCode": "950691",
		"description": "DUMBBELL SET",
		"quantity": 4,
		"weight": 22.95,
		"invoiceCurrency": "EUR",
		"invoiceAmount": 119.99,
		"freightValue": 3.30,
		"productPids": [
			{ "sku": "DB-SET-4X5", "manufacturerProductId": "MPN-4471", "standardProductId": "8712345678906" },
			{ "sku": "DB-RACK-1", "manufacturerProductId": "MPN-4480", "standardProductId": null }
		]
	}],
	"shippingMethod": "DPD145"
  }'
```

> The above command returns JSON structured like this:

```
HTTP/1.1 201 Created
Content-Type:application/json;charset=UTF-8
```

```json
{
  "data": {
    "id": "711277a6-239b-4992-ab4a-cac276a27e21",
    "state": "pre_upload",
    "waybillId": "1cb3480a-86d3-44f2-a36d-f082e501fd37",
    "waybillNumber": "112-60318215",
    "finalMileTrackingNumber": "1Z1V510W6898496192",
    "bigBagBarcode": "DE202301009-001",
    "shippingMethod": "DPD145",
    "transactionType": "B2C",
    "invoiceNumber": null,
    "sellerDetails": {
      "name": "Shenzhen Duhua technology Co., LTD",
      "street": "Room 402, Building 2, Building B, No. 23 Wanli Road, Henggang Street",
      "zipcode": "51800",
      "city": "Shenzen",
      "countryCode": "CN"
    },
    "buyerDetails": {
      "name": "juan luis garcia azpitarte",
      "street": "pol. ind. calle tinajuela 39 18657 niguelas Granada Spain",
      "zipcode": "18657",
      "city": "Niguelas",
      "countryCode": "ES"
    },
    "packageWeight": null,
    "items": [
      {
        "hsCode": "950691",
        "description": "DUMBBELL SET",
        "quantity": "4",
        "weight": 22.95,
        "invoiceCurrency": "EUR",
        "invoiceAmount": "119.99",
        "freightValue": "3.30",
        "productPids": [
          { "sku": "DB-SET-4X5", "manufacturerProductId": "MPN-4471", "standardProductId": "8712345678906" },
          { "sku": "DB-RACK-1", "manufacturerProductId": "MPN-4480", "standardProductId": null }
        ]
      }
    ]
  }
}
```

This endpoint creates a new Parcel and adds it to the given Waybill pre alert in the <span style="font-weight: bold">ALL<span style="color: #d83636;">IN</span>E</span> cross border system. Each item becomes one declaration line.

Sending a parcel again with the same `finalMileTrackingNumber` and `bigBagBarcode` replaces it: its items are overwritten in order, and items left out are removed. The response `packageWeight` stays `null` until the waybill is confirmed.

### HTTP Request

<span class="http-verb post">POST</span> `/api/v3/waybills/<ID>/parcels`

### URL Parameters

| Parameter | Description                                                                                                                                                                                                   |
|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ID        | The ID of the <span class="object">Waybill</span> for which a <span class="object">Parcel</span> needs added. The ID was given at creation of the waybill and was either generated or is the given reference. |

### Arguments

| Attribute               | Type                             | Description |
|-------------------------|----------------------------------|-------------|
| transactionType         | <span class="type">string</span> | <span class="required">required</span> Type of transaction. Valid values are `B2C` and `H2C` (high value e-commerce: above €150, or goods that are not accepted in a low value declaration, see [Goods under the EU Deforestation Regulation](#goods-under-the-eu-deforestation-regulation-eudr)). |
| invoiceNumber           | <span class="type">string</span> | <span class="optional">optional</span> Invoice number of the parcel, max 70 characters. <span class="required_if">Required if</span> `transactionType` is `H2C` and the parcel is worth more than €150 or holds goods that are not accepted in a low value declaration, and for a `B2C` parcel with an item declared under the EUDR. |
| finalMileTrackingNumber | <span class="type">string</span> | <span class="required">required</span> Tracking number of the final mile parcel. Max 35 characters: letters, digits, `-` and `/`. |
| bigBagBarcode           | <span class="type">string</span> | <span class="required">required</span> Barcode of the bag/box/unit containing the parcel(s). If there is only one parcel and no containing unit with a barcode, the finalMileTrackingNumber can be used instead. All parcels in one bag must use the same shipping method, unless your account allows mixed bags. |
| sellerDetails           | <span class="type">object</span> | <span class="required">required</span> <span class="object">Address</span> object that should be used as sender address. |
| buyerDetails            | <span class="type">object</span> | <span class="required">required</span> <span class="object">Address</span> object that should be used as buyer address. |
| packageWeight           | <span class="type">float</span>  | <span class="optional">optional</span> The total weight of the package in kg. |
| items                   | <span class="type">array</span>  | <span class="required">required</span> Array of <span class="object">Customs Item</span> objects with details of the products in the shipment for customs. |
| shippingMethod          | <span class="type">string</span> | <span class="required">required</span> The `name` of one of your [Shipping Methods](#shipping-methods) with a pricing agreement that is valid today. |

A single parcel worth more than €150 is checked at once: as `B2C` it is refused (unless your account is exempt); as `H2C` every item needs a 10 digit HS code and the parcel an `invoiceNumber`. The same holds for an `H2C` parcel of any value with an item whose HS code is not accepted in a low value declaration. The [confirm](#confirm-a-waybill-upload) checks all parcels of one buyer together.

### Address Object definitions:

| Field Name    | Type                             | Description |
|---------------|----------------------------------|-------------|
| `name`        | <span class="type">string</span> | <span class="required">required</span> Address contact name. Max 70 characters. |
| `street`      | <span class="type">string</span> | <span class="required">required</span> Address street line. Max 70 characters; for the buyer at least 3. |
| `zipcode`     | <span class="type">string</span> | Seller: <span class="required">required</span>, letters and digits with at most one `-` or `/`. Buyer: <span class="required_if">required if</span> the country uses postal codes, and it must match that country's format. |
| `city`        | <span class="type">string</span> | <span class="required">required</span> Address city. Max 35 characters; for the buyer at least 3. |
| `countryCode` | <span class="type">string</span> | <span class="required">required</span> Address country code in Alpha 2 Format (ISO 3166-1). |
| `eori`        | <span class="type">string</span> | <span class="optional">optional</span> Only for buyerDetails. EORI number of the buyer, max 17 characters. |
| `iossNumber`  | <span class="type">string</span> | Only for sellerDetails. <span class="required_if">Required if</span> the waybill's `declarationType` is `full` and `transactionType` is `B2C`. Format `IM` followed by 10 digits. |

Names, streets and cities accept printable ASCII characters except `;` and `~`. The buyer's name and street also may not contain `<`, `=`, `>`, `?` or `@`.

<aside class="notice">
  If an encryption key is set up for your account, the `iossNumber` must be sent AES-128-ECB encrypted and base64 encoded. Please check with your account representative for encryption key information.
</aside>

### CustomsItem definitions:

| Field Name              | Type                             | Description |
|-------------------------|----------------------------------|-------------|
| `hsCode`                | <span class="type">string</span> | <span class="required">required</span> Harmonized Tariff Code of the item being shipped. It must be a known code. 6 digits for `B2C`; 10 digits (TARIC) for `H2C`, where the code must exist in the customs tariff and be the full code of the goods, not a heading with more specific codes under it. A code Customs do not accept in a low value declaration is refused as `B2C` and must be sent as `H2C`. |
| `description`           | <span class="type">string</span> | <span class="required">required</span> Description of the item being shipped. Max 512 characters. |
| `quantity`              | <span class="type">integer</span>| <span class="required">required</span> Quantity of the item, at least 1. |
| `weight`                | <span class="type">float</span>  | <span class="required">required</span> The weight of the item in kg, at least 0.001, at most 3 decimals. |
| `invoiceCurrency`       | <span class="type">string</span> | <span class="required">required</span> The currency of the item value, as ISO 4217 code (for example `EUR`). |
| `invoiceAmount`         | <span class="type">float</span>  | <span class="required">required</span> Total value of the item line, at least 0.01. |
| `freightValue`          | <span class="type">float</span>  | <span class="optional">optional</span> Freight value of the item line. |
| `productPids`           | <span class="type">array</span>  | <span class="required">required</span> from 1 November 2026, optional before. The products on this item: an array of 1 to 33 <span class="object">Product PID</span> objects. |
| `supplementaryQuantity` | <span class="type">float</span>  | Only for `H2C`. <span class="required_if">Required if</span> the 10 digit `hsCode` is declared to Customs in a unit of its own (for example cubic metres of wood or litres of wine). The quantity of the item line in that unit: greater than 0, at most 10 digits and 6 decimals. |
| `eudrApplicable`        | <span class="type">boolean</span>| Whether the item falls under the EU Deforestation Regulation. From 30 December 2026 <span class="required_if">required if</span> `transactionType` is `H2C` and the `hsCode` is listed in the regulation. See [Goods under the EU Deforestation Regulation](#goods-under-the-eu-deforestation-regulation-eudr). |
| `ddsReferenceNumber`    | <span class="type">string</span> | <span class="required_if">Required if</span> `eudrApplicable` is `true`. Reference number of the due diligence statement (DDS) of the goods. Max 70 characters, see below. |
| `ddsVerificationNumber` | <span class="type">string</span> | <span class="optional">optional</span> Verification number of the due diligence statement. Max 70 characters, see below. |

When the `hsCode` of an `H2C` item is declared in a supplementary unit and `supplementaryQuantity` is missing, the `422` error on `items.<n>.supplementaryQuantity` names the unit to use, for example `HS code <code> is declared to Customs in MTQ (cubic metres). Give the quantity of this line in that unit as the supplementary quantity (SupplementaryQuantity).`

### Goods under the EU Deforestation Regulation (EUDR)

> An `H2C` parcel with an item under the EUDR:

```json
{
  "transactionType": "H2C",
  "invoiceNumber": "INV-2026-10482",
  "finalMileTrackingNumber": "1Z1V510W6898496193",
  "bigBagBarcode": "DE202301009-001",
  "sellerDetails": { "...": "..." },
  "buyerDetails": { "...": "..." },
  "items": [{
    "hsCode": "1806329000",
    "description": "CHOCOLATE BARS",
    "quantity": 6,
    "weight": 0.6,
    "invoiceCurrency": "EUR",
    "invoiceAmount": 24.50,
    "eudrApplicable": true,
    "ddsReferenceNumber": "25NLABC1234567",
    "ddsVerificationNumber": "KJ7H2M9P",
    "productPids": [
      { "sku": "CHOC-BAR-6", "manufacturerProductId": "MPN-8811", "standardProductId": null }
    ]
  }],
  "shippingMethod": "DPD145"
}
```

Regulation (EU) 2023/1115 covers cattle, cocoa, coffee, oil palm, rubber, soya and wood and the products made of them that its Annex I lists by HS code, such as chocolate, leather, tyres, paper and wooden furniture. It applies from 30 December 2026; the entries added to the Annex later apply from 30 December 2027. Customs take the due diligence statement of these goods only in a standard (high value) declaration.

The rules below hold for parcels Alline declares. A parcel Alline does not declare (`declarationType` is `none`, or an undeclared parcel on a `partial` waybill) is not checked.

**Low value declaration closed for part of these goods.** A set of HS codes of coffee, cocoa, soya, palm oil, natural rubber, wood (chapter 44) and the hides and leather of cattle is not accepted as `B2C`, whatever the value of the parcel. A `B2C` parcel with such an item is refused with `422` on `items.<n>.hsCode`: `The HS code 180632 is not accepted in a low value (DECO) declaration. Change the transaction type to H2C, with a 10-digit HS code and an invoice number.` Send the parcel as `H2C`, with a 10 digit HS code on every item and an `invoiceNumber`. Such a parcel stays `H2C` at the [confirm](#confirm-a-waybill-upload), also when the buyer's parcels are worth less than €150.

**Statement from 30 December 2026.** From that day every item of an `H2C` parcel whose `hsCode` is listed in the regulation must carry `eudrApplicable`:

* `true`: the item falls under the regulation. `ddsReferenceNumber` is required; `ddsVerificationNumber` is optional.
* `false`: the product is outside the regulation although its HS code is listed. This is only accepted on codes the Annex covers in part (cattle, oil palm, rubber and wood products). Every product on a cocoa, coffee or soya code is covered, so on those codes `false` is refused.

An item on a listed code that is still accepted as `B2C` (for example paper, tyres or wooden furniture) may carry `eudrApplicable` as well. The parcel is then declared in a standard declaration instead of a low value one: every item of the parcel needs a 10 digit `hsCode`, also the items outside the regulation, and the parcel an `invoiceNumber`.

`ddsReferenceNumber` and `ddsVerificationNumber` hold at most 70 characters: letters, digits, spaces and `.` `/` `+` `_` `-`, starting with a letter or digit. `eudrApplicable` and the statement numbers can already be sent before 30 December 2026; a `ddsReferenceNumber` is required with `eudrApplicable: true` from the start.

| Error on                       | Message |
|--------------------------------|---------|
| `items.<n>.hsCode`             | `The HS code <code> falls under the EU Deforestation Regulation (EUDR). Fill in "EUDR applicable" with Yes or No, and with Yes the DDS reference number.` `eudrApplicable` is missing on a listed code. |
| `items.<n>.hsCode`             | `Every product on HS code <code> falls under the EU Deforestation Regulation (EUDR). Set "EUDR applicable" to Yes and give the DDS reference number.` `eudrApplicable` is `false` on a cocoa, coffee or soya code. |
| `items.<n>.hsCode`             | `The HS code <code> falls under the EU Deforestation Regulation (EUDR). Its due diligence statement cannot be declared for this air waybill, so these goods cannot be accepted on it.` The waybill cannot take the statement; contact your account representative. |
| `items.<n>.ddsReferenceNumber` | `A DDS reference number is required when eudrApplicable is true.` |
| `items.<n>.hsCode`             | `This parcel holds goods under the EU Deforestation Regulation (EUDR) and is declared in DMS. Every line of the parcel needs a 10 digit HS (TARIC) code.` |
| `invoiceNumber`                | `This parcel holds goods under the EU Deforestation Regulation (EUDR) and is declared in DMS. Every line of the parcel needs an invoice number.` |

### Product PID definitions:

From 1 November 2026 EU customs requires product identification on every e-commerce declaration line: for every product its merchant product id (C127) and its manufacturer product id (C128), and its standard product id (C129) when it has one. A product without a C129 is declared with Y081.

| Field Name              | Type                             | Description |
|-------------------------|----------------------------------|-------------|
| `sku`                   | <span class="type">string</span> | <span class="required">required</span> from 1 November 2026, optional before. Merchant product identification (M-PID, C127): the webshop SKU or ASIN. |
| `manufacturerProductId` | <span class="type">string</span> | <span class="required">required</span> from 1 November 2026, optional before. Manufacturer product identification (NS-PID, C128): the model or part number. |
| `standardProductId`     | <span class="type">string</span> | <span class="optional">optional</span> Standardised product identification (S-PID, C129): one valid EAN/GTIN-8/12/13/14, UPC or ISBN. When the product has none, leave the key out or send `null`, `""` or `"null"`. |

`sku` and `manufacturerProductId` hold at most 70 printable ASCII characters each, without `,`, `;` and `"`. No other keys are accepted in a product, and a product needs at least one of the three values.

<aside class="warning">
  Product identification is only accepted as <code>productPids</code>. An item with a <code>sku</code>, <code>manufacturerProductId</code> or <code>standardProductId</code> field of its own is refused with <code>422</code>.
</aside>

In the response every item carries its products as `productPids`: an empty array when the item has no product identification. `supplementaryQuantity` is only present on an item that has one, and `eudrApplicable`, `ddsReferenceNumber` and `ddsVerificationNumber` only on an item sent with `eudrApplicable`.
