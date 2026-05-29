
# Mortgage Liability

Contains details about a mortgage account.

*This model accepts additional fields of type array.*

## Structure

`MortgageLiability`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountId` | `string` | Required | The ID of the account that this liability belongs to. | getAccountId(): string | setAccountId(string accountId): void |
| `accountNumber` | `string` | Required | The account number of the loan. | getAccountNumber(): string | setAccountNumber(string accountNumber): void |
| `currentLateFee` | `?float` | Required | The current outstanding amount charged for late payment. | getCurrentLateFee(): ?float | setCurrentLateFee(?float currentLateFee): void |
| `escrowBalance` | `?float` | Required | Total amount held in escrow to pay taxes and insurance on behalf of the borrower. | getEscrowBalance(): ?float | setEscrowBalance(?float escrowBalance): void |
| `hasPmi` | `?bool` | Required | Indicates whether the borrower has private mortgage insurance in effect. | getHasPmi(): ?bool | setHasPmi(?bool hasPmi): void |
| `hasPrepaymentPenalty` | `?bool` | Required | Indicates whether the borrower will pay a penalty for early payoff of mortgage. | getHasPrepaymentPenalty(): ?bool | setHasPrepaymentPenalty(?bool hasPrepaymentPenalty): void |
| `interestRate` | [`MortgageInterestRate`](../../doc/models/mortgage-interest-rate.md) | Required | Object containing metadata about the interest rate for the mortgage. | getInterestRate(): MortgageInterestRate | setInterestRate(MortgageInterestRate interestRate): void |
| `lastPaymentAmount` | `?float` | Required | The amount of the last payment. | getLastPaymentAmount(): ?float | setLastPaymentAmount(?float lastPaymentAmount): void |
| `lastPaymentDate` | `?DateTime` | Required | The date of the last payment. Dates are returned in an [ISO 8601](https://wikipedia.org/wiki/ISO_8601) format (YYYY-MM-DD). | getLastPaymentDate(): ?\DateTime | setLastPaymentDate(?\DateTime lastPaymentDate): void |
| `loanTypeDescription` | `?string` | Required | Description of the type of loan, for example `conventional`, `fixed`, or `variable`. This field is provided directly from the loan servicer and does not have an enumerated set of possible values. | getLoanTypeDescription(): ?string | setLoanTypeDescription(?string loanTypeDescription): void |
| `loanTerm` | `?string` | Required | Full duration of mortgage as at origination (e.g. `10 year`). | getLoanTerm(): ?string | setLoanTerm(?string loanTerm): void |
| `maturityDate` | `?DateTime` | Required | Original date on which mortgage is due in full. Dates are returned in an [ISO 8601](https://wikipedia.org/wiki/ISO_8601) format (YYYY-MM-DD). | getMaturityDate(): ?\DateTime | setMaturityDate(?\DateTime maturityDate): void |
| `nextMonthlyPayment` | `?float` | Required | The amount of the next payment. | getNextMonthlyPayment(): ?float | setNextMonthlyPayment(?float nextMonthlyPayment): void |
| `nextPaymentDueDate` | `?DateTime` | Required | The due date for the next payment. Dates are returned in an [ISO 8601](https://wikipedia.org/wiki/ISO_8601) format (YYYY-MM-DD). | getNextPaymentDueDate(): ?\DateTime | setNextPaymentDueDate(?\DateTime nextPaymentDueDate): void |
| `originationDate` | `?DateTime` | Required | The date on which the loan was initially lent. Dates are returned in an [ISO 8601](https://wikipedia.org/wiki/ISO_8601) format (YYYY-MM-DD). | getOriginationDate(): ?\DateTime | setOriginationDate(?\DateTime originationDate): void |
| `originationPrincipalAmount` | `?float` | Required | The original principal balance of the mortgage. | getOriginationPrincipalAmount(): ?float | setOriginationPrincipalAmount(?float originationPrincipalAmount): void |
| `pastDueAmount` | `?float` | Required | Amount of loan (principal + interest) past due for payment. | getPastDueAmount(): ?float | setPastDueAmount(?float pastDueAmount): void |
| `propertyAddress` | [`MortgagePropertyAddress`](../../doc/models/mortgage-property-address.md) | Required | Object containing fields describing property address. | getPropertyAddress(): MortgagePropertyAddress | setPropertyAddress(MortgagePropertyAddress propertyAddress): void |
| `ytdInterestPaid` | `?float` | Required | The year to date (YTD) interest paid. | getYtdInterestPaid(): ?float | setYtdInterestPaid(?float ytdInterestPaid): void |
| `ytdPrincipalPaid` | `?float` | Required | The YTD principal paid. | getYtdPrincipalPaid(): ?float | setYtdPrincipalPaid(?float ytdPrincipalPaid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_id": "account_id6",
  "account_number": "account_number4",
  "current_late_fee": 37.04,
  "escrow_balance": 38.4,
  "has_pmi": false,
  "has_prepayment_penalty": false,
  "interest_rate": {
    "percentage": 105.9,
    "type": "type2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "last_payment_amount": 42.16,
  "last_payment_date": "2016-03-13",
  "loan_type_description": "loan_type_description8",
  "loan_term": "loan_term0",
  "maturity_date": "2016-03-13",
  "next_monthly_payment": 31.64,
  "next_payment_due_date": "2016-03-13",
  "origination_date": "2016-03-13",
  "origination_principal_amount": 68.32,
  "past_due_amount": 170.88,
  "property_address": {
    "city": "city0",
    "country": "country4",
    "postal_code": "postal_code2",
    "region": "region6",
    "street": "street0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "ytd_interest_paid": 179.02,
  "ytd_principal_paid": 212.0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

