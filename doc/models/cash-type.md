
# Cash Type

Activity that modifies a cash position

*This model accepts additional fields of type array.*

## Structure

`CashType`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountFee` | `?string` | Optional | Fees paid for account maintenance | getAccountFee(): ?string | setAccountFee(?string accountFee): void |
| `contribution` | `?string` | Optional | Inflow of assets into a tax-advantaged account | getContribution(): ?string | setContribution(?string contribution): void |
| `deposit` | `?string` | Optional | Inflow of cash into an account | getDeposit(): ?string | setDeposit(?string deposit): void |
| `dividend` | `?string` | Optional | Inflow of cash from a dividend | getDividend(): ?string | setDividend(?string dividend): void |
| `stockDistribution` | `?string` | Optional | Inflow of stock from a distribution | getStockDistribution(): ?string | setStockDistribution(?string stockDistribution): void |
| `interest` | `?string` | Optional | Inflow of cash from interest | getInterest(): ?string | setInterest(?string interest): void |
| `legalFee` | `?string` | Optional | Fees paid for legal charges or services | getLegalFee(): ?string | setLegalFee(?string legalFee): void |
| `longTermCapitalGain` | `?string` | Optional | Long-term capital gain received as cash | getLongTermCapitalGain(): ?string | setLongTermCapitalGain(?string longTermCapitalGain): void |
| `managementFee` | `?string` | Optional | Fees paid for investment management of a mutual fund or other pooled investment vehicle | getManagementFee(): ?string | setManagementFee(?string managementFee): void |
| `marginExpense` | `?string` | Optional | Fees paid for maintaining margin debt | getMarginExpense(): ?string | setMarginExpense(?string marginExpense): void |
| `nonQualifiedDividend` | `?string` | Optional | Inflow of cash from a non-qualified dividend | getNonQualifiedDividend(): ?string | setNonQualifiedDividend(?string nonQualifiedDividend): void |
| `nonResidentTax` | `?string` | Optional | Taxes paid on behalf of the investor for non-residency in investment jurisdiction | getNonResidentTax(): ?string | setNonResidentTax(?string nonResidentTax): void |
| `pendingCredit` | `?string` | Optional | Pending inflow of cash | getPendingCredit(): ?string | setPendingCredit(?string pendingCredit): void |
| `pendingDebit` | `?string` | Optional | Pending outflow of cash | getPendingDebit(): ?string | setPendingDebit(?string pendingDebit): void |
| `qualifiedDividend` | `?string` | Optional | Inflow of cash from a qualified dividend | getQualifiedDividend(): ?string | setQualifiedDividend(?string qualifiedDividend): void |
| `shortTermCapitalGain` | `?string` | Optional | Short-term capital gain received as cash | getShortTermCapitalGain(): ?string | setShortTermCapitalGain(?string shortTermCapitalGain): void |
| `tax` | `?string` | Optional | Taxes paid on behalf of the investor | getTax(): ?string | setTax(?string tax): void |
| `taxWithheld` | `?string` | Optional | Taxes withheld on behalf of the customer | getTaxWithheld(): ?string | setTaxWithheld(?string taxWithheld): void |
| `transferFee` | `?string` | Optional | Fees incurred for transfer of a holding or account | getTransferFee(): ?string | setTransferFee(?string transferFee): void |
| `trustFee` | `?string` | Optional | Fees related to adminstration of a trust account | getTrustFee(): ?string | setTrustFee(?string trustFee): void |
| `unqualifiedGain` | `?string` | Optional | Unqualified capital gain received as cash | getUnqualifiedGain(): ?string | setUnqualifiedGain(?string unqualifiedGain): void |
| `withdrawal` | `?string` | Optional | Outflow of cash from an account | getWithdrawal(): ?string | setWithdrawal(?string withdrawal): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account fee": "account fee6",
  "contribution": "contribution0",
  "deposit": "deposit6",
  "dividend": "dividend6",
  "stock distribution": "stock distribution2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

