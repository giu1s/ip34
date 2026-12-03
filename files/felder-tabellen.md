# Fields and Naming (Minimal Version, Based on the Tickets)

Benchmark: the Victorinox example (invoice header data plus item table). Customer data such as declarant, consignor, delivery terms, addresses, packages etc. is **not** included; it could be added later as an extension.
On top of that, only what is discussed in the tickets (US-1.x, US-3.x) is included.
Standard attributes are limited to the fields below. **Required** fields block the export if the value is missing (US-1.6, US-1.11); all other fields only produce a warning and are exported empty if missing (US-1.5, US-2.4).

## 1. Targets (all with scope)

All fields are targets in the same format (label, display_name, description). The `scope` says who provides the value and where it lives (English API values).

### Legend scope

| scope | Meaning | Who provides the value | In template mapping | Value per | Status | Example |
|---|---|---|---|---|---|---|
| `system` | Anchor for the table extraction | Template (PDF position) | yes | invoice | existing | `anchor` |
| `static` | Header field of the invoice | Template (PDF position) | yes | invoice | existing | `invoice_number`, `currency` |
| `lineitem` | Table column | Template (PDF column) | yes | line item | existing | `table_item_quantity` |
| `input` | Entered by the user | User | no | invoice or line item | new | `customs_procedure_code`, `table_item_preference_code` (tick box) |
| `calc_input` | Entered by the user, feeds the calculation | User | no | invoice | new | `discount`, `freight_cost_total` |
| `computed` | Calculated value | System | no | line item | new | `table_item_freight`, `table_item_discount` |

Only `system`, `static` and `lineitem` appear in the mapping during template creation. `input`, `calc_input` and `computed` are not mapped. All scopes are columns in the export (CSV).

### Fields

| label | display_name (German) | description (English) | scope | required |
|---|---|---|---|---|
| `anchor` | Anker | Needed by the system / the table extraction | system | |
| `invoice_number` | Rechnungsnummer | Invoice number from the PDF | static | |
| `invoice_date` | Rechnungsdatum | Invoice date | static | |
| `customer_name` | Empfänger Name | Company name of the recipient (ship-to) | static | |
| `customer_country` | Empfänger Land | Country of the recipient | static | |
| `currency` | Währung | Invoice currency, via template label (#244) | static | |
| `table_item_description` | Warenbezeichnung | Description of the item as it appears on the invoice (one column, no split by language) | lineitem | |
| `table_item_quantity` | Menge | Number of pieces of the item | lineitem | |
| `table_item_origin_country` | Ursprungsland | Country of origin of the item; all EU member states are exported as `EU` (not DE, FR, IT, ...), CH and third countries keep their country code; determines the document code | lineitem | yes |
| `table_item_customs_tariff` | Zolltarifnummer | Customs tariff number, 8 digits (6 digits are padded to 8) | lineitem | yes |
| `table_item_total_weight` | Gewicht Netto | Net weight of the item in kg, basis for the freight allocation | lineitem | yes |
| `table_item_total_price_currency` | Warenwert | Value of the item in invoice currency | lineitem | yes |
| `customs_procedure_code` | Verfahrenscode | Choice of 4000 and 4200, per session, no default (#245) | input | yes |
| `freight_cost_total` | Fracht- & Zusatzkosten | Freight and additional costs of the shipment as a total amount; no input = 0 | calc_input | input (empty = 0) |
| `discount` | Rabatt | Global discount as an amount (#240/#241); no input = 0 | calc_input | input (empty = 0) |
| `table_item_preference_code` | Präferenz 100 / 300 | Tick box per line item in the preview, set by the customs declarant: ticked = 300, not ticked = 100 (default); always filled | input | |
| `preference_proof` | Präferenznachweis | Invoice declaration or EUR.1, determines N864/N954 or U091/U090 (open: how it is captured) | input | |
| `table_item_freight` | Fracht- & Zusatzkosten anteilig | Freight x item weight / total weight, 2 decimal places, new export column | computed | |
| `table_item_discount` | Rabatt anteilig | Discount x item value / total item values, new export column | computed | |
| `table_item_price_adjusted` | Warenwert nach Rabatt und Fracht | Goods value after discount first, then freight, new export column | computed | only if it cannot be calculated |

Weight and goods value are taken per line item only (Gewicht Netto, Warenwert); the per-piece fields (article number, weight per piece, unit price) are no longer part of the field list.
