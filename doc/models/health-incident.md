
# Health Incident

*This model accepts additional fields of type array.*

## Structure

`HealthIncident`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `startDate` | `DateTime` | Required | The start date of the incident, in [ISO 8601](https://wikipedia.org/wiki/ISO_8601) format, e.g. `"2020-10-30T15:26:48Z"`. | getStartDate(): \DateTime | setStartDate(\DateTime startDate): void |
| `endDate` | `?DateTime` | Optional | The end date of the incident, in [ISO 8601](https://wikipedia.org/wiki/ISO_8601) format, e.g. `"2020-10-30T15:26:48Z"`. | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `title` | `string` | Required | The title of the incident | getTitle(): string | setTitle(string title): void |
| `incidentUpdates` | [`IncidentUpdate[]`](../../doc/models/incident-update.md) | Required | Updates on the health incident. | getIncidentUpdates(): array | setIncidentUpdates(array incidentUpdates): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "start_date": "2016-03-13T12:52:32.123Z",
  "title": "title6",
  "incident_updates": [
    {
      "description": "description2",
      "status": "UNKNOWN",
      "updated_date": "2016-03-13T12:52:32.123Z",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "end_date": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

