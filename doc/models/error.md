
# Error

We use standard HTTP response codes for success and failure notifications, and our errors are further classified by `error_type`. In general, 200 HTTP codes correspond to success, 40X codes are for developer- or user-related failures, and 50X codes are for Plaid-related issues.  Error fields will be `null` if no error has occurred.

*This model accepts additional fields of type array.*

## Structure

`Error`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `errorType` | [`string(ErrorType)`](../../doc/models/error-type.md) | Required | A broad categorization of the error. Safe for programatic use. | getErrorType(): string | setErrorType(string errorType): void |
| `errorCode` | `string` | Required | The particular error code. Safe for programmatic use. | getErrorCode(): string | setErrorCode(string errorCode): void |
| `errorMessage` | `string` | Required | A developer-friendly representation of the error code. This may change over time and is not safe for programmatic use. | getErrorMessage(): string | setErrorMessage(string errorMessage): void |
| `displayMessage` | `?string` | Required | A user-friendly representation of the error code. `null` if the error is not related to user action.<br><br>This may change over time and is not safe for programmatic use. | getDisplayMessage(): ?string | setDisplayMessage(?string displayMessage): void |
| `requestId` | `?string` | Optional | A unique ID identifying the request, to be used for troubleshooting purposes. This field will be omitted in errors provided by webhooks. | getRequestId(): ?string | setRequestId(?string requestId): void |
| `causes` | `?(array[])` | Optional | In the Assets product, a request can pertain to more than one Item. If an error is returned for such a request, `causes` will return an array of errors containing a breakdown of these errors on the individual Item level, if any can be identified.<br><br>`causes` will only be provided for the `error_type` `ASSET_REPORT_ERROR`. | getCauses(): ?array | setCauses(?array causes): void |
| `status` | `?float` | Optional | The HTTP status code associated with the error. This will only be returned in the response body when the error information is provided via a webhook. | getStatus(): ?float | setStatus(?float status): void |
| `documentationUrl` | `?string` | Optional | The URL of a Plaid documentation page with more information about the error | getDocumentationUrl(): ?string | setDocumentationUrl(?string documentationUrl): void |
| `suggestedAction` | `?string` | Optional | Suggested steps for resolving the error | getSuggestedAction(): ?string | setSuggestedAction(?string suggestedAction): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "error_type": "PAYMENT_ERROR",
  "error_code": "error_code6",
  "error_message": "error_message6",
  "display_message": "display_message8",
  "request_id": "request_id4",
  "causes": [
    {
      "key1": "val1",
      "key2": "val2"
    },
    {
      "key1": "val1",
      "key2": "val2"
    },
    {
      "key1": "val1",
      "key2": "val2"
    }
  ],
  "status": 45.24,
  "documentation_url": "documentation_url6",
  "suggested_action": "suggested_action0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

