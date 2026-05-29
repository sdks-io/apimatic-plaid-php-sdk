
# Link Token Create Request Deposit Switch

Specifies options for initializing Link for use with the Deposit Switch (beta) product. This field is required if `deposit_switch` is included in the `products` array.

*This model accepts additional fields of type array.*

## Structure

`LinkTokenCreateRequestDepositSwitch`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `depositSwitchId` | `string` | Required | The `deposit_switch_id` provided by the `/deposit_switch/create` endpoint. | getDepositSwitchId(): string | setDepositSwitchId(string depositSwitchId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "deposit_switch_id": "deposit_switch_id0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

