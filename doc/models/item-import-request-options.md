
# Item Import Request Options

An optional object to configure `/item/import` request.

*This model accepts additional fields of type array.*

## Structure

`ItemImportRequestOptions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `webhook` | `?string` | Optional | Specifies a webhook URL to associate with an Item. Plaid fires a webhook if credentials fail. | getWebhook(): ?string | setWebhook(?string webhook): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "webhook": "webhook4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

