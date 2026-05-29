
# Scopes

The scopes object

*This model accepts additional fields of type array.*

## Structure

`Scopes`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `productAccess` | [`?ProductAccess`](../../doc/models/product-access.md) | Optional | The product access being requested. Used to or disallow product access across all accounts. If unset, defaults to all products allowed. | getProductAccess(): ?ProductAccess | setProductAccess(?ProductAccess productAccess): void |
| `accounts` | [`?(AccountAccess[])`](../../doc/models/account-access.md) | Optional | - | getAccounts(): ?array | setAccounts(?array accounts): void |
| `newAccounts` | `?bool` | Optional | Allow access to newly opened accounts as they are opened. If unset, defaults to `true`.<br><br>**Default**: `true` | getNewAccounts(): ?bool | setNewAccounts(?bool newAccounts): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "new_accounts": true,
  "product_access": {
    "statements": false,
    "identity": false,
    "auth": false,
    "transactions": false,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "accounts": [
    {
      "unique_id": "unique_id6",
      "authorized": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "unique_id": "unique_id6",
      "authorized": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

