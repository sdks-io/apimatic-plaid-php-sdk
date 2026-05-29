
# Identity Get Request Options

An optional object to filter `/identity/get` results.

*This model accepts additional fields of type array.*

## Structure

`IdentityGetRequestOptions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountIds` | `?(string[])` | Optional | A list of `account_ids` to retrieve for the Item.<br>Note: An error will be returned if a provided `account_id` is not associated with the Item. | getAccountIds(): ?array | setAccountIds(?array accountIds): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_ids": [
    "account_ids3",
    "account_ids4",
    "account_ids5"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

