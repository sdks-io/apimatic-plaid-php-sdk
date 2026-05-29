
# Pay Frequency

*This model accepts additional fields of type array.*

## Structure

`PayFrequency`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `value` | [`string(Value)`](../../doc/models/value.md) | Required | The frequency of the pay period. | getValue(): string | setValue(string value): void |
| `verificationStatus` | [`string(VerificationStatus)`](../../doc/models/verification-status.md) | Required | The verification status. One of the following:<br><br>`"VERIFIED"`: The information was successfully verified.<br><br>`"UNVERIFIED"`: The verification has not yet been performed.<br><br>`"NEEDS_INFO"`: The verification was attempted but could not be completed due to missing information.<br><br>"`UNABLE_TO_VERIFY`": The verification was performed and the information could not be verified.<br><br>`"UNKNOWN"`: The verification status is unknown. | getVerificationStatus(): string | setVerificationStatus(string verificationStatus): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "value": "weekly",
  "verification_status": "UNABLE_TO_VERIFY",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

