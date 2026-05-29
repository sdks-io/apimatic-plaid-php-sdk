
# Payment Initiation Recipient Get Response

PaymentInitiationRecipientGetResponse defines the response schema for `/payment_initiation/recipient/get`

*This model accepts additional fields of type array.*

## Structure

`PaymentInitiationRecipientGetResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `recipientId` | `string` | Required | The ID of the recipient. | getRecipientId(): string | setRecipientId(string recipientId): void |
| `name` | `string` | Required | The name of the recipient. | getName(): string | setName(string name): void |
| `address` | [`?PaymentInitiationAddress`](../../doc/models/payment-initiation-address.md) | Optional | The optional address of the payment recipient. This object is not currently required to make payments from UK institutions and should not be populated, though may be necessary for future European expansion. | getAddress(): ?PaymentInitiationAddress | setAddress(?PaymentInitiationAddress address): void |
| `iban` | `?string` | Optional | The International Bank Account Number (IBAN) for the recipient. | getIban(): ?string | setIban(?string iban): void |
| `bacs` | [`?RecipientBacsNullable`](../../doc/models/recipient-bacs-nullable.md) | Optional | - | getBacs(): ?RecipientBacsNullable | setBacs(?RecipientBacsNullable bacs): void |
| `emiRecipientId` | `?string` | Optional | The EMI (E-Money Institution) recipient that this recipient is associated with, if any. This EMI recipient is used as an intermediary account to enable Plaid to reconcile the settlement of funds for Payment Initiation requests. | getEmiRecipientId(): ?string | setEmiRecipientId(?string emiRecipientId): void |
| `requestId` | `string` | Required | A unique identifier for the request, which can be used for troubleshooting. This identifier, like all Plaid identifiers, is case sensitive. | getRequestId(): string | setRequestId(string requestId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "recipient_id": "recipient_id4",
  "name": "name4",
  "address": {
    "street": [
      "street1"
    ],
    "city": "city6",
    "postal_code": "postal_code8",
    "country": "country0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "iban": "iban8",
  "bacs": {
    "account": "account4",
    "sort_code": "sort_code4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "emi_recipient_id": "emi_recipient_id4",
  "request_id": "request_id6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

