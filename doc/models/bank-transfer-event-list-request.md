
# Bank Transfer Event List Request

Defines the request schema for `/bank_transfer/event/list`

*This model accepts additional fields of type array.*

## Structure

`BankTransferEventListRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | Your Plaid API `client_id`. The `client_id` is required and may be provided either in the `PLAID-CLIENT-ID` header or as part of a request body. | getClientId(): ?string | setClientId(?string clientId): void |
| `secret` | `?string` | Optional | Your Plaid API `secret`. The `secret` is required and may be provided either in the `PLAID-SECRET` header or as part of a request body. | getSecret(): ?string | setSecret(?string secret): void |
| `startDate` | `?DateTime` | Optional | The start datetime of bank transfers to list. This should be in RFC 3339 format (i.e. `2019-12-06T22:35:49Z`) | getStartDate(): ?\DateTime | setStartDate(?\DateTime startDate): void |
| `endDate` | `?DateTime` | Optional | The end datetime of bank transfers to list. This should be in RFC 3339 format (i.e. `2019-12-06T22:35:49Z`) | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `bankTransferId` | `?string` | Optional | Plaid’s unique identifier for a bank transfer. | getBankTransferId(): ?string | setBankTransferId(?string bankTransferId): void |
| `accountId` | `?string` | Optional | The account ID to get events for all transactions to/from an account. | getAccountId(): ?string | setAccountId(?string accountId): void |
| `bankTransferType` | [`?string(BankTransferType1)`](../../doc/models/bank-transfer-type-1.md) | Optional | The type of bank transfer. This will be either `debit` or `credit`.  A `debit` indicates a transfer of money into your origination account; a `credit` indicates a transfer of money out of your origination account. | getBankTransferType(): ?string | setBankTransferType(?string bankTransferType): void |
| `eventTypes` | [`?(string(BankTransferEventType)[])`](../../doc/models/bank-transfer-event-type.md) | Optional | Filter events by event type. | getEventTypes(): ?array | setEventTypes(?array eventTypes): void |
| `count` | `?int` | Optional | The maximum number of bank transfer events to return. If the number of events matching the above parameters is greater than `count`, the most recent events will be returned.<br><br>**Default**: `25`<br><br>**Constraints**: `>= 1`, `<= 25` | getCount(): ?int | setCount(?int count): void |
| `offset` | `?int` | Optional | The offset into the list of bank transfer events. When `count`=25 and `offset`=0, the first 25 events will be returned. When `count`=25 and `offset`=25, the next 25 bank transfer events will be returned.<br><br>**Default**: `0`<br><br>**Constraints**: `>= 0` | getOffset(): ?int | setOffset(?int offset): void |
| `originationAccountId` | `?string` | Optional | The origination account ID to get events for transfers from a specific origination account. | getOriginationAccountId(): ?string | setOriginationAccountId(?string originationAccountId): void |
| `direction` | [`?string(BankTransferDirection1)`](../../doc/models/bank-transfer-direction-1.md) | Optional | Indicates the direction of the transfer: `outbound`: for API-initiated transfers<br>`inbound`: for payments received by the FBO account. | getDirection(): ?string | setDirection(?string direction): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "count": 25,
  "offset": 0,
  "client_id": "client_id8",
  "secret": "secret8",
  "start_date": "2016-03-13T12:52:32.123Z",
  "end_date": "2016-03-13T12:52:32.123Z",
  "bank_transfer_id": "bank_transfer_id8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

