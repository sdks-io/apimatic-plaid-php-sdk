
# Deposit Switch Target Account

*This model accepts additional fields of type array.*

## Structure

`DepositSwitchTargetAccount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountNumber` | `string` | Required | Account number for deposit switch destination | getAccountNumber(): string | setAccountNumber(string accountNumber): void |
| `routingNumber` | `string` | Required | Routing number for deposit switch destination | getRoutingNumber(): string | setRoutingNumber(string routingNumber): void |
| `accountName` | `string` | Required | The name of the deposit switch destination account, as it will be displayed to the end user in the Deposit Switch interface. It is not required to match the name used in online banking. | getAccountName(): string | setAccountName(string accountName): void |
| `accountSubtype` | [`string(AccountSubtype1)`](../../doc/models/account-subtype-1.md) | Required | The account subtype of the account, either `checking` or `savings`. | getAccountSubtype(): string | setAccountSubtype(string accountSubtype): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_number": "account_number6",
  "routing_number": "routing_number0",
  "account_name": "account_name4",
  "account_subtype": "checking",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

