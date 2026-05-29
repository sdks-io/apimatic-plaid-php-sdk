
# Income Verification Paystubs Get Request

IncomeVerificationPaystubsGetRequest defines the request schema for `/income/verification/paystubs/get`.

*This model accepts additional fields of type array.*

## Structure

`IncomeVerificationPaystubsGetRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | Your Plaid API `client_id`. The `client_id` is required and may be provided either in the `PLAID-CLIENT-ID` header or as part of a request body. | getClientId(): ?string | setClientId(?string clientId): void |
| `secret` | `?string` | Optional | Your Plaid API `secret`. The `secret` is required and may be provided either in the `PLAID-SECRET` header or as part of a request body. | getSecret(): ?string | setSecret(?string secret): void |
| `incomeVerificationId` | `?string` | Optional | The ID of the verification for which to get paystub information. | getIncomeVerificationId(): ?string | setIncomeVerificationId(?string incomeVerificationId): void |
| `accessToken` | `?string` | Optional | The access token associated with the Item data is being requested for. | getAccessToken(): ?string | setAccessToken(?string accessToken): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "client_id": "client_id0",
  "secret": "secret4",
  "income_verification_id": "income_verification_id4",
  "access_token": "access_token6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

