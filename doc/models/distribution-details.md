
# Distribution Details

An object representing information about a distribution from the paycheck (for example, the amount distributed to a specific checking account, or to a retirement plan).

*This model accepts additional fields of type array.*

## Structure

`DistributionDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountNumber` | `?string` | Optional | The account number of the account being deposited to. | getAccountNumber(): ?string | setAccountNumber(?string accountNumber): void |
| `bankAccountType` | `?string` | Optional | The type of bank account (e.g. Checking or Savings) | getBankAccountType(): ?string | setBankAccountType(?string bankAccountType): void |
| `bankName` | `?string` | Optional | The name of the bank that the payment is being deposited to. | getBankName(): ?string | setBankName(?string bankName): void |
| `currentPay` | [`?Pay`](../../doc/models/pay.md) | Optional | An object representing a monetary amount. | getCurrentPay(): ?Pay | setCurrentPay(?Pay currentPay): void |
| `description` | `?string` | Optional | A description of the distribution type. | getDescription(): ?string | setDescription(?string description): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_number": "account_number8",
  "bank_account_type": "bank_account_type0",
  "bank_name": "bank_name2",
  "current_pay": {
    "amount": 45.16,
    "currency": "currency4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "description": "description2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

