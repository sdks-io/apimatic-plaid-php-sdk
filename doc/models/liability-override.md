
# Liability Override

Used to configure Sandbox test data for the Liabilities product

*This model accepts additional fields of type array.*

## Structure

`LiabilityOverride`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | `string` | Required | The type of the liability object, either `credit` or `student`. Mortgages are not currently supported in the custom Sandbox. | getType(): string | setType(string type): void |
| `purchaseApr` | `float` | Required | The purchase APR percentage value. For simplicity, this is the only interest rate used to calculate interest charges. Can only be set if `type` is `credit`. | getPurchaseApr(): float | setPurchaseApr(float purchaseApr): void |
| `cashApr` | `float` | Required | The cash APR percentage value. Can only be set if `type` is `credit`. | getCashApr(): float | setCashApr(float cashApr): void |
| `balanceTransferApr` | `float` | Required | The balance transfer APR percentage value. Can only be set if `type` is `credit`. Can only be set if `type` is `credit`. | getBalanceTransferApr(): float | setBalanceTransferApr(float balanceTransferApr): void |
| `specialApr` | `float` | Required | The special APR percentage value. Can only be set if `type` is `credit`. | getSpecialApr(): float | setSpecialApr(float specialApr): void |
| `lastPaymentAmount` | `float` | Required | Override the `last_payment_amount` field. Can only be set if `type` is `credit`. | getLastPaymentAmount(): float | setLastPaymentAmount(float lastPaymentAmount): void |
| `minimumPaymentAmount` | `float` | Required | Override the `minimum_payment_amount` field. Can only be set if `type` is `credit` or `student`. | getMinimumPaymentAmount(): float | setMinimumPaymentAmount(float minimumPaymentAmount): void |
| `isOverdue` | `bool` | Required | Override the `is_overdue` field | getIsOverdue(): bool | setIsOverdue(bool isOverdue): void |
| `originationDate` | `DateTime` | Required | The date on which the loan was initially lent, in [ISO 8601](https://wikipedia.org/wiki/ISO_8601) (YYYY-MM-DD) format. Can only be set if `type` is `student`. | getOriginationDate(): \DateTime | setOriginationDate(\DateTime originationDate): void |
| `principal` | `float` | Required | The original loan principal. Can only be set if `type` is `student`. | getPrincipal(): float | setPrincipal(float principal): void |
| `nominalApr` | `float` | Required | The interest rate on the loan as a percentage. Can only be set if `type` is `student`. | getNominalApr(): float | setNominalApr(float nominalApr): void |
| `interestCapitalizationGracePeriodMonths` | `float` | Required | If set, interest capitalization begins at the given number of months after loan origination. By default interest is never capitalized. Can only be set if `type` is `student`. | getInterestCapitalizationGracePeriodMonths(): float | setInterestCapitalizationGracePeriodMonths(float interestCapitalizationGracePeriodMonths): void |
| `repaymentModel` | [`StudentLoanRepaymentModel`](../../doc/models/student-loan-repayment-model.md) | Required | Student loan repayment information used to configure Sandbox test data for the Liabilities product | getRepaymentModel(): StudentLoanRepaymentModel | setRepaymentModel(StudentLoanRepaymentModel repaymentModel): void |
| `expectedPayoffDate` | `DateTime` | Required | Override the `expected_payoff_date` field. Can only be set if `type` is `student`. | getExpectedPayoffDate(): \DateTime | setExpectedPayoffDate(\DateTime expectedPayoffDate): void |
| `guarantor` | `string` | Required | Override the `guarantor` field. Can only be set if `type` is `student`. | getGuarantor(): string | setGuarantor(string guarantor): void |
| `isFederal` | `bool` | Required | Override the `is_federal` field. Can only be set if `type` is `student`. | getIsFederal(): bool | setIsFederal(bool isFederal): void |
| `loanName` | `string` | Required | Override the `loan_name` field. Can only be set if `type` is `student`. | getLoanName(): string | setLoanName(string loanName): void |
| `loanStatus` | [`StudentLoanStatus`](../../doc/models/student-loan-status.md) | Required | An object representing the status of the student loan | getLoanStatus(): StudentLoanStatus | setLoanStatus(StudentLoanStatus loanStatus): void |
| `paymentReferenceNumber` | `string` | Required | Override the `payment_reference_number` field. Can only be set if `type` is `student`. | getPaymentReferenceNumber(): string | setPaymentReferenceNumber(string paymentReferenceNumber): void |
| `pslfStatus` | [`PslfStatus`](../../doc/models/pslf-status.md) | Required | Information about the student's eligibility in the Public Service Loan Forgiveness program. This is only returned if the institution is Fedloan (`ins_116527`). | getPslfStatus(): PslfStatus | setPslfStatus(PslfStatus pslfStatus): void |
| `repaymentPlanDescription` | `string` | Required | Override the `repayment_plan.description` field. Can only be set if `type` is `student`. | getRepaymentPlanDescription(): string | setRepaymentPlanDescription(string repaymentPlanDescription): void |
| `repaymentPlanType` | `string` | Required | Override the `repayment_plan.type` field. Can only be set if `type` is `student`. Possible values are: `"extended graduated"`, `"extended standard"`, `"graduated"`, `"income-contingent repayment"`, `"income-based repayment"`, `"interest only"`, `"other"`, `"pay as you earn"`, `"revised pay as you earn"`, or `"standard"`. | getRepaymentPlanType(): string | setRepaymentPlanType(string repaymentPlanType): void |
| `sequenceNumber` | `string` | Required | Override the `sequence_number` field. Can only be set if `type` is `student`. | getSequenceNumber(): string | setSequenceNumber(string sequenceNumber): void |
| `servicerAddress` | [`Address`](../../doc/models/address.md) | Required | A physical mailing address. | getServicerAddress(): Address | setServicerAddress(Address servicerAddress): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "type": "type0",
  "purchase_apr": 195.92,
  "cash_apr": 167.26,
  "balance_transfer_apr": 185.3,
  "special_apr": 120.06,
  "last_payment_amount": 23.8,
  "minimum_payment_amount": 5.34,
  "is_overdue": false,
  "origination_date": "2016-03-13",
  "principal": 188.3,
  "nominal_apr": 174.26,
  "interest_capitalization_grace_period_months": 125.62,
  "repayment_model": {
    "type": "type8",
    "non_repayment_months": 34.06,
    "repayment_months": 100.72,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "expected_payoff_date": "2016-03-13",
  "guarantor": "guarantor0",
  "is_federal": false,
  "loan_name": "loan_name6",
  "loan_status": {
    "end_date": "2016-03-13",
    "type": "cancelled",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "payment_reference_number": "payment_reference_number0",
  "pslf_status": {
    "estimated_eligibility_date": "2016-03-13",
    "payments_made": 175.34,
    "payments_remaining": 221.32,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "repayment_plan_description": "repayment_plan_description6",
  "repayment_plan_type": "repayment_plan_type4",
  "sequence_number": "sequence_number0",
  "servicer_address": {
    "data": {
      "city": "city0",
      "region": "region6",
      "street": "street0",
      "postal_code": "postal_code2",
      "country": "country4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "primary": false,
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

