
# Payment Initiation Payment Create Request

PaymentInitiationPaymentCreateRequest defines the request schema for `/payment_initiation/payment/create`

*This model accepts additional fields of type array.*

## Structure

`PaymentInitiationPaymentCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | Your Plaid API `client_id`. The `client_id` is required and may be provided either in the `PLAID-CLIENT-ID` header or as part of a request body. | getClientId(): ?string | setClientId(?string clientId): void |
| `secret` | `?string` | Optional | Your Plaid API `secret`. The `secret` is required and may be provided either in the `PLAID-SECRET` header or as part of a request body. | getSecret(): ?string | setSecret(?string secret): void |
| `recipientId` | `string` | Required | The ID of the recipient the payment is for.<br><br>**Constraints**: *Minimum Length*: `1` | getRecipientId(): string | setRecipientId(string recipientId): void |
| `reference` | `string` | Required | A reference for the payment. This must be an alphanumeric string with at most 18 characters and must not contain any special characters (since not all institutions support them).<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `18` | getReference(): string | setReference(string reference): void |
| `amount` | [`PaymentAmount`](../../doc/models/payment-amount.md) | Required | The amount and currency of a payment | getAmount(): PaymentAmount | setAmount(PaymentAmount amount): void |
| `schedule` | [`?ExternalPaymentScheduleRequest`](../../doc/models/external-payment-schedule-request.md) | Optional | The schedule that the payment will be executed on. If a schedule is provided, the payment is automatically set up as a standing order. If no schedule is specified, the payment will be executed only once. | getSchedule(): ?ExternalPaymentScheduleRequest | setSchedule(?ExternalPaymentScheduleRequest schedule): void |
| `options` | [`?PaymentOptions`](../../doc/models/payment-options.md) | Optional | Additional payment options | getOptions(): ?PaymentOptions | setOptions(?PaymentOptions options): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "client_id": "client_id2",
  "secret": "secret6",
  "recipient_id": "recipient_id0",
  "reference": "reference6",
  "amount": {
    "currency": "GBP",
    "value": 52.3,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "schedule": {
    "interval": "WEEKLY",
    "interval_execution_day": 88,
    "start_date": "2016-03-13",
    "end_date": "2016-03-13",
    "adjusted_start_date": "2016-03-13",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "options": {
    "request_refund_details": false,
    "iban": "iban6",
    "bacs": {
      "account": "account4",
      "sort_code": "sort_code4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "emi_account_id": "emi_account_id4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

