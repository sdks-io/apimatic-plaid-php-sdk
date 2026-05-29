
# Category

Information describing a transaction category

*This model accepts additional fields of type array.*

## Structure

`Category`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `categoryId` | `string` | Required | An identifying number for the category. `category_id` is a Plaid-specific identifier and does not necessarily correspond to merchant category codes. | getCategoryId(): string | setCategoryId(string categoryId): void |
| `group` | `string` | Required | `place` for physical transactions or `special` for other transactions such as bank charges. | getGroup(): string | setGroup(string group): void |
| `hierarchy` | `string[]` | Required | A hierarchical array of the categories to which this `category_id` belongs. | getHierarchy(): array | setHierarchy(array hierarchy): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "category_id": "category_id0",
  "group": "group6",
  "hierarchy": [
    "hierarchy4",
    "hierarchy5"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

