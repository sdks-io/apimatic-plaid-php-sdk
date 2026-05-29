
# Student Loan Repayment Model

Student loan repayment information used to configure Sandbox test data for the Liabilities product

*This model accepts additional fields of type array.*

## Structure

`StudentLoanRepaymentModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | `string` | Required | The only currently supported value for this field is `standard`. | getType(): string | setType(string type): void |
| `nonRepaymentMonths` | `float` | Required | Configures the number of months before repayment starts. | getNonRepaymentMonths(): float | setNonRepaymentMonths(float nonRepaymentMonths): void |
| `repaymentMonths` | `float` | Required | Configures the number of months of repayments before the loan is paid off. | getRepaymentMonths(): float | setRepaymentMonths(float repaymentMonths): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "type": "type4",
  "non_repayment_months": 95.52,
  "repayment_months": 162.18,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

