
# Payment Meta

Transaction information specific to inter-bank transfers. If the transaction was not an inter-bank transfer, all fields will be `null`.

If the `transactions` object was returned by a Transactions endpoint such as `/transactions/get`, the `payment_meta` key will always appear, but no data elements are guaranteed. If the `transactions` object was returned by an Assets endpoint such as `/asset_report/get/` or `/asset_report/pdf/get`, this field will only appear in an Asset Report with Insights.

*This model accepts additional fields of type array.*

## Structure

`PaymentMeta`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `referenceNumber` | `?string` | Required | The transaction reference number supplied by the financial institution. | getReferenceNumber(): ?string | setReferenceNumber(?string referenceNumber): void |
| `ppdId` | `?string` | Required | The ACH PPD ID for the payer. | getPpdId(): ?string | setPpdId(?string ppdId): void |
| `payee` | `?string` | Required | For transfers, the party that is receiving the transaction. | getPayee(): ?string | setPayee(?string payee): void |
| `byOrderOf` | `?string` | Required | The party initiating a wire transfer. Will be `null` if the transaction is not a wire transfer. | getByOrderOf(): ?string | setByOrderOf(?string byOrderOf): void |
| `payer` | `?string` | Required | For transfers, the party that is paying the transaction. | getPayer(): ?string | setPayer(?string payer): void |
| `paymentMethod` | `?string` | Required | The type of transfer, e.g. 'ACH' | getPaymentMethod(): ?string | setPaymentMethod(?string paymentMethod): void |
| `paymentProcessor` | `?string` | Required | The name of the payment processor | getPaymentProcessor(): ?string | setPaymentProcessor(?string paymentProcessor): void |
| `reason` | `?string` | Required | The payer-supplied description of the transfer. | getReason(): ?string | setReason(?string reason): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "reference_number": "reference_number8",
  "ppd_id": "ppd_id2",
  "payee": "payee8",
  "by_order_of": "by_order_of4",
  "payer": "payer6",
  "payment_method": "payment_method2",
  "payment_processor": "payment_processor2",
  "reason": "reason8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

