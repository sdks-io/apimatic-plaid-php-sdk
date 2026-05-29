
# Item Status Transactions

Information about the last successful and failed transactions update for the Item.

*This model accepts additional fields of type array.*

## Structure

`ItemStatusTransactions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `lastSuccessfulUpdate` | `?DateTime` | Optional | [ISO 8601](https://wikipedia.org/wiki/ISO_8601) timestamp of the last successful transactions update for the Item. The status will update each time Plaid successfully connects with the institution, regardless of whether any new data is available in the update. | getLastSuccessfulUpdate(): ?\DateTime | setLastSuccessfulUpdate(?\DateTime lastSuccessfulUpdate): void |
| `lastFailedUpdate` | `?DateTime` | Optional | [ISO 8601](https://wikipedia.org/wiki/ISO_8601) timestamp of the last failed transactions update for the Item. The status will update each time Plaid fails an attempt to connect with the institution, regardless of whether any new data is available in the update. | getLastFailedUpdate(): ?\DateTime | setLastFailedUpdate(?\DateTime lastFailedUpdate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "last_successful_update": "2016-03-13T12:52:32.123Z",
  "last_failed_update": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

