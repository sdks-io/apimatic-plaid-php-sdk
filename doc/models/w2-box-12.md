
# W2 Box 12

*This model accepts additional fields of type array.*

## Structure

`W2Box12`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `code` | `?string` | Optional | W2 Box 12 code. | getCode(): ?string | setCode(?string code): void |
| `amount` | `?string` | Optional | W2 Box 12 amount. | getAmount(): ?string | setAmount(?string amount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "code": "code8",
  "amount": "amount2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

