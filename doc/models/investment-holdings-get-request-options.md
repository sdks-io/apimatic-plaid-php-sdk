
# Investment Holdings Get Request Options

An optional object to filter `/investments/holdings/get` results. If provided, must not be `null`.

*This model accepts additional fields of type array.*

## Structure

`InvestmentHoldingsGetRequestOptions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountIds` | `?(string[])` | Optional | An array of `account_id`s to retrieve for the Item. An error will be returned if a provided `account_id` is not associated with the Item. | getAccountIds(): ?array | setAccountIds(?array accountIds): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_ids": [
    "account_ids7"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

