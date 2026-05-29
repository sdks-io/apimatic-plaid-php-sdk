
# Link Token Create Request Auth

Specifies options for initializing Link for use with the Auth product. This field is currently only required if using the Flexible Auth product (currently in closed beta).

*This model accepts additional fields of type array.*

## Structure

`LinkTokenCreateRequestAuth`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `flowType` | `string` | Required | The optional Auth flow to use. Currently only used to enable Flexible Auth. | getFlowType(): string | setFlowType(string flowType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "flow_type": "FLEXIBLE_AUTH",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

