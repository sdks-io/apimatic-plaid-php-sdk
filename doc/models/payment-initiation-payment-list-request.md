
# Payment Initiation Payment List Request

PaymentInitiationPaymentListRequest defines the request schema for `/payment_initiation/payment/list`

*This model accepts additional fields of type array.*

## Structure

`PaymentInitiationPaymentListRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | Your Plaid API `client_id`. The `client_id` is required and may be provided either in the `PLAID-CLIENT-ID` header or as part of a request body. | getClientId(): ?string | setClientId(?string clientId): void |
| `secret` | `?string` | Optional | Your Plaid API `secret`. The `secret` is required and may be provided either in the `PLAID-SECRET` header or as part of a request body. | getSecret(): ?string | setSecret(?string secret): void |
| `count` | `?int` | Optional | The maximum number of payments to return. If `count` is not specified, a maximum of 10 payments will be returned, beginning with the most recent payment before the cursor (if specified).<br><br>**Default**: `10`<br><br>**Constraints**: `>= 1`, `<= 200` | getCount(): ?int | setCount(?int count): void |
| `cursor` | `?DateTime` | Optional | A string in RFC 3339 format (i.e. "2019-12-06T22:35:49Z"). Only payments created before the cursor will be returned. | getCursor(): ?\DateTime | setCursor(?\DateTime cursor): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "count": 10,
  "client_id": "client_id4",
  "secret": "secret8",
  "cursor": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

