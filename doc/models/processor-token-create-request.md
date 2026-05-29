
# Processor Token Create Request

ProcessorTokenCreateRequest defines the request schema for `/processor/token/create`

*This model accepts additional fields of type array.*

## Structure

`ProcessorTokenCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | Your Plaid API `client_id`. The `client_id` is required and may be provided either in the `PLAID-CLIENT-ID` header or as part of a request body. | getClientId(): ?string | setClientId(?string clientId): void |
| `secret` | `?string` | Optional | Your Plaid API `secret`. The `secret` is required and may be provided either in the `PLAID-SECRET` header or as part of a request body. | getSecret(): ?string | setSecret(?string secret): void |
| `accessToken` | `string` | Required | The access token associated with the Item data is being requested for. | getAccessToken(): string | setAccessToken(string accessToken): void |
| `accountId` | `string` | Required | The `account_id` value obtained from the `onSuccess` callback in Link | getAccountId(): string | setAccountId(string accountId): void |
| `processor` | [`string(Processor)`](../../doc/models/processor.md) | Required | The processor you are integrating with. | getProcessor(): string | setProcessor(string processor): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "client_id": "client_id4",
  "secret": "secret8",
  "access_token": "access_token0",
  "account_id": "account_id4",
  "processor": "unit",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

