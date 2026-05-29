
# Credit Account

A credit card type account. Supported products for `credit` accounts are: Balance, Transactions, Identity, and Liabilities.

*This model accepts additional fields of type array.*

## Structure

`CreditAccount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `creditCard` | `string` | Required | Bank-issued credit card | getCreditCard(): string | setCreditCard(string creditCard): void |
| `paypal` | `string` | Required | PayPal-issued credit card | getPaypal(): string | setPaypal(string paypal): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "credit card": "credit card2",
  "paypal": "paypal4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

