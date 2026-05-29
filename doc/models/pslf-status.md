
# Pslf Status

Information about the student's eligibility in the Public Service Loan Forgiveness program. This is only returned if the institution is Fedloan (`ins_116527`).

*This model accepts additional fields of type array.*

## Structure

`PslfStatus`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `estimatedEligibilityDate` | `?DateTime` | Required | The estimated date borrower will have completed 120 qualifying monthly payments. Returned in [ISO 8601](https://wikipedia.org/wiki/ISO_8601) format (YYYY-MM-DD). | getEstimatedEligibilityDate(): ?\DateTime | setEstimatedEligibilityDate(?\DateTime estimatedEligibilityDate): void |
| `paymentsMade` | `?float` | Required | The number of qualifying payments that have been made. | getPaymentsMade(): ?float | setPaymentsMade(?float paymentsMade): void |
| `paymentsRemaining` | `?float` | Required | The number of qualifying payments remaining. | getPaymentsRemaining(): ?float | setPaymentsRemaining(?float paymentsRemaining): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "estimated_eligibility_date": "2016-03-13",
  "payments_made": 18.4,
  "payments_remaining": 64.38,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

