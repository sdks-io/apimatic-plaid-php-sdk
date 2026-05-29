
# Application

Metadata about the application

*This model accepts additional fields of type array.*

## Structure

`Application`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `applicationId` | `string` | Required | This field will map to the application ID that is returned from /item/applications/list, or provided to the institution in an oauth redirect. | getApplicationId(): string | setApplicationId(string applicationId): void |
| `name` | `string` | Required | The name of the application | getName(): string | setName(string name): void |
| `createdAt` | `DateTime` | Required | The date this application was linked in [ISO 8601](https://wikipedia.org/wiki/ISO_8601) (YYYY-MM-DD) format in UTC. | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `logoUrl` | `?string` | Required | A URL that links to the application logo image. | getLogoUrl(): ?string | setLogoUrl(?string logoUrl): void |
| `applicationUrl` | `?string` | Required | The URL for the application's website | getApplicationUrl(): ?string | setApplicationUrl(?string applicationUrl): void |
| `reasonForAccess` | `?string` | Required | A string provided by the connected app stating why they use their respective enabled products. | getReasonForAccess(): ?string | setReasonForAccess(?string reasonForAccess): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "application_id": "application_id8",
  "name": "name2",
  "created_at": "2016-03-13",
  "logo_url": "logo_url8",
  "application_url": "application_url2",
  "reason_for_access": "reason_for_access0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

