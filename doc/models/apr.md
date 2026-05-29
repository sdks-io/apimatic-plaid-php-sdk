
# Apr

Information about the APR on the account.

*This model accepts additional fields of type array.*

## Structure

`Apr`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `aprPercentage` | `float` | Required | Annual Percentage Rate applied. | getAprPercentage(): float | setAprPercentage(float aprPercentage): void |
| `aprType` | [`string(AprType)`](../../doc/models/apr-type.md) | Required | The type of balance to which the APR applies. | getAprType(): string | setAprType(string aprType): void |
| `balanceSubjectToApr` | `?float` | Required | Amount of money that is subjected to the APR if a balance was carried beyond payment due date. How it is calculated can vary by card issuer. It is often calculated as an average daily balance. | getBalanceSubjectToApr(): ?float | setBalanceSubjectToApr(?float balanceSubjectToApr): void |
| `interestChargeAmount` | `?float` | Required | Amount of money charged due to interest from last statement. | getInterestChargeAmount(): ?float | setInterestChargeAmount(?float interestChargeAmount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "apr_percentage": 181.06,
  "apr_type": "purchase_apr",
  "balance_subject_to_apr": 19.5,
  "interest_charge_amount": 108.38,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

