
# Bank Transfer Event

Represents an event in the Bank Transfers API.

*This model accepts additional fields of type array.*

## Structure

`BankTransferEvent`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `eventId` | `int` | Required | Plaid’s unique identifier for this event. IDs are sequential unsigned 64-bit integers.<br><br>**Constraints**: `>= 0` | getEventId(): int | setEventId(int eventId): void |
| `timestamp` | `DateTime` | Required | The datetime when this event occurred. This will be of the form `2006-01-02T15:04:05Z`. | getTimestamp(): \DateTime | setTimestamp(\DateTime timestamp): void |
| `eventType` | [`string(BankTransferEventType)`](../../doc/models/bank-transfer-event-type.md) | Required | The type of event that this bank transfer represents.<br><br>`pending`: A new transfer was created; it is in the pending state.<br><br>`cancelled`: The transfer was cancelled by the client.<br><br>`failed`: The transfer failed, no funds were moved.<br><br>`posted`: The transfer has been successfully submitted to the payment network.<br><br>`reversed`: A posted transfer was reversed.<br><br>`receiver_pending`: The matching transfer was found as a pending transaction in the receiver's account<br><br>`receiver_posted`: The matching transfer was found as a posted transaction in the receiver's account | getEventType(): string | setEventType(string eventType): void |
| `accountId` | `string` | Required | The account ID associated with the bank transfer. | getAccountId(): string | setAccountId(string accountId): void |
| `bankTransferId` | `string` | Required | Plaid’s unique identifier for a bank transfer. | getBankTransferId(): string | setBankTransferId(string bankTransferId): void |
| `originationAccountId` | `?string` | Required | The ID of the origination account that this balance belongs to. | getOriginationAccountId(): ?string | setOriginationAccountId(?string originationAccountId): void |
| `bankTransferType` | [`string(BankTransferType)`](../../doc/models/bank-transfer-type.md) | Required | The type of bank transfer. This will be either `debit` or `credit`.  A `debit` indicates a transfer of money into the origination account; a `credit` indicates a transfer of money out of the origination account. | getBankTransferType(): string | setBankTransferType(string bankTransferType): void |
| `bankTransferAmount` | `string` | Required | The bank transfer amount. | getBankTransferAmount(): string | setBankTransferAmount(string bankTransferAmount): void |
| `bankTransferIsoCurrencyCode` | `string` | Required | The currency of the bank transfer amount. | getBankTransferIsoCurrencyCode(): string | setBankTransferIsoCurrencyCode(string bankTransferIsoCurrencyCode): void |
| `failureReason` | [`BankTransferFailure`](../../doc/models/bank-transfer-failure.md) | Required | The failure reason if the type of this transfer is `"failed"` or `"reversed"`. Null value otherwise. | getFailureReason(): BankTransferFailure | setFailureReason(BankTransferFailure failureReason): void |
| `direction` | [`string(BankTransferDirection)`](../../doc/models/bank-transfer-direction.md) | Required | Indicates the direction of the transfer: `outbound` for API-initiated transfers, or `inbound` for payments received by the FBO account. | getDirection(): string | setDirection(string direction): void |
| `receiverDetails` | [`BankTransferReceiverDetails`](../../doc/models/bank-transfer-receiver-details.md) | Required | The receiver details if the type of this event is `reciever_pending` or `reciever_posted`. Null value otherwise. | getReceiverDetails(): BankTransferReceiverDetails | setReceiverDetails(BankTransferReceiverDetails receiverDetails): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "event_id": 112,
  "timestamp": "2016-03-13T12:52:32.123Z",
  "event_type": "failed",
  "account_id": "account_id0",
  "bank_transfer_id": "bank_transfer_id4",
  "origination_account_id": "origination_account_id8",
  "bank_transfer_type": "debit",
  "bank_transfer_amount": "bank_transfer_amount8",
  "bank_transfer_iso_currency_code": "bank_transfer_iso_currency_code6",
  "failure_reason": {
    "ach_return_code": "ach_return_code6",
    "description": "description0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "direction": "outbound",
  "receiver_details": {
    "available_balance": "positive",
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

