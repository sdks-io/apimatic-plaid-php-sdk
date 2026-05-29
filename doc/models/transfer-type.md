
# Transfer Type

Activity that modifies a position, but not through buy/sell activity e.g. options exercise, portfolio transfer

*This model accepts additional fields of type array.*

## Structure

`TransferType`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `assignment` | `?string` | Optional | Assignment of short option holding | getAssignment(): ?string | setAssignment(?string assignment): void |
| `adjustment` | `?string` | Optional | Increase or decrease in quantity of item | getAdjustment(): ?string | setAdjustment(?string adjustment): void |
| `exercise` | `?string` | Optional | Exercise of an option or warrant contract | getExercise(): ?string | setExercise(?string exercise): void |
| `expire` | `?string` | Optional | Expiration of an option or warrant contract | getExpire(): ?string | setExpire(?string expire): void |
| `merger` | `?string` | Optional | Stock exchanged at a pre-defined ratio as part of a merger between companies | getMerger(): ?string | setMerger(?string merger): void |
| `spinOff` | `?string` | Optional | Inflow of stock from spin-off transaction of an existing holding | getSpinOff(): ?string | setSpinOff(?string spinOff): void |
| `split` | `?string` | Optional | Inflow of stock from a forward split of an existing holding | getSplit(): ?string | setSplit(?string split): void |
| `transfer` | `?string` | Optional | Movement of assets into or out of an account | getTransfer(): ?string | setTransfer(?string transfer): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "assignment": "assignment8",
  "adjustment": "adjustment6",
  "exercise": "exercise4",
  "expire": "expire4",
  "merger": "merger2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

