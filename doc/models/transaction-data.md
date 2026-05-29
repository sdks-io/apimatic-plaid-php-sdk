
# Transaction Data

Information about the matched direct deposit transaction used to verify a user's payroll information.

*This model accepts additional fields of type array.*

## Structure

`TransactionData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `description` | `string` | Required | The description of the transaction. | getDescription(): string | setDescription(string description): void |
| `amount` | `float` | Required | The amount of the transaction. | getAmount(): float | setAmount(float amount): void |
| `date` | `DateTime` | Required | The date of the transaction, in [ISO 8601](https://wikipedia.org/wiki/ISO_8601) format ("yyyy-mm-dd"). | getDate(): \DateTime | setDate(\DateTime date): void |
| `accountId` | `string` | Required | A unique identifier for the end user's account. | getAccountId(): string | setAccountId(string accountId): void |
| `transactionId` | `string` | Required | A unique identifier for the transaction. | getTransactionId(): string | setTransactionId(string transactionId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "description": "description2",
  "amount": 102.84,
  "date": "2016-03-13",
  "account_id": "account_id4",
  "transaction_id": "transaction_id0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

