
# Bank Transfer Sweep

BankTransferSweep describes a sweep transfer.

*This model accepts additional fields of type array.*

## Structure

`BankTransferSweep`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | Identifier of the sweep.<br><br>**Constraints**: `>= 0` | getId(): int | setId(int id): void |
| `transferId` | `?string` | Required | Identifier of the sweep transfer. | getTransferId(): ?string | setTransferId(?string transferId): void |
| `createdAt` | `DateTime` | Required | The datetime when the sweep occurred, in RFC 3339 format. | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `amount` | `string` | Required | The amount of the sweep. | getAmount(): string | setAmount(string amount): void |
| `isoCurrencyCode` | `string` | Required | The currency of the sweep, e.g. "USD". | getIsoCurrencyCode(): string | setIsoCurrencyCode(string isoCurrencyCode): void |
| `sweepAccount` | [`BankTransferSweepAccount`](../../doc/models/bank-transfer-sweep-account.md) | Required | The account where the funds are swept to. | getSweepAccount(): BankTransferSweepAccount | setSweepAccount(BankTransferSweepAccount sweepAccount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 146,
  "transfer_id": "transfer_id4",
  "created_at": "2016-03-13T12:52:32.123Z",
  "amount": "amount0",
  "iso_currency_code": "iso_currency_code8",
  "sweep_account": {
    "account_number": "account_number2",
    "routing_number": "routing_number2",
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

