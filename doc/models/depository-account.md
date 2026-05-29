
# Depository Account

An account type holding cash, in which funds are deposited. Supported products for `depository` accounts are: Auth, Balance, Transactions, Identity, Payment Initiation, and Assets.

*This model accepts additional fields of type array.*

## Structure

`DepositoryAccount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `checking` | `string` | Required | Checking account | getChecking(): string | setChecking(string checking): void |
| `savings` | `string` | Required | Savings account | getSavings(): string | setSavings(string savings): void |
| `hsa` | `string` | Required | Health Savings Account (US only) that can only hold cash | getHsa(): string | setHsa(string hsa): void |
| `cd` | `string` | Required | Certificate of deposit account | getCd(): string | setCd(string cd): void |
| `moneyMarket` | `string` | Required | Money market account | getMoneyMarket(): string | setMoneyMarket(string moneyMarket): void |
| `paypal` | `string` | Required | PayPal depository account | getPaypal(): string | setPaypal(string paypal): void |
| `prepaid` | `string` | Required | Prepaid debit card | getPrepaid(): string | setPrepaid(string prepaid): void |
| `cashManagement` | `string` | Required | A cash management account, typically a cash account at a brokerage | getCashManagement(): string | setCashManagement(string cashManagement): void |
| `ebt` | `string` | Required | An Electronic Benefit Transfer (EBT) account, used by certain public assistance programs to distribute funds (US only) | getEbt(): string | setEbt(string ebt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "checking": "checking2",
  "savings": "savings4",
  "hsa": "hsa2",
  "cd": "cd0",
  "money market": "money market8",
  "paypal": "paypal2",
  "prepaid": "prepaid8",
  "cash management": "cash management8",
  "ebt": "ebt0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

