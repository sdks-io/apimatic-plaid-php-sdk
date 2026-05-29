
# Transfer List Request

Defines the request schema for `/transfer/list`

*This model accepts additional fields of type array.*

## Structure

`TransferListRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | Your Plaid API `client_id`. The `client_id` is required and may be provided either in the `PLAID-CLIENT-ID` header or as part of a request body. | getClientId(): ?string | setClientId(?string clientId): void |
| `secret` | `?string` | Optional | Your Plaid API `secret`. The `secret` is required and may be provided either in the `PLAID-SECRET` header or as part of a request body. | getSecret(): ?string | setSecret(?string secret): void |
| `startDate` | `?DateTime` | Optional | The start datetime of transfers to list. This should be in RFC 3339 format (i.e. `2019-12-06T22:35:49Z`) | getStartDate(): ?\DateTime | setStartDate(?\DateTime startDate): void |
| `endDate` | `?DateTime` | Optional | The end datetime of transfers to list. This should be in RFC 3339 format (i.e. `2019-12-06T22:35:49Z`) | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `count` | `?int` | Optional | The maximum number of transfers to return.<br><br>**Default**: `25`<br><br>**Constraints**: `>= 1`, `<= 25` | getCount(): ?int | setCount(?int count): void |
| `offset` | `?int` | Optional | The number of transfers to skip before returning results.<br><br>**Default**: `0`<br><br>**Constraints**: `>= 0` | getOffset(): ?int | setOffset(?int offset): void |
| `originationAccountId` | `?string` | Optional | Filter transfers to only those originated through the specified origination account. | getOriginationAccountId(): ?string | setOriginationAccountId(?string originationAccountId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "count": 25,
  "offset": 0,
  "client_id": "client_id0",
  "secret": "secret4",
  "start_date": "2016-03-13T12:52:32.123Z",
  "end_date": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

