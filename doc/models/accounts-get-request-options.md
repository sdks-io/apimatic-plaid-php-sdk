
# Accounts Get Request Options

An optional object to filter `/accounts/get` results.

*This model accepts additional fields of type array.*

## Structure

`AccountsGetRequestOptions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountIds` | `?(string[])` | Optional | An array of `account_ids` to retrieve for the Account. | getAccountIds(): ?array | setAccountIds(?array accountIds): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_ids": [
    "account_ids7",
    "account_ids8",
    "account_ids9"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

