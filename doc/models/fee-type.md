
# Fee Type

Fees on the account, e.g. commission, bookkeeping, options-related.

*This model accepts additional fields of type array.*

## Structure

`FeeType`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountFee` | `?string` | Optional | Fees paid for account maintenance | getAccountFee(): ?string | setAccountFee(?string accountFee): void |
| `adjustment` | `?string` | Optional | Increase or decrease in quantity of item | getAdjustment(): ?string | setAdjustment(?string adjustment): void |
| `dividend` | `?string` | Optional | Inflow of cash from a dividend | getDividend(): ?string | setDividend(?string dividend): void |
| `interest` | `?string` | Optional | Inflow of cash from interest | getInterest(): ?string | setInterest(?string interest): void |
| `interestReceivable` | `?string` | Optional | Inflow of cash from interest receivable | getInterestReceivable(): ?string | setInterestReceivable(?string interestReceivable): void |
| `longTermCapitalGain` | `?string` | Optional | Long-term capital gain received as cash | getLongTermCapitalGain(): ?string | setLongTermCapitalGain(?string longTermCapitalGain): void |
| `legalFee` | `?string` | Optional | Fees paid for legal charges or services | getLegalFee(): ?string | setLegalFee(?string legalFee): void |
| `managementFee` | `?string` | Optional | Fees paid for investment management of a mutual fund or other pooled investment vehicle | getManagementFee(): ?string | setManagementFee(?string managementFee): void |
| `marginExpense` | `?string` | Optional | Fees paid for maintaining margin debt | getMarginExpense(): ?string | setMarginExpense(?string marginExpense): void |
| `nonQualifiedDividend` | `?string` | Optional | Inflow of cash from a non-qualified dividend | getNonQualifiedDividend(): ?string | setNonQualifiedDividend(?string nonQualifiedDividend): void |
| `nonResidentTax` | `?string` | Optional | Taxes paid on behalf of the investor for non-residency in investment jurisdiction | getNonResidentTax(): ?string | setNonResidentTax(?string nonResidentTax): void |
| `qualifiedDividend` | `?string` | Optional | Inflow of cash from a qualified dividend | getQualifiedDividend(): ?string | setQualifiedDividend(?string qualifiedDividend): void |
| `returnOfPrincipal` | `?string` | Optional | Repayment of loan principal | getReturnOfPrincipal(): ?string | setReturnOfPrincipal(?string returnOfPrincipal): void |
| `shortTermCapitalGain` | `?string` | Optional | Short-term capital gain received as cash | getShortTermCapitalGain(): ?string | setShortTermCapitalGain(?string shortTermCapitalGain): void |
| `stockDistribution` | `?string` | Optional | Inflow of stock from a distribution | getStockDistribution(): ?string | setStockDistribution(?string stockDistribution): void |
| `tax` | `?string` | Optional | Taxes paid on behalf of the investor | getTax(): ?string | setTax(?string tax): void |
| `taxWithheld` | `?string` | Optional | Taxes withheld on behalf of the customer | getTaxWithheld(): ?string | setTaxWithheld(?string taxWithheld): void |
| `transferFee` | `?string` | Optional | Fees incurred for transfer of a holding or account | getTransferFee(): ?string | setTransferFee(?string transferFee): void |
| `trustFee` | `?string` | Optional | Fees related to adminstration of a trust account | getTrustFee(): ?string | setTrustFee(?string trustFee): void |
| `unqualifiedGain` | `?string` | Optional | Unqualified capital gain received as cash | getUnqualifiedGain(): ?string | setUnqualifiedGain(?string unqualifiedGain): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account fee": "account fee4",
  "adjustment": "adjustment4",
  "dividend": "dividend4",
  "interest": "interest0",
  "interest receivable": "interest receivable0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

