
# Item Import Request

ItemImportRequest defines the request schema for `/item/import`

*This model accepts additional fields of type array.*

## Structure

`ItemImportRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | Your Plaid API `client_id`. The `client_id` is required and may be provided either in the `PLAID-CLIENT-ID` header or as part of a request body. | getClientId(): ?string | setClientId(?string clientId): void |
| `secret` | `?string` | Optional | Your Plaid API `secret`. The `secret` is required and may be provided either in the `PLAID-SECRET` header or as part of a request body. | getSecret(): ?string | setSecret(?string secret): void |
| `products` | [`string(Products)[]`](../../doc/models/products.md) | Required | Array of product strings<br><br>**Constraints**: *Minimum Items*: `1` | getProducts(): array | setProducts(array products): void |
| `userAuth` | [`ItemImportRequestUserAuth`](../../doc/models/item-import-request-user-auth.md) | Required | Object of user ID and auth token pair, permitting Plaid to aggregate a user’s accounts | getUserAuth(): ItemImportRequestUserAuth | setUserAuth(ItemImportRequestUserAuth userAuth): void |
| `options` | [`?ItemImportRequestOptions`](../../doc/models/item-import-request-options.md) | Optional | An optional object to configure `/item/import` request. | getOptions(): ?ItemImportRequestOptions | setOptions(?ItemImportRequestOptions options): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "client_id": "client_id0",
  "secret": "secret4",
  "products": [
    "investments",
    "liabilities",
    "payment_initiation"
  ],
  "user_auth": {
    "user_id": "user_id2",
    "auth_token": "auth_token0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "options": {
    "webhook": "webhook0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

