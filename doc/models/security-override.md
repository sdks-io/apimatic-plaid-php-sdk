
# Security Override

Specify the security associated with the holding or investment transaction. When inputting custom security data to the Sandbox, Plaid will perform post-data-retrieval normalization and enrichment. These processes may cause the data returned by the Sandbox to be slightly different from the data you input. An ISO-4217 currency code and a security identifier (`ticker_symbol`, `cusip`, `isin`, or `sedol`) are required.

*This model accepts additional fields of type array.*

## Structure

`SecurityOverride`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isin` | `?string` | Optional | 12-character ISIN, a globally unique securities identifier. | getIsin(): ?string | setIsin(?string isin): void |
| `cusip` | `?string` | Optional | 9-character CUSIP, an identifier assigned to North American securities. | getCusip(): ?string | setCusip(?string cusip): void |
| `sedol` | `?string` | Optional | 7-character SEDOL, an identifier assigned to securities in the UK. | getSedol(): ?string | setSedol(?string sedol): void |
| `name` | `?string` | Optional | A descriptive name for the security, suitable for display. | getName(): ?string | setName(?string name): void |
| `tickerSymbol` | `?string` | Optional | The security’s trading symbol for publicly traded securities, and otherwise a short identifier if available. | getTickerSymbol(): ?string | setTickerSymbol(?string tickerSymbol): void |
| `currency` | `?string` | Optional | Either a valid `iso_currency_code` or `unofficial_currency_code` | getCurrency(): ?string | setCurrency(?string currency): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "isin": "isin6",
  "cusip": "cusip2",
  "sedol": "sedol2",
  "name": "name4",
  "ticker_symbol": "ticker_symbol0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

