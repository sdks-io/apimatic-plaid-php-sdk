
# Product Access

The product access being requested. Used to or disallow product access across all accounts. If unset, defaults to all products allowed.

*This model accepts additional fields of type array.*

## Structure

`ProductAccess`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statements` | `?bool` | Optional | Allow access to statements. If unset, defaults to `true`.<br><br>**Default**: `true` | getStatements(): ?bool | setStatements(?bool statements): void |
| `identity` | `?bool` | Optional | Allow access to the Identity product (name, email, phone, address). If unset, defaults to `true`.<br><br>**Default**: `true` | getIdentity(): ?bool | setIdentity(?bool identity): void |
| `auth` | `?bool` | Optional | Allow access to account number details. If unset, defaults to `true`.<br><br>**Default**: `true` | getAuth(): ?bool | setAuth(?bool auth): void |
| `transactions` | `?bool` | Optional | Allow access to transaction details. If unset, defaults to `true`.<br><br>**Default**: `true` | getTransactions(): ?bool | setTransactions(?bool transactions): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "statements": true,
  "identity": true,
  "auth": true,
  "transactions": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

