
# Document Metadata

An object representing metadata from the end user's uploaded document.

*This model accepts additional fields of type array.*

## Structure

`DocumentMetadata`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `?string` | Optional | The name of the document. | getName(): ?string | setName(?string name): void |
| `status` | `?string` | Optional | The processing status of the document. | getStatus(): ?string | setStatus(?string status): void |
| `docId` | `?string` | Optional | An identifier of the document that is also present in the paystub response. | getDocId(): ?string | setDocId(?string docId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "name4",
  "status": "status6",
  "doc_id": "doc_id8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

