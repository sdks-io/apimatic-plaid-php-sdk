
# Numbers Eft Nullable

*This model accepts additional fields of type array.*

## Structure

`NumbersEftNullable`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountId` | `string` | Required | The Plaid account ID associated with the account numbers | getAccountId(): string | setAccountId(string accountId): void |
| `account` | `string` | Required | The EFT account number for the account | getAccount(): string | setAccount(string account): void |
| `institution` | `string` | Required | The EFT institution number for the account | getInstitution(): string | setInstitution(string institution): void |
| `branch` | `string` | Required | The EFT branch number for the account | getBranch(): string | setBranch(string branch): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_id": "account_id0",
  "account": "account8",
  "institution": "institution8",
  "branch": "branch4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

