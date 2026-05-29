
# Signal Evaluate Device

Details about the end user's device

*This model accepts additional fields of type array.*

## Structure

`SignalEvaluateDevice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ipAddress` | `?string` | Optional | The IP address of the device that initiated the transaction | getIpAddress(): ?string | setIpAddress(?string ipAddress): void |
| `userAgent` | `?string` | Optional | The user agent of the device that initiated the transaction (e.g. "Mozilla/5.0") | getUserAgent(): ?string | setUserAgent(?string userAgent): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "ip_address": "ip_address8",
  "user_agent": "user_agent0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

