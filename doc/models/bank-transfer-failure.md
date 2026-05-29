
# Bank Transfer Failure

The failure reason if the type of this transfer is `"failed"` or `"reversed"`. Null value otherwise.

*This model accepts additional fields of type array.*

## Structure

`BankTransferFailure`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `achReturnCode` | `?string` | Optional | The ACH return code, e.g. `R01`.  A return code will be provided if and only if the transfer status is `reversed`. For a full listing of ACH return codes, see [Bank Transfers errors](https://plaid.com/docs/errors/bank-transfers/#ach-return-codes). | getAchReturnCode(): ?string | setAchReturnCode(?string achReturnCode): void |
| `description` | `?string` | Optional | A human-readable description of the reason for the failure or reversal. | getDescription(): ?string | setDescription(?string description): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "ach_return_code": "ach_return_code0",
  "description": "description6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

