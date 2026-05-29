
# External Payment Refund Details

*This model accepts additional fields of type array.*

## Structure

`ExternalPaymentRefundDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | The name of the account holder. | getName(): string | setName(string name): void |
| `iban` | `?string` | Required | The International Bank Account Number (IBAN) for the account. | getIban(): ?string | setIban(?string iban): void |
| `bacs` | [`RecipientBacsNullable`](../../doc/models/recipient-bacs-nullable.md) | Required | - | getBacs(): RecipientBacsNullable | setBacs(RecipientBacsNullable bacs): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "name0",
  "iban": "iban4",
  "bacs": {
    "account": "account4",
    "sort_code": "sort_code4",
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

