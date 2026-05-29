
# Numbers Bacs Nullable

*This model accepts additional fields of type array.*

## Structure

`NumbersBacsNullable`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountId` | `string` | Required | The Plaid account ID associated with the account numbers | getAccountId(): string | setAccountId(string accountId): void |
| `account` | `string` | Required | The BACS account number for the account | getAccount(): string | setAccount(string account): void |
| `sortCode` | `string` | Required | The BACS sort code for the account | getSortCode(): string | setSortCode(string sortCode): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_id": "account_id8",
  "account": "account6",
  "sort_code": "sort_code6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

