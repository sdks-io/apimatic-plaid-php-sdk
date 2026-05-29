
# Transfer User in Request

The legal name and other information for the account holder.

*This model accepts additional fields of type array.*

## Structure

`TransferUserInRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `legalName` | `string` | Required | The user's legal name. | getLegalName(): string | setLegalName(string legalName): void |
| `phoneNumber` | `?string` | Optional | The user's phone number. | getPhoneNumber(): ?string | setPhoneNumber(?string phoneNumber): void |
| `emailAddress` | `?string` | Optional | The user's email address. | getEmailAddress(): ?string | setEmailAddress(?string emailAddress): void |
| `address` | [`?TransferUserAddressInRequest`](../../doc/models/transfer-user-address-in-request.md) | Optional | The address associated with the account holder. | getAddress(): ?TransferUserAddressInRequest | setAddress(?TransferUserAddressInRequest address): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "legal_name": "legal_name2",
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
}
```

