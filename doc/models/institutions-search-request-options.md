
# Institutions Search Request Options

An optional object to filter `/institutions/search` results.

*This model accepts additional fields of type array.*

## Structure

`InstitutionsSearchRequestOptions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `oauth` | `?bool` | Optional | Limit results to institutions with or without OAuth login flows. This is primarily relevant to institutions with European country codes | getOauth(): ?bool | setOauth(?bool oauth): void |
| `includeOptionalMetadata` | `?bool` | Optional | When true, return the institution's homepage URL, logo and primary brand color. | getIncludeOptionalMetadata(): ?bool | setIncludeOptionalMetadata(?bool includeOptionalMetadata): void |
| `includeAuthMetadata` | `?bool` | Optional | When `true`, returns metadata related to the Auth product indicating which auth methods are supported.<br><br>**Default**: `false` | getIncludeAuthMetadata(): ?bool | setIncludeAuthMetadata(?bool includeAuthMetadata): void |
| `includePaymentInitiationMetadata` | `?bool` | Optional | When `true`, returns metadata related to the Payment Initiation product indicating which payment configurations are supported.<br><br>**Default**: `false` | getIncludePaymentInitiationMetadata(): ?bool | setIncludePaymentInitiationMetadata(?bool includePaymentInitiationMetadata): void |
| `paymentInitiation` | [`?InstitutionsSearchPaymentInitiationOptions`](../../doc/models/institutions-search-payment-initiation-options.md) | Optional | Additional options that will be used to filter institutions by various Payment Initiation configurations. | getPaymentInitiation(): ?InstitutionsSearchPaymentInitiationOptions | setPaymentInitiation(?InstitutionsSearchPaymentInitiationOptions paymentInitiation): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "include_auth_metadata": false,
  "include_payment_initiation_metadata": false,
  "oauth": false,
  "include_optional_metadata": false,
  "payment_initiation": {
    "payment_id": "payment_id6",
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

