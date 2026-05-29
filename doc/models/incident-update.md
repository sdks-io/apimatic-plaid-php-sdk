
# Incident Update

*This model accepts additional fields of type array.*

## Structure

`IncidentUpdate`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `description` | `?string` | Optional | The content of the update. | getDescription(): ?string | setDescription(?string description): void |
| `status` | [`?string(Status1)`](../../doc/models/status-1.md) | Optional | The status of the incident. | getStatus(): ?string | setStatus(?string status): void |
| `updatedDate` | `?DateTime` | Optional | The date when the update was published, in [ISO 8601](https://wikipedia.org/wiki/ISO_8601) format, e.g. `"2020-10-30T15:26:48Z"`. | getUpdatedDate(): ?\DateTime | setUpdatedDate(?\DateTime updatedDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "description": "description8",
  "status": "INVESTIGATING",
  "updated_date": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

