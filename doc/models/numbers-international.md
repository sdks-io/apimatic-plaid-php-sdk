
# Numbers International

Identifying information for transferring money to or from an international bank account via wire transfer.

*This model accepts additional fields of type array.*

## Structure

`NumbersInternational`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountId` | `string` | Required | The Plaid account ID associated with the account numbers | getAccountId(): string | setAccountId(string accountId): void |
| `iban` | `string` | Required | The International Bank Account Number (IBAN) for the account | getIban(): string | setIban(string iban): void |
| `bic` | `string` | Required | The Bank Identifier Code (BIC) for the account | getBic(): string | setBic(string bic): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_id": "account_id2",
  "iban": "iban4",
  "bic": "bic2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

