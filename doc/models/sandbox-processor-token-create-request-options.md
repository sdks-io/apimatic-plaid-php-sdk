
# Sandbox Processor Token Create Request Options

An optional set of options to be used when configuring the Item. If specified, must not be `null`.

*This model accepts additional fields of type array.*

## Structure

`SandboxProcessorTokenCreateRequestOptions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `overrideUsername` | `?string` | Optional | Test username to use for the creation of the Sandbox Item. Default value is `user_good`.<br><br>**Default**: `'user_good'` | getOverrideUsername(): ?string | setOverrideUsername(?string overrideUsername): void |
| `overridePassword` | `?string` | Optional | Test password to use for the creation of the Sandbox Item. Default value is `pass_good`.<br><br>**Default**: `'pass_good'` | getOverridePassword(): ?string | setOverridePassword(?string overridePassword): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "override_username": "user_good",
  "override_password": "pass_good",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

