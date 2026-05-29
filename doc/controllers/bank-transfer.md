# Bank Transfer

```php
$bankTransferApi = $client->getBankTransferApi();
```

## Class Name

`BankTransferApi`

## Methods

* [Bank Transfer Cancel](../../doc/controllers/bank-transfer.md#bank-transfer-cancel)
* [Bank Transfer Sweep Get](../../doc/controllers/bank-transfer.md#bank-transfer-sweep-get)
* [Bank Transfer List](../../doc/controllers/bank-transfer.md#bank-transfer-list)
* [Bank Transfer Event Sync](../../doc/controllers/bank-transfer.md#bank-transfer-event-sync)
* [Bank Transfer Migrate Account](../../doc/controllers/bank-transfer.md#bank-transfer-migrate-account)
* [Bank Transfer Create](../../doc/controllers/bank-transfer.md#bank-transfer-create)
* [Bank Transfer Sweep List](../../doc/controllers/bank-transfer.md#bank-transfer-sweep-list)
* [Bank Transfer Event List](../../doc/controllers/bank-transfer.md#bank-transfer-event-list)
* [Bank Transfer Get](../../doc/controllers/bank-transfer.md#bank-transfer-get)
* [Bank Transfer Balance Get](../../doc/controllers/bank-transfer.md#bank-transfer-balance-get)


# Bank Transfer Cancel

Use the `/bank_transfer/cancel` endpoint to cancel a bank transfer.  A transfer is eligible for cancelation if the `cancellable` property returned by `/bank_transfer/get` is `true`.

Find out more here: [/api/products#bank_transfercancel](/api/products#bank_transfercancel)

```php
function bankTransferCancel(BankTransferCancelRequest $body): ApiResponse
```

## Authentication

This endpoint requires [PLAID-CLIENT-ID](../../doc/auth/custom-header-signature.md) **AND** [PLAID-SECRET](../../doc/auth/custom-header-signature-1.md) **AND** [Plaid-Version](../../doc/auth/custom-header-signature-2.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`BankTransferCancelRequest`](../../doc/models/bank-transfer-cancel-request.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BankTransferCancelResponse`](../../doc/models/bank-transfer-cancel-response.md).

## Example Usage

```php
$body = BankTransferCancelRequestBuilder::init(
    'bank_transfer_id8'
)->build();

$bankTransferApi = $client->getBankTransferApi();
$apiResponse = $bankTransferApi->bankTransferCancel($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BankTransferCancelResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "request_id": "saKrIBuEB9qJZno"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Error response | [`ErrorErrorException`](../../doc/models/error-error-exception.md) |


# Bank Transfer Sweep Get

The `/bank_transfer/sweep/get` endpoint fetches information about the sweep corresponding to the given `sweep_id`.

Find out more here: [/api/products#bank_transfersweepget](/api/products#bank_transfersweepget)

```php
function bankTransferSweepGet(BankTransferSweepGetRequest $body): ApiResponse
```

## Authentication

This endpoint requires [PLAID-CLIENT-ID](../../doc/auth/custom-header-signature.md) **AND** [PLAID-SECRET](../../doc/auth/custom-header-signature-1.md) **AND** [Plaid-Version](../../doc/auth/custom-header-signature-2.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`BankTransferSweepGetRequest`](../../doc/models/bank-transfer-sweep-get-request.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BankTransferSweepGetResponse`](../../doc/models/bank-transfer-sweep-get-response.md).

## Example Usage

```php
$body = BankTransferSweepGetRequestBuilder::init(
    118
)->build();

$bankTransferApi = $client->getBankTransferApi();
$apiResponse = $bankTransferApi->bankTransferSweepGet($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BankTransferSweepGetResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "sweep": {
    "id": 0,
    "transfer_id": "460cbe92-2dcc-8eae-5ad6-b37d0ec90fd9",
    "created_at": "2020-08-06T17:27:15Z",
    "amount": "12.34",
    "iso_currency_code": "USD",
    "sweep_account": {
      "account_number": "123456789",
      "routing_number": "111111111"
    }
  },
  "request_id": "saKrIBuEB9qJZno"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Error response | [`ErrorErrorException`](../../doc/models/error-error-exception.md) |


# Bank Transfer List

Use the `/bank_transfer/list` endpoint to see a list of all your bank transfers and their statuses. Results are paginated; use the `count` and `offset` query parameters to retrieve the desired bank transfers.

Find out more here: [/api/products#bank_transferlist](/api/products#bank_transferlist)

```php
function bankTransferList(BankTransferListRequest $body): ApiResponse
```

## Authentication

This endpoint requires [PLAID-CLIENT-ID](../../doc/auth/custom-header-signature.md) **AND** [PLAID-SECRET](../../doc/auth/custom-header-signature-1.md) **AND** [Plaid-Version](../../doc/auth/custom-header-signature-2.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`BankTransferListRequest`](../../doc/models/bank-transfer-list-request.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BankTransferListResponse`](../../doc/models/bank-transfer-list-response.md).

## Example Usage

```php
$body = BankTransferListRequestBuilder::init()
    ->count(25)
    ->offset(0)
    ->build();

$bankTransferApi = $client->getBankTransferApi();
$apiResponse = $bankTransferApi->bankTransferList($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BankTransferListResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "bank_transfers": [
    {
      "account_id": "6qL6lWoQkAfNE3mB8Kk5tAnvpX81qefrvvl7B",
      "ach_class": "ppd",
      "amount": "12.34",
      "cancellable": true,
      "created": "2020-08-06T17:27:15Z",
      "custom_tag": "my tag",
      "description": "Testing2",
      "direction": "outbound",
      "failure_reason": {
        "ach_return_code": "R13",
        "description": "Invalid ACH routing number"
      },
      "id": "460cbe92-2dcc-8eae-5ad6-b37d0ec90fd9",
      "iso_currency_code": "USD",
      "metadata": {
        "key1": "value1",
        "key2": "value2"
      },
      "network": "ach",
      "origination_account_id": "11111111-1111-1111-1111-111111111111",
      "status": "pending",
      "type": "credit",
      "user": {
        "email_address": "plaid@plaid.com",
        "legal_name": "John Smith",
        "routing_number": "111111111"
      }
    }
  ],
  "request_id": "saKrIBuEB9qJZno"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Error response | [`ErrorErrorException`](../../doc/models/error-error-exception.md) |


# Bank Transfer Event Sync

`/bank_transfer/event/sync` allows you to request up to the next 25 bank transfer events that happened after a specific `event_id`. Use the `/bank_transfer/event/sync` endpoint to guarantee you have seen all bank transfer events.

Find out more here: [/api/products#bank_transfereventsync](/api/products#bank_transfereventsync)

```php
function bankTransferEventSync(BankTransferEventSyncRequest $body): ApiResponse
```

## Authentication

This endpoint requires [PLAID-CLIENT-ID](../../doc/auth/custom-header-signature.md) **AND** [PLAID-SECRET](../../doc/auth/custom-header-signature-1.md) **AND** [Plaid-Version](../../doc/auth/custom-header-signature-2.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`BankTransferEventSyncRequest`](../../doc/models/bank-transfer-event-sync-request.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BankTransferEventSyncResponse`](../../doc/models/bank-transfer-event-sync-response.md).

## Example Usage

```php
$body = BankTransferEventSyncRequestBuilder::init(
    50
)
    ->count(25)
    ->build();

$bankTransferApi = $client->getBankTransferApi();
$apiResponse = $bankTransferApi->bankTransferEventSync($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BankTransferEventSyncResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Error response | [`ErrorErrorException`](../../doc/models/error-error-exception.md) |


# Bank Transfer Migrate Account

As an alternative to adding Items via Link, you can also use the `/bank_transfer/migrate_account` endpoint to migrate known account and routing numbers to Plaid Items.  Note that Items created in this way are not compatible with endpoints for other products, such as `/accounts/balance/get`, and can only be used with Bank Transfer endpoints.  If you require access to other endpoints, create the Item through Link instead.  Access to `/bank_transfer/migrate_account` is not enabled by default; to obtain access, contact your Plaid Account Manager.

Find out more here: [/api/products#bank_transfermigrate_account](/api/products#bank_transfermigrate_account)

```php
function bankTransferMigrateAccount(BankTransferMigrateAccountRequest $body): ApiResponse
```

## Authentication

This endpoint requires [PLAID-CLIENT-ID](../../doc/auth/custom-header-signature.md) **AND** [PLAID-SECRET](../../doc/auth/custom-header-signature-1.md) **AND** [Plaid-Version](../../doc/auth/custom-header-signature-2.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`BankTransferMigrateAccountRequest`](../../doc/models/bank-transfer-migrate-account-request.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BankTransferMigrateAccountResponse`](../../doc/models/bank-transfer-migrate-account-response.md).

## Example Usage

```php
$body = BankTransferMigrateAccountRequestBuilder::init(
    'account_number4',
    'routing_number0',
    'account_type8'
)->build();

$bankTransferApi = $client->getBankTransferApi();
$apiResponse = $bankTransferApi->bankTransferMigrateAccount($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BankTransferMigrateAccountResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "access_token": "access-sandbox-435beced-94e8-4df3-a181-1dde1cfa19f0",
  "account_id": "zvyDgbeeDluZ43AJP6m5fAxDlgoZXDuoy5gjN",
  "request_id": "mdqfuVxeoza6mhu"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Error response | [`ErrorErrorException`](../../doc/models/error-error-exception.md) |


# Bank Transfer Create

Use the `/bank_transfer/create` endpoint to initiate a new bank transfer.

Find out more here: [/api/products#bank_transfercreate](/api/products#bank_transfercreate)

```php
function bankTransferCreate(BankTransferCreateRequest $body): ApiResponse
```

## Authentication

This endpoint requires [PLAID-CLIENT-ID](../../doc/auth/custom-header-signature.md) **AND** [PLAID-SECRET](../../doc/auth/custom-header-signature-1.md) **AND** [Plaid-Version](../../doc/auth/custom-header-signature-2.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`BankTransferCreateRequest`](../../doc/models/bank-transfer-create-request.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BankTransferCreateResponse`](../../doc/models/bank-transfer-create-response.md).

## Example Usage

```php
$body = BankTransferCreateRequestBuilder::init(
    'idempotency_key2',
    'access_token4',
    'account_id8',
    BankTransferType::DEBIT,
    BankTransferNetwork::SAMEDAYACH,
    'amount8',
    'iso_currency_code0',
    'description4',
    BankTransferUserBuilder::init(
        'legal_name8'
    )->build()
)->build();

$bankTransferApi = $client->getBankTransferApi();
$apiResponse = $bankTransferApi->bankTransferCreate($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BankTransferCreateResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Error response | [`ErrorErrorException`](../../doc/models/error-error-exception.md) |


# Bank Transfer Sweep List

The `/bank_transfer/sweep/list` endpoint fetches information about the sweeps matching the given filters.

Find out more here: [/api/products#bank_transfersweeplist](/api/products#bank_transfersweeplist)

```php
function bankTransferSweepList(BankTransferSweepListRequest $body): ApiResponse
```

## Authentication

This endpoint requires [PLAID-CLIENT-ID](../../doc/auth/custom-header-signature.md) **AND** [PLAID-SECRET](../../doc/auth/custom-header-signature-1.md) **AND** [Plaid-Version](../../doc/auth/custom-header-signature-2.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`BankTransferSweepListRequest`](../../doc/models/bank-transfer-sweep-list-request.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BankTransferSweepListResponse`](../../doc/models/bank-transfer-sweep-list-response.md).

## Example Usage

```php
$body = BankTransferSweepListRequestBuilder::init()
    ->count(25)
    ->build();

$bankTransferApi = $client->getBankTransferApi();
$apiResponse = $bankTransferApi->bankTransferSweepList($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BankTransferSweepListResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "sweeps": [
    {
      "id": 0,
      "transfer_id": "460cbe92-2dcc-8eae-5ad6-b37d0ec90fd9",
      "created_at": "2020-08-06T17:27:15Z",
      "amount": "12.34",
      "iso_currency_code": "USD",
      "sweep_account": {
        "account_number": "123456789",
        "routing_number": "111111111"
      }
    }
  ],
  "request_id": "saKrIBuEB9qJZno"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Error response | [`ErrorErrorException`](../../doc/models/error-error-exception.md) |


# Bank Transfer Event List

Use the `/bank_transfer/event/list` endpoint to get a list of bank transfer events based on specified filter criteria.

Find out more here: [/api/products#bank_transfereventlist](/api/products#bank_transfereventlist)

```php
function bankTransferEventList(BankTransferEventListRequest $body): ApiResponse
```

## Authentication

This endpoint requires [PLAID-CLIENT-ID](../../doc/auth/custom-header-signature.md) **AND** [PLAID-SECRET](../../doc/auth/custom-header-signature-1.md) **AND** [Plaid-Version](../../doc/auth/custom-header-signature-2.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`BankTransferEventListRequest`](../../doc/models/bank-transfer-event-list-request.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BankTransferEventListResponse`](../../doc/models/bank-transfer-event-list-response.md).

## Example Usage

```php
$body = BankTransferEventListRequestBuilder::init()
    ->count(25)
    ->offset(0)
    ->build();

$bankTransferApi = $client->getBankTransferApi();
$apiResponse = $bankTransferApi->bankTransferEventList($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BankTransferEventListResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Error response | [`ErrorErrorException`](../../doc/models/error-error-exception.md) |


# Bank Transfer Get

The `/bank_transfer/get` fetches information about the bank transfer corresponding to the given `bank_transfer_id`.

Find out more here: [/api/products#bank_transferget](/api/products#bank_transferget)

```php
function bankTransferGet(BankTransferGetRequest $body): ApiResponse
```

## Authentication

This endpoint requires [PLAID-CLIENT-ID](../../doc/auth/custom-header-signature.md) **AND** [PLAID-SECRET](../../doc/auth/custom-header-signature-1.md) **AND** [Plaid-Version](../../doc/auth/custom-header-signature-2.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`BankTransferGetRequest`](../../doc/models/bank-transfer-get-request.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BankTransferGetResponse`](../../doc/models/bank-transfer-get-response.md).

## Example Usage

```php
$body = BankTransferGetRequestBuilder::init(
    'bank_transfer_id8'
)->build();

$bankTransferApi = $client->getBankTransferApi();
$apiResponse = $bankTransferApi->bankTransferGet($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BankTransferGetResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "bank_transfer": {
    "account_id": "6qL6lWoQkAfNE3mB8Kk5tAnvpX81qefrvvl7B",
    "ach_class": "ppd",
    "amount": "12.34",
    "cancellable": true,
    "created": "2020-08-06T17:27:15Z",
    "custom_tag": "my tag",
    "description": "Testing2",
    "direction": "outbound",
    "failure_reason": {
      "ach_return_code": "R13",
      "description": "Invalid ACH routing number"
    },
    "id": "460cbe92-2dcc-8eae-5ad6-b37d0ec90fd9",
    "iso_currency_code": "USD",
    "metadata": {
      "key1": "value1",
      "key2": "value2"
    },
    "network": "ach",
    "origination_account_id": "11111111-1111-1111-1111-111111111111",
    "status": "pending",
    "type": "credit",
    "user": {
      "email_address": "plaid@plaid.com",
      "legal_name": "John Smith",
      "routing_number": "111111111"
    }
  },
  "request_id": "saKrIBuEB9qJZno"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Error response | [`ErrorErrorException`](../../doc/models/error-error-exception.md) |


# Bank Transfer Balance Get

Use the `/bank_transfer/balance/get` endpoint to see the available balance in your bank transfer account. Debit transfers increase this balance once their status is posted. Credit transfers decrease this balance when they are created.

The transactable balance shows the amount in your account that you are able to use for transfers, and is essentially your available balance minus your minimum balance.

Note that this endpoint can only be used with FBO accounts, when using Bank Transfers in the Full Service configuration. It cannot be used on your own account when using Bank Transfers in the BTS Platform configuration.

Find out more here: [/api/products#bank_transferbalanceget](/api/products#bank_transferbalanceget)

```php
function bankTransferBalanceGet(BankTransferBalanceGetRequest $body): ApiResponse
```

## Authentication

This endpoint requires [PLAID-CLIENT-ID](../../doc/auth/custom-header-signature.md) **AND** [PLAID-SECRET](../../doc/auth/custom-header-signature-1.md) **AND** [Plaid-Version](../../doc/auth/custom-header-signature-2.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`BankTransferBalanceGetRequest`](../../doc/models/bank-transfer-balance-get-request.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BankTransferBalanceGetResponse`](../../doc/models/bank-transfer-balance-get-response.md).

## Example Usage

```php
$body = BankTransferBalanceGetRequestBuilder::init()->build();

$bankTransferApi = $client->getBankTransferApi();
$apiResponse = $bankTransferApi->bankTransferBalanceGet($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BankTransferBalanceGetResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "balance": {
    "available": "1721.70",
    "transactable": "721.70"
  },
  "origination_account_id": "11111111-1111-1111-1111-111111111111",
  "request_id": "mdqfuVxeoza6mhu"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Error response | [`ErrorErrorException`](../../doc/models/error-error-exception.md) |

