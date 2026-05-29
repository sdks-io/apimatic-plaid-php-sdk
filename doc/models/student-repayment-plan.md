
# Student Repayment Plan

An object representing the repayment plan for the student loan

*This model accepts additional fields of type array.*

## Structure

`StudentRepaymentPlan`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `description` | `?string` | Required | The description of the repayment plan as provided by the servicer. | getDescription(): ?string | setDescription(?string description): void |
| `type` | [`string(Type3)`](../../doc/models/type-3.md) | Required | The type of the repayment plan. | getType(): string | setType(string type): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "description": "description8",
  "type": "graduated",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

