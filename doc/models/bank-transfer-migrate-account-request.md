
# Bank Transfer Migrate Account Request

Defines the request schema for `/bank_transfer/migrate_account`

*This model accepts additional fields of type array.*

## Structure

`BankTransferMigrateAccountRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | Your Plaid API `client_id`. The `client_id` is required and may be provided either in the `PLAID-CLIENT-ID` header or as part of a request body. | getClientId(): ?string | setClientId(?string clientId): void |
| `secret` | `?string` | Optional | Your Plaid API `secret`. The `secret` is required and may be provided either in the `PLAID-SECRET` header or as part of a request body. | getSecret(): ?string | setSecret(?string secret): void |
| `accountNumber` | `string` | Required | The user's account number. | getAccountNumber(): string | setAccountNumber(string accountNumber): void |
| `routingNumber` | `string` | Required | The user's routing number. | getRoutingNumber(): string | setRoutingNumber(string routingNumber): void |
| `accountType` | `string` | Required | The type of the bank account (`checking` or `savings`). | getAccountType(): string | setAccountType(string accountType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "client_id": "client_id6",
  "secret": "secret0",
  "account_number": "account_number4",
  "routing_number": "routing_number8",
  "account_type": "account_type0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

