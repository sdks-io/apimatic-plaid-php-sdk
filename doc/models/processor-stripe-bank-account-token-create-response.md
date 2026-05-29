
# Processor Stripe Bank Account Token Create Response

ProcessorStripeBankAccountTokenCreateResponse defines the response schema for `/processor/stripe/bank_account/create`

*This model accepts additional fields of type array.*

## Structure

`ProcessorStripeBankAccountTokenCreateResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `stripeBankAccountToken` | `string` | Required | A token that can be sent to Stripe for use in making API calls to Plaid | getStripeBankAccountToken(): string | setStripeBankAccountToken(string stripeBankAccountToken): void |
| `requestId` | `string` | Required | A unique identifier for the request, which can be used for troubleshooting. This identifier, like all Plaid identifiers, is case sensitive. | getRequestId(): string | setRequestId(string requestId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "stripe_bank_account_token": "stripe_bank_account_token0",
  "request_id": "request_id6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

