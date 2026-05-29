
# Item Status Last Webhook

Information about the last webhook fired for the Item.

*This model accepts additional fields of type array.*

## Structure

`ItemStatusLastWebhook`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `sentAt` | `?DateTime` | Optional | [ISO 8601](https://wikipedia.org/wiki/ISO_8601) timestamp of when the webhook was fired. | getSentAt(): ?\DateTime | setSentAt(?\DateTime sentAt): void |
| `codeSent` | `?string` | Optional | The last webhook code sent. | getCodeSent(): ?string | setCodeSent(?string codeSent): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "sent_at": "2016-03-13T12:52:32.123Z",
  "code_sent": "code_sent0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

