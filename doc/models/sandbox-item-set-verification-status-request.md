
# Sandbox Item Set Verification Status Request

SandboxItemSetVerificationStatusRequest defines the request schema for `/sandbox/item/set_verification_status`

*This model accepts additional fields of type array.*

## Structure

`SandboxItemSetVerificationStatusRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | Your Plaid API `client_id`. The `client_id` is required and may be provided either in the `PLAID-CLIENT-ID` header or as part of a request body. | getClientId(): ?string | setClientId(?string clientId): void |
| `secret` | `?string` | Optional | Your Plaid API `secret`. The `secret` is required and may be provided either in the `PLAID-SECRET` header or as part of a request body. | getSecret(): ?string | setSecret(?string secret): void |
| `accessToken` | `string` | Required | The access token associated with the Item data is being requested for. | getAccessToken(): string | setAccessToken(string accessToken): void |
| `accountId` | `string` | Required | The `account_id` of the account whose verification status is to be modified | getAccountId(): string | setAccountId(string accountId): void |
| `verificationStatus` | [`string(VerificationStatus1)`](../../doc/models/verification-status-1.md) | Required | The verification status to set the account to. | getVerificationStatus(): string | setVerificationStatus(string verificationStatus): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "client_id": "client_id2",
  "secret": "secret4",
  "access_token": "access_token8",
  "account_id": "account_id2",
  "verification_status": "automatically_verified",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

