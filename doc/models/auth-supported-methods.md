
# Auth Supported Methods

Metadata specifically related to which auth methods an institution supports.

*This model accepts additional fields of type array.*

## Structure

`AuthSupportedMethods`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `instantAuth` | `bool` | Required | Indicates if instant auth is supported. | getInstantAuth(): bool | setInstantAuth(bool instantAuth): void |
| `instantMatch` | `bool` | Required | Indicates if instant match is supported. | getInstantMatch(): bool | setInstantMatch(bool instantMatch): void |
| `automatedMicroDeposits` | `bool` | Required | Indicates if automated microdeposits are supported. | getAutomatedMicroDeposits(): bool | setAutomatedMicroDeposits(bool automatedMicroDeposits): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "instant_auth": false,
  "instant_match": false,
  "automated_micro_deposits": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

