
# Loan Account

A loan type account. Supported products for `loan` accounts are: Balance, Liabilities, and Transactions.

*This model accepts additional fields of type array.*

## Structure

`LoanAccount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `auto` | `string` | Required | Auto loan | getAuto(): string | setAuto(string auto): void |
| `business` | `string` | Required | Business loan | getBusiness(): string | setBusiness(string business): void |
| `commercial` | `string` | Required | Commercial loan | getCommercial(): string | setCommercial(string commercial): void |
| `construction` | `string` | Required | Construction loan | getConstruction(): string | setConstruction(string construction): void |
| `consumer` | `string` | Required | Consumer loan | getConsumer(): string | setConsumer(string consumer): void |
| `homeEquity` | `string` | Required | Home Equity Line of Credit (HELOC) | getHomeEquity(): string | setHomeEquity(string homeEquity): void |
| `loan` | `string` | Required | General loan | getLoan(): string | setLoan(string loan): void |
| `mortgage` | `string` | Required | Mortgage loan | getMortgage(): string | setMortgage(string mortgage): void |
| `overdraft` | `string` | Required | Pre-approved overdraft account, usually tied to a checking account | getOverdraft(): string | setOverdraft(string overdraft): void |
| `lineOfCredit` | `string` | Required | Pre-approved line of credit | getLineOfCredit(): string | setLineOfCredit(string lineOfCredit): void |
| `student` | `string` | Required | Student loan | getStudent(): string | setStudent(string student): void |
| `other` | `string` | Required | Other loan type or unknown loan type | getOther(): string | setOther(string other): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "auto": "auto2",
  "business": "business4",
  "commercial": "commercial2",
  "construction": "construction2",
  "consumer": "consumer8",
  "home equity": "home equity4",
  "loan": "loan4",
  "mortgage": "mortgage2",
  "overdraft": "overdraft2",
  "line of credit": "line of credit0",
  "student": "student6",
  "other": "other8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

