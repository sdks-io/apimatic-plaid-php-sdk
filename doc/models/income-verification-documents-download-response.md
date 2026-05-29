
# Income Verification Documents Download Response

IncomeVerificationDocumentsDownloadResponse defines the response schema for `/income/verification/documents/download`.

*This model accepts additional fields of type array.*

## Structure

`IncomeVerificationDocumentsDownloadResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": "id0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

