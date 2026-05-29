
# Link Token Eu Config

Configuration parameters for EU flows

*This model accepts additional fields of type array.*

## Structure

`LinkTokenEuConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `headless` | `?bool` | Optional | If `true`, open Link without an initial UI. Defaults to `false`. | getHeadless(): ?bool | setHeadless(?bool headless): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "headless": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

