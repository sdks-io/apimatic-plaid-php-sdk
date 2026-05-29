
# Transfer Create Request

Defines the request schema for `/transfer/create`

*This model accepts additional fields of type array.*

## Structure

`TransferCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | Your Plaid API `client_id`. The `client_id` is required and may be provided either in the `PLAID-CLIENT-ID` header or as part of a request body. | getClientId(): ?string | setClientId(?string clientId): void |
| `secret` | `?string` | Optional | Your Plaid API `secret`. The `secret` is required and may be provided either in the `PLAID-SECRET` header or as part of a request body. | getSecret(): ?string | setSecret(?string secret): void |
| `idempotencyKey` | `string` | Required | A random key provided by the client, per unique transfer. Maximum of 50 characters.<br><br>The API supports idempotency for safely retrying requests without accidentally performing the same operation twice. For example, if a request to create a transfer fails due to a network connection error, you can retry the request with the same idempotency key to guarantee that only a single transfer is created.<br><br>**Constraints**: *Maximum Length*: `50` | getIdempotencyKey(): string | setIdempotencyKey(string idempotencyKey): void |
| `accessToken` | `string` | Required | The Plaid `access_token` for the account that will be debited or credited. | getAccessToken(): string | setAccessToken(string accessToken): void |
| `accountId` | `string` | Required | The Plaid `account_id` for the account that will be debited or credited. | getAccountId(): string | setAccountId(string accountId): void |
| `authorizationId` | `string` | Required | Plaid’s unique identifier for a transfer authorization. | getAuthorizationId(): string | setAuthorizationId(string authorizationId): void |
| `type` | [`string(TransferType1)`](../../doc/models/transfer-type-1.md) | Required | The type of transfer. This will be either `debit` or `credit`.  A `debit` indicates a transfer of money into the origination account; a `credit` indicates a transfer of money out of the origination account. | getType(): string | setType(string type): void |
| `network` | [`string(TransferNetwork)`](../../doc/models/transfer-network.md) | Required | The network or rails used for the transfer. Valid options are `ach` or `same-day-ach`. | getNetwork(): string | setNetwork(string network): void |
| `amount` | `string` | Required | The amount of the transfer (decimal string with two digits of precision e.g. “10.00”). | getAmount(): string | setAmount(string amount): void |
| `description` | `string` | Required | The transfer description. Maximum of 10 characters.<br><br>**Constraints**: *Maximum Length*: `10` | getDescription(): string | setDescription(string description): void |
| `achClass` | [`string(AchClass)`](../../doc/models/ach-class.md) | Required | Specifies the use case of the transfer.  Required for transfers on an ACH network.<br><br>`"arc"` - Accounts Receivable Entry<br><br>`"cbr`" - Cross Border Entry<br><br>`"ccd"` - Corporate Credit or Debit - fund transfer between two corporate bank accounts<br><br>`"cie"` - Customer Initiated Entry<br><br>`"cor"` - Automated Notification of Change<br><br>`"ctx"` - Corporate Trade Exchange<br><br>`"iat"` - International<br><br>`"mte"` - Machine Transfer Entry<br><br>`"pbr"` - Cross Border Entry<br><br>`"pop"` - Point-of-Purchase Entry<br><br>`"pos"` - Point-of-Sale Entry<br><br>`"ppd"` - Prearranged Payment or Deposit - the transfer is part of a pre-existing relationship with a consumer, eg. bill payment<br><br>`"rck"` - Re-presented Check Entry<br><br>`"tel"` - Telephone-Initiated Entry<br><br>`"web"` - Internet-Initiated Entry - debits from a consumer’s account where their authorization is obtained over the Internet | getAchClass(): string | setAchClass(string achClass): void |
| `user` | [`TransferUserInRequest`](../../doc/models/transfer-user-in-request.md) | Required | The legal name and other information for the account holder. | getUser(): TransferUserInRequest | setUser(TransferUserInRequest user): void |
| `metadata` | `?array<string,string>` | Optional | The Metadata object is a mapping of client-provided string fields to any string value. The following limitations apply:<br><br>- The JSON values must be Strings (no nested JSON objects allowed)<br>- Only ASCII characters may be used<br>- Maximum of 50 key/value pairs<br>- Maximum key length of 40 characters<br>- Maximum value length of 500 characters | getMetadata(): ?array | setMetadata(?array metadata): void |
| `originationAccountId` | `?string` | Optional | Plaid’s unique identifier for the origination account for this transfer. If you have more than one origination account, this value must be specified. | getOriginationAccountId(): ?string | setOriginationAccountId(?string originationAccountId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "client_id": "client_id8",
  "secret": "secret2",
  "idempotency_key": "idempotency_key2",
  "access_token": "access_token4",
  "account_id": "account_id8",
  "authorization_id": "authorization_id8",
  "type": "debit",
  "network": "ach",
  "amount": "amount8",
  "description": "description6",
  "ach_class": "rck",
  "user": {
    "legal_name": "legal_name8",
    "phone_number": "phone_number2",
    "email_address": "email_address2",
    "address": {
      "street": "street6",
      "city": "city6",
      "region": "region2",
      "postal_code": "postal_code8",
      "country": "country0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "metadata": {
    "key0": "metadata3"
  },
  "origination_account_id": "origination_account_id6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

