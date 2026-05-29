
# Bank Transfer Sweep List Request

BankTransferSweepListRequest defines the request schema for `/bank_transfer/sweep/list`

*This model accepts additional fields of type array.*

## Structure

`BankTransferSweepListRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | Your Plaid API `client_id`. The `client_id` is required and may be provided either in the `PLAID-CLIENT-ID` header or as part of a request body. | getClientId(): ?string | setClientId(?string clientId): void |
| `secret` | `?string` | Optional | Your Plaid API `secret`. The `secret` is required and may be provided either in the `PLAID-SECRET` header or as part of a request body. | getSecret(): ?string | setSecret(?string secret): void |
| `originationAccountId` | `?string` | Optional | If multiple origination accounts are available, `origination_account_id` must be used to specify the account that the sweeps belong to. | getOriginationAccountId(): ?string | setOriginationAccountId(?string originationAccountId): void |
| `startId` | `?int` | Optional | Starting ID of sweeps to return.<br><br>**Constraints**: `>= 0` | getStartId(): ?int | setStartId(?int startId): void |
| `startTime` | `?DateTime` | Optional | The start datetime of sweeps to return (RFC 3339 format). | getStartTime(): ?\DateTime | setStartTime(?\DateTime startTime): void |
| `endTime` | `?DateTime` | Optional | The end datetime of sweeps to return (RFC 3339 format). | getEndTime(): ?\DateTime | setEndTime(?\DateTime endTime): void |
| `count` | `?int` | Optional | The maximum number of sweeps to return.<br><br>**Default**: `25`<br><br>**Constraints**: `>= 1`, `<= 25` | getCount(): ?int | setCount(?int count): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "count": 25,
  "client_id": "client_id4",
  "secret": "secret8",
  "origination_account_id": "origination_account_id2",
  "start_id": 4,
  "start_time": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

