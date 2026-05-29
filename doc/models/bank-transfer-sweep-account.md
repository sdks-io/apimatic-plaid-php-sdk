
# Bank Transfer Sweep Account

The account where the funds are swept to.

*This model accepts additional fields of type array.*

## Structure

`BankTransferSweepAccount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountNumber` | `string` | Required | - | getAccountNumber(): string | setAccountNumber(string accountNumber): void |
| `routingNumber` | `string` | Required | - | getRoutingNumber(): string | setRoutingNumber(string routingNumber): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_number": "account_number6",
  "routing_number": "routing_number0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

