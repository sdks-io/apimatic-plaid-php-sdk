
# Link Token Create Request Income Verification

Specifies options for initializing Link for use with the Income (beta) product. This field is required if `income_verification` is included in the `products` array.

*This model accepts additional fields of type array.*

## Structure

`LinkTokenCreateRequestIncomeVerification`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `incomeVerificationId` | `string` | Required | The `income_verification_id` of the verification instance, as provided by `/income/verification/create`. | getIncomeVerificationId(): string | setIncomeVerificationId(string incomeVerificationId): void |
| `assetReportId` | `?string` | Optional | The `asset_report_id` of an asset report associated with the user, as provided by `/asset_report/create`. Providing an `asset_report_id` is optional and can be used to verify the user through a streamlined flow. If provided, the bank linking flow will be skipped. | getAssetReportId(): ?string | setAssetReportId(?string assetReportId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "income_verification_id": "income_verification_id2",
  "asset_report_id": "asset_report_id6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

