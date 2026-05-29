
# Payment Initiation Payment Reverse Response

PaymentInitiationPaymentReverseResponse defines the response schema for `/payment_initation/payment/reverse`

*This model accepts additional fields of type array.*

## Structure

`PaymentInitiationPaymentReverseResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `refundId` | `string` | Required | A unique ID identifying the refund | getRefundId(): string | setRefundId(string refundId): void |
| `status` | [`string(Status2)`](../../doc/models/status-2.md) | Required | The status of the refund.<br><br>`PROCESSING`: The refund is currently being processed. The refund will automatically exit this state when processing is complete.<br><br>`INITIATED`: The refund has been successfully initiated.<br><br>`EXECUTED`: Indicates that the refund has been successfully executed.<br><br>`FAILED`: The refund has failed to be executed. This error is retryable once the root cause is resolved. | getStatus(): string | setStatus(string status): void |
| `requestId` | `string` | Required | A unique identifier for the request, which can be used for troubleshooting. This identifier, like all Plaid identifiers, is case sensitive. | getRequestId(): string | setRequestId(string requestId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "refund_id": "refund_id2",
  "status": "PROCESSING",
  "request_id": "request_id0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

