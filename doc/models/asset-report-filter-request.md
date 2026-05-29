
# Asset Report Filter Request

AssetReportFilterRequest defines the request schema for `/asset_report/filter`

*This model accepts additional fields of type array.*

## Structure

`AssetReportFilterRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | Your Plaid API `client_id`. The `client_id` is required and may be provided either in the `PLAID-CLIENT-ID` header or as part of a request body. | getClientId(): ?string | setClientId(?string clientId): void |
| `secret` | `?string` | Optional | Your Plaid API `secret`. The `secret` is required and may be provided either in the `PLAID-SECRET` header or as part of a request body. | getSecret(): ?string | setSecret(?string secret): void |
| `assetReportToken` | `string` | Required | A token that can be provided to endpoints such as `/asset_report/get` or `/asset_report/pdf/get` to fetch or update an Asset Report. | getAssetReportToken(): string | setAssetReportToken(string assetReportToken): void |
| `accountIdsToExclude` | `string[]` | Required | The accounts to exclude from the Asset Report, identified by `account_id`. | getAccountIdsToExclude(): array | setAccountIdsToExclude(array accountIdsToExclude): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "client_id": "client_id0",
  "secret": "secret6",
  "asset_report_token": "asset_report_token4",
  "account_ids_to_exclude": [
    "account_ids_to_exclude9",
    "account_ids_to_exclude0",
    "account_ids_to_exclude1"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

