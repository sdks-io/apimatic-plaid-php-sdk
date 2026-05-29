
# Institutions Search Payment Initiation Options

Additional options that will be used to filter institutions by various Payment Initiation configurations.

*This model accepts additional fields of type array.*

## Structure

`InstitutionsSearchPaymentInitiationOptions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `paymentId` | `?string` | Optional | A unique ID identifying the payment | getPaymentId(): ?string | setPaymentId(?string paymentId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "payment_id": "payment_id2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

