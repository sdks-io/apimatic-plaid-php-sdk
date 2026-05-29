
# Numbers

Account and bank identifier number data used to configure the test account. All values are optional.

*This model accepts additional fields of type array.*

## Structure

`Numbers`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `account` | `?string` | Optional | Will be used for the account number. | getAccount(): ?string | setAccount(?string account): void |
| `achRouting` | `?string` | Optional | Must be a valid ACH routing number. | getAchRouting(): ?string | setAchRouting(?string achRouting): void |
| `achWireRouting` | `?string` | Optional | Must be a valid wire transfer routing number. | getAchWireRouting(): ?string | setAchWireRouting(?string achWireRouting): void |
| `eftInstitution` | `?string` | Optional | EFT institution number. Must be specified alongside `eft_branch`. | getEftInstitution(): ?string | setEftInstitution(?string eftInstitution): void |
| `eftBranch` | `?string` | Optional | EFT branch number. Must be specified alongside `eft_institution`. | getEftBranch(): ?string | setEftBranch(?string eftBranch): void |
| `internationalBic` | `?string` | Optional | Bank identifier code (BIC). Must be specified alongside `international_iban`. | getInternationalBic(): ?string | setInternationalBic(?string internationalBic): void |
| `internationalIban` | `?string` | Optional | International bank account number (IBAN). If no account number is specified via `account`, will also be used as the account number by default. Must be specified alongside `international_bic`. | getInternationalIban(): ?string | setInternationalIban(?string internationalIban): void |
| `bacsSortCode` | `?string` | Optional | BACS sort code | getBacsSortCode(): ?string | setBacsSortCode(?string bacsSortCode): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account": "account6",
  "ach_routing": "ach_routing6",
  "ach_wire_routing": "ach_wire_routing6",
  "eft_institution": "eft_institution8",
  "eft_branch": "eft_branch0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

