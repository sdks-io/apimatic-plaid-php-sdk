
# Investment Transaction

A transaction within an investment account.

*This model accepts additional fields of type array.*

## Structure

`InvestmentTransaction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `investmentTransactionId` | `string` | Required | The ID of the Investment transaction, unique across all Plaid transactions. Like all Plaid identifiers, the `investment_transaction_id` is case sensitive. | getInvestmentTransactionId(): string | setInvestmentTransactionId(string investmentTransactionId): void |
| `cancelTransactionId` | `?string` | Optional | A legacy field formerly used internally by Plaid to identify certain canceled transactions. | getCancelTransactionId(): ?string | setCancelTransactionId(?string cancelTransactionId): void |
| `accountId` | `string` | Required | The `account_id` of the account against which this transaction posted. | getAccountId(): string | setAccountId(string accountId): void |
| `securityId` | `?string` | Required | The `security_id` to which this transaction is related. | getSecurityId(): ?string | setSecurityId(?string securityId): void |
| `date` | `DateTime` | Required | The [ISO 8601](https://wikipedia.org/wiki/ISO_8601) posting date for the transaction, or transacted date for pending transactions. | getDate(): \DateTime | setDate(\DateTime date): void |
| `name` | `string` | Required | The institution’s description of the transaction. | getName(): string | setName(string name): void |
| `quantity` | `float` | Required | The number of units of the security involved in this transaction. | getQuantity(): float | setQuantity(float quantity): void |
| `amount` | `float` | Required | The complete value of the transaction. Positive values when cash is debited, e.g. purchases of stock; negative values when cash is credited, e.g. sales of stock. Treatment remains the same for cash-only movements unassociated with securities. | getAmount(): float | setAmount(float amount): void |
| `price` | `float` | Required | The price of the security at which this transaction occurred. | getPrice(): float | setPrice(float price): void |
| `fees` | `?float` | Required | The combined value of all fees applied to this transaction | getFees(): ?float | setFees(?float fees): void |
| `type` | [`string(Type4)`](../../doc/models/type-4.md) | Required | Value is one of the following:<br>`buy`: Buying an investment<br>`sell`: Selling an investment<br>`cancel`: A cancellation of a pending transaction<br>`cash`: Activity that modifies a cash position<br>`fee`: A fee on the account<br>`transfer`: Activity which modifies a position, but not through buy/sell activity e.g. options exercise, portfolio transfer<br><br>For descriptions of possible transaction types and subtypes, see the [Investment transaction types schema](https://plaid.com/docs/api/accounts/#investment-transaction-types-schema). | getType(): string | setType(string type): void |
| `subtype` | [`string(Subtype)`](../../doc/models/subtype.md) | Required | For descriptions of possible transaction types and subtypes, see the [Investment transaction types schema](https://plaid.com/docs/api/accounts/#investment-transaction-types-schema). | getSubtype(): string | setSubtype(string subtype): void |
| `isoCurrencyCode` | `?string` | Required | The ISO-4217 currency code of the transaction. Always `null` if `unofficial_currency_code` is non-`null`. | getIsoCurrencyCode(): ?string | setIsoCurrencyCode(?string isoCurrencyCode): void |
| `unofficialCurrencyCode` | `?string` | Required | The unofficial currency code associated with the holding. Always `null` if `iso_currency_code` is non-`null`. Unofficial currency codes are used for currencies that do not have official ISO currency codes, such as cryptocurrencies and the currencies of certain countries.<br><br>See the [currency code schema](https://plaid.com/docs/api/accounts#currency-code-schema) for a full listing of supported `iso_currency_code`s. | getUnofficialCurrencyCode(): ?string | setUnofficialCurrencyCode(?string unofficialCurrencyCode): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "investment_transaction_id": "investment_transaction_id8",
  "cancel_transaction_id": "cancel_transaction_id4",
  "account_id": "account_id4",
  "security_id": "security_id2",
  "date": "2016-03-13",
  "name": "name2",
  "quantity": 34.58,
  "amount": 84.64,
  "price": 66.1,
  "fees": 139.52,
  "type": "fee",
  "subtype": "spin off",
  "iso_currency_code": "iso_currency_code4",
  "unofficial_currency_code": "unofficial_currency_code4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

