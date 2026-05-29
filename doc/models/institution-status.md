
# Institution Status

The status of an institution is determined by the health of its Item logins, Transactions updates, Investments updates, Liabilities updates, Auth requests, Balance requests, Identity requests, Investments requests, and Liabilities requests. A login attempt is conducted during the initial Item add in Link. If there is not enough traffic to accurately calculate an institution's status, Plaid will return null rather than potentially inaccurate data.

Institution status is accessible in the Dashboard and via the API using the `/institutions/get_by_id` endpoint with the `include_status` option set to true. Note that institution status is not available in the Sandbox environment.

*This model accepts additional fields of type array.*

## Structure

`InstitutionStatus`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `itemLogins` | [`ProductStatus`](../../doc/models/product-status.md) | Required | A representation of the status health of a request type. Auth requests, Balance requests, Identity requests, Investments requests, Liabilities requests, Transactions updates, Investments updates, Liabilities updates, and Item logins each have their own status object. | getItemLogins(): ProductStatus | setItemLogins(ProductStatus itemLogins): void |
| `transactionsUpdates` | [`ProductStatus`](../../doc/models/product-status.md) | Required | A representation of the status health of a request type. Auth requests, Balance requests, Identity requests, Investments requests, Liabilities requests, Transactions updates, Investments updates, Liabilities updates, and Item logins each have their own status object. | getTransactionsUpdates(): ProductStatus | setTransactionsUpdates(ProductStatus transactionsUpdates): void |
| `auth` | [`ProductStatus`](../../doc/models/product-status.md) | Required | A representation of the status health of a request type. Auth requests, Balance requests, Identity requests, Investments requests, Liabilities requests, Transactions updates, Investments updates, Liabilities updates, and Item logins each have their own status object. | getAuth(): ProductStatus | setAuth(ProductStatus auth): void |
| `balance` | [`ProductStatus`](../../doc/models/product-status.md) | Required | A representation of the status health of a request type. Auth requests, Balance requests, Identity requests, Investments requests, Liabilities requests, Transactions updates, Investments updates, Liabilities updates, and Item logins each have their own status object. | getBalance(): ProductStatus | setBalance(ProductStatus balance): void |
| `identity` | [`ProductStatus`](../../doc/models/product-status.md) | Required | A representation of the status health of a request type. Auth requests, Balance requests, Identity requests, Investments requests, Liabilities requests, Transactions updates, Investments updates, Liabilities updates, and Item logins each have their own status object. | getIdentity(): ProductStatus | setIdentity(ProductStatus identity): void |
| `investmentsUpdates` | [`ProductStatus`](../../doc/models/product-status.md) | Required | A representation of the status health of a request type. Auth requests, Balance requests, Identity requests, Investments requests, Liabilities requests, Transactions updates, Investments updates, Liabilities updates, and Item logins each have their own status object. | getInvestmentsUpdates(): ProductStatus | setInvestmentsUpdates(ProductStatus investmentsUpdates): void |
| `liabilitiesUpdates` | [`?ProductStatus`](../../doc/models/product-status.md) | Optional | A representation of the status health of a request type. Auth requests, Balance requests, Identity requests, Investments requests, Liabilities requests, Transactions updates, Investments updates, Liabilities updates, and Item logins each have their own status object. | getLiabilitiesUpdates(): ?ProductStatus | setLiabilitiesUpdates(?ProductStatus liabilitiesUpdates): void |
| `liabilities` | [`?ProductStatus`](../../doc/models/product-status.md) | Optional | A representation of the status health of a request type. Auth requests, Balance requests, Identity requests, Investments requests, Liabilities requests, Transactions updates, Investments updates, Liabilities updates, and Item logins each have their own status object. | getLiabilities(): ?ProductStatus | setLiabilities(?ProductStatus liabilities): void |
| `investments` | [`?ProductStatus`](../../doc/models/product-status.md) | Optional | A representation of the status health of a request type. Auth requests, Balance requests, Identity requests, Investments requests, Liabilities requests, Transactions updates, Investments updates, Liabilities updates, and Item logins each have their own status object. | getInvestments(): ?ProductStatus | setInvestments(?ProductStatus investments): void |
| `healthIncidents` | [`?(HealthIncident[])`](../../doc/models/health-incident.md) | Optional | Details of recent health incidents associated with the institution. | getHealthIncidents(): ?array | setHealthIncidents(?array healthIncidents): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "item_logins": {
    "status": "HEALTHY",
    "last_status_change": "2016-03-13T12:52:32.123Z",
    "breakdown": {
      "success": 164.84,
      "error_plaid": 201.78,
      "error_institution": 35.5,
      "refresh_interval": "NORMAL",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "transactions_updates": {
    "status": "DOWN",
    "last_status_change": "2016-03-13T12:52:32.123Z",
    "breakdown": {
      "success": 164.84,
      "error_plaid": 201.78,
      "error_institution": 35.5,
      "refresh_interval": "NORMAL",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "auth": {
    "status": "DEGRADED",
    "last_status_change": "2016-03-13T12:52:32.123Z",
    "breakdown": {
      "success": 164.84,
      "error_plaid": 201.78,
      "error_institution": 35.5,
      "refresh_interval": "NORMAL",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "balance": {
    "status": "DOWN",
    "last_status_change": "2016-03-13T12:52:32.123Z",
    "breakdown": {
      "success": 164.84,
      "error_plaid": 201.78,
      "error_institution": 35.5,
      "refresh_interval": "NORMAL",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "identity": {
    "status": "DEGRADED",
    "last_status_change": "2016-03-13T12:52:32.123Z",
    "breakdown": {
      "success": 164.84,
      "error_plaid": 201.78,
      "error_institution": 35.5,
      "refresh_interval": "NORMAL",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "investments_updates": {
    "status": "DEGRADED",
    "last_status_change": "2016-03-13T12:52:32.123Z",
    "breakdown": {
      "success": 164.84,
      "error_plaid": 201.78,
      "error_institution": 35.5,
      "refresh_interval": "NORMAL",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "liabilities_updates": {
    "status": "HEALTHY",
    "last_status_change": "2016-03-13T12:52:32.123Z",
    "breakdown": {
      "success": 164.84,
      "error_plaid": 201.78,
      "error_institution": 35.5,
      "refresh_interval": "NORMAL",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "liabilities": {
    "status": "DEGRADED",
    "last_status_change": "2016-03-13T12:52:32.123Z",
    "breakdown": {
      "success": 164.84,
      "error_plaid": 201.78,
      "error_institution": 35.5,
      "refresh_interval": "NORMAL",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "investments": {
    "status": "DOWN",
    "last_status_change": "2016-03-13T12:52:32.123Z",
    "breakdown": {
      "success": 164.84,
      "error_plaid": 201.78,
      "error_institution": 35.5,
      "refresh_interval": "NORMAL",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "health_incidents": [
    {
      "start_date": "2016-03-13T12:52:32.123Z",
      "end_date": "2016-03-13T12:52:32.123Z",
      "title": "title8",
      "incident_updates": [
        {
          "description": "description2",
          "status": "UNKNOWN",
          "updated_date": "2016-03-13T12:52:32.123Z",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "description": "description2",
          "status": "UNKNOWN",
          "updated_date": "2016-03-13T12:52:32.123Z",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "description": "description2",
          "status": "UNKNOWN",
          "updated_date": "2016-03-13T12:52:32.123Z",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

