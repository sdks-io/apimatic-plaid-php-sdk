
# Link Token Create Request Update

Specifies options for initializing Link for [update mode](https://plaid.com/docs/link/update-mode).

*This model accepts additional fields of type array.*

## Structure

`LinkTokenCreateRequestUpdate`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountSelectionEnabled` | `?bool` | Optional | If `true`, enables [update mode with Account Select](https://plaid.com/docs/link/update-mode/#using-update-mode-to-request-new-accounts).<br><br>**Default**: `false` | getAccountSelectionEnabled(): ?bool | setAccountSelectionEnabled(?bool accountSelectionEnabled): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_selection_enabled": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

