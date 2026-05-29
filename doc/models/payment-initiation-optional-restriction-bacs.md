
# Payment Initiation Optional Restriction Bacs

*This model accepts additional fields of type array.*

## Structure

`PaymentInitiationOptionalRestrictionBacs`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `account` | `?string` | Optional | The account number of the account. Maximum of 10 characters.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `10` | getAccount(): ?string | setAccount(?string account): void |
| `sortCode` | `?string` | Optional | The 6-character sort code of the account.<br><br>**Constraints**: *Minimum Length*: `6`, *Maximum Length*: `6` | getSortCode(): ?string | setSortCode(?string sortCode): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account": "account0",
  "sort_code": "sort_code0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

