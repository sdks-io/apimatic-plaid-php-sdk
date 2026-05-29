
# Sandbox Oauth Select Accounts Request

Defines the request schema for `sandbox/oauth/select_accounts`

*This model accepts additional fields of type array.*

## Structure

`SandboxOauthSelectAccountsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `oauthStateId` | `string` | Required | - | getOauthStateId(): string | setOauthStateId(string oauthStateId): void |
| `accounts` | `string[]` | Required | - | getAccounts(): array | setAccounts(array accounts): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "oauth_state_id": "oauth_state_id6",
  "accounts": [
    "accounts2"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

