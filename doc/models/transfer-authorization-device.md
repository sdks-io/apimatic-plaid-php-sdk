
# Transfer Authorization Device

Information about the device being used to initiate the authorization.

*This model accepts additional fields of type array.*

## Structure

`TransferAuthorizationDevice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ipAddress` | `?string` | Optional | The IP address of the device being used to initiate the authorization. | getIpAddress(): ?string | setIpAddress(?string ipAddress): void |
| `userAgent` | `?string` | Optional | The user agent of the device being used to initiate the authorization. | getUserAgent(): ?string | setUserAgent(?string userAgent): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "ip_address": "ip_address6",
  "user_agent": "user_agent8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

