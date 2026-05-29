
# Bank Transfer User

The legal name and other information for the account holder.

*This model accepts additional fields of type array.*

## Structure

`BankTransferUser`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `legalName` | `string` | Required | The account holder’s full legal name. If the transfer description is `ccd`, this should be the business name of the account holder. | getLegalName(): string | setLegalName(string legalName): void |
| `emailAddress` | `?string` | Optional | The account holder’s email. | getEmailAddress(): ?string | setEmailAddress(?string emailAddress): void |
| `routingNumber` | `?string` | Optional | The account holder's routing number. This field is only used in response data. Do not provide this field when making requests. | getRoutingNumber(): ?string | setRoutingNumber(?string routingNumber): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "legal_name": "legal_name8",
  "email_address": "email_address8",
  "routing_number": "routing_number4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

