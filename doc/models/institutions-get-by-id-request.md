
# Institutions Get by Id Request

InstitutionsGetByIdRequest defines the request schema for `/institutions/get_by_id`

*This model accepts additional fields of type array.*

## Structure

`InstitutionsGetByIdRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | Your Plaid API `client_id`. The `client_id` is required and may be provided either in the `PLAID-CLIENT-ID` header or as part of a request body. | getClientId(): ?string | setClientId(?string clientId): void |
| `secret` | `?string` | Optional | Your Plaid API `secret`. The `secret` is required and may be provided either in the `PLAID-SECRET` header or as part of a request body. | getSecret(): ?string | setSecret(?string secret): void |
| `institutionId` | `string` | Required | The ID of the institution to get details about | getInstitutionId(): string | setInstitutionId(string institutionId): void |
| `countryCodes` | [`string(CountryCode)[]`](../../doc/models/country-code.md) | Required | Specify an array of Plaid-supported country codes this institution supports, using the ISO-3166-1 alpha-2 country code standard. | getCountryCodes(): array | setCountryCodes(array countryCodes): void |
| `options` | [`?InstitutionsGetByIdRequestOptions`](../../doc/models/institutions-get-by-id-request-options.md) | Optional | Specifies optional parameters for `/institutions/get_by_id`. If provided, must not be `null`. | getOptions(): ?InstitutionsGetByIdRequestOptions | setOptions(?InstitutionsGetByIdRequestOptions options): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "client_id": "client_id6",
  "secret": "secret0",
  "institution_id": "institution_id2",
  "country_codes": [
    "US",
    "GB",
    "ES"
  ],
  "options": {
    "include_optional_metadata": false,
    "include_status": false,
    "include_auth_metadata": false,
    "include_payment_initiation_metadata": false,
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

