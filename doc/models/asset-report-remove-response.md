
# Asset Report Remove Response

AssetReportRemoveResponse defines the response schema for `/asset_report/remove`

*This model accepts additional fields of type array.*

## Structure

`AssetReportRemoveResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `removed` | `bool` | Required | `true` if the Asset Report was successfully removed. | getRemoved(): bool | setRemoved(bool removed): void |
| `requestId` | `string` | Required | A unique identifier for the request, which can be used for troubleshooting. This identifier, like all Plaid identifiers, is case sensitive. | getRequestId(): string | setRequestId(string requestId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "removed": false,
  "request_id": "request_id6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

