
# Connected Application

Describes the connected application for a particular end user.

*This model accepts additional fields of type array.*

## Structure

`ConnectedApplication`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `applicationId` | `string` | Required | This field will map to the application ID that is returned from /item/applications/list, or provided to the institution in an oauth redirect. | getApplicationId(): string | setApplicationId(string applicationId): void |
| `name` | `string` | Required | The name of the application | getName(): string | setName(string name): void |
| `logo` | `?string` | Required | A URL that links to the application logo image (will be deprecated in the future, please use logo_url). | getLogo(): ?string | setLogo(?string logo): void |
| `logoUrl` | `?string` | Required | A URL that links to the application logo image. | getLogoUrl(): ?string | setLogoUrl(?string logoUrl): void |
| `applicationUrl` | `?string` | Required | The URL for the application's website | getApplicationUrl(): ?string | setApplicationUrl(?string applicationUrl): void |
| `reasonForAccess` | `?string` | Required | A string provided by the connected app stating why they use their respective enabled products. | getReasonForAccess(): ?string | setReasonForAccess(?string reasonForAccess): void |
| `createdAt` | `DateTime` | Required | The date this application was linked in [ISO 8601](https://wikipedia.org/wiki/ISO_8601) (YYYY-MM-DD) format in UTC. | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `productDataTypes` | [`string(ProductDataType)[]`](../../doc/models/product-data-type.md) | Required | (Deprecated) A list of enums representing the data collected and products enabled for this connected application. | getProductDataTypes(): array | setProductDataTypes(array productDataTypes): void |
| `scopes` | [`?ScopesNullable`](../../doc/models/scopes-nullable.md) | Optional | - | getScopes(): ?ScopesNullable | setScopes(?ScopesNullable scopes): void |
| `requestedScopes` | [`?RequestedScopes`](../../doc/models/requested-scopes.md) | Optional | Scope of required and optional account features or content from a ConnectedApplication. | getRequestedScopes(): ?RequestedScopes | setRequestedScopes(?RequestedScopes requestedScopes): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "application_id": "application_id8",
  "name": "name2",
  "logo": "logo8",
  "logo_url": "logo_url2",
  "application_url": "application_url2",
  "reason_for_access": "reason_for_access0",
  "created_at": "2020-01-01",
  "product_data_types": [
    "ACCOUNT_BALANCE"
  ],
  "scopes": {
    "product_access": {
      "statements": false,
      "identity": false,
      "auth": false,
      "transactions": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "accounts": [
      {
        "unique_id": "unique_id6",
        "authorized": false,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "unique_id": "unique_id6",
        "authorized": false,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "new_accounts": false,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "requested_scopes": {
    "required_product_access": {
      "statements": false,
      "identity": false,
      "auth": false,
      "transactions": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "optional_product_access": {
      "statements": false,
      "identity": false,
      "auth": false,
      "transactions": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "account_filters": {
      "depository": [
        "depository1",
        "depository2"
      ],
      "credit": [
        "credit2"
      ],
      "loan": [
        "loan9"
      ],
      "investment": [
        "investment1",
        "investment2",
        "investment3"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "account_selection_cardinality": "MULTI_SELECT",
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

