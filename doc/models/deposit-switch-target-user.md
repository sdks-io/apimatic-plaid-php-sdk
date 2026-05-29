
# Deposit Switch Target User

*This model accepts additional fields of type array.*

## Structure

`DepositSwitchTargetUser`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `givenName` | `string` | Required | The given name (first name) of the user. | getGivenName(): string | setGivenName(string givenName): void |
| `familyName` | `string` | Required | The family name (last name) of the user. | getFamilyName(): string | setFamilyName(string familyName): void |
| `phone` | `string` | Required | The phone number of the user. The endpoint can accept a variety of phone number formats, including E.164. | getPhone(): string | setPhone(string phone): void |
| `email` | `string` | Required | The email address of the user. | getEmail(): string | setEmail(string email): void |
| `address` | [`?DepositSwitchAddressData`](../../doc/models/deposit-switch-address-data.md) | Optional | The user's address. | getAddress(): ?DepositSwitchAddressData | setAddress(?DepositSwitchAddressData address): void |
| `taxPayerId` | `?string` | Optional | The taxpayer ID of the user, generally their SSN, EIN, or TIN. | getTaxPayerId(): ?string | setTaxPayerId(?string taxPayerId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "given_name": "given_name8",
  "family_name": "family_name0",
  "phone": "phone4",
  "email": "email0",
  "address": {
    "city": "city6",
    "region": "region2",
    "street": "street6",
    "postal_code": "postal_code8",
    "country": "country0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "tax_payer_id": "tax_payer_id4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

