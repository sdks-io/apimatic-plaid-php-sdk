# Investments

```php
$investmentsApi = $client->getInvestmentsApi();
```

## Class Name

`InvestmentsApi`

## Methods

* [Investments Transactions Get](../../doc/controllers/investments.md#investments-transactions-get)
* [Investments Holdings Get](../../doc/controllers/investments.md#investments-holdings-get)


# Investments Transactions Get

The `/investments/transactions/get` endpoint allows developers to retrieve user-authorized transaction data for investment accounts.

Transactions are returned in reverse-chronological order, and the sequence of transaction ordering is stable and will not shift.

Due to the potentially large number of investment transactions associated with an Item, results are paginated. Manipulate the count and offset parameters in conjunction with the `total_investment_transactions` response body field to fetch all available investment transactions.

Find out more here: [/api/products/#investmentstransactionsget](/api/products/#investmentstransactionsget)

```php
function investmentsTransactionsGet(InvestmentsTransactionsGetRequest $body): ApiResponse
```

## Authentication

This endpoint requires [PLAID-CLIENT-ID](../../doc/auth/custom-header-signature.md) **AND** [PLAID-SECRET](../../doc/auth/custom-header-signature-1.md) **AND** [Plaid-Version](../../doc/auth/custom-header-signature-2.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`InvestmentsTransactionsGetRequest`](../../doc/models/investments-transactions-get-request.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InvestmentsTransactionsGetResponse`](../../doc/models/investments-transactions-get-response.md).

## Example Usage

```php
$body = InvestmentsTransactionsGetRequestBuilder::init(
    'access_token4',
    DateTimeHelper::fromSimpleDateRequired('2016-03-13'),
    DateTimeHelper::fromSimpleDateRequired('2016-03-13')
)->build();

$investmentsApi = $client->getInvestmentsApi();
$apiResponse = $investmentsApi->investmentsTransactionsGet($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'InvestmentsTransactionsGetResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Investments Holdings Get

The `/investments/holdings/get` endpoint allows developers to receive user-authorized stock position data for `investment`-type accounts.

Find out more here: [/api/products/#investmentsholdingsget](/api/products/#investmentsholdingsget)

```php
function investmentsHoldingsGet(InvestmentsHoldingsGetRequest $body): ApiResponse
```

## Authentication

This endpoint requires [PLAID-CLIENT-ID](../../doc/auth/custom-header-signature.md) **AND** [PLAID-SECRET](../../doc/auth/custom-header-signature-1.md) **AND** [Plaid-Version](../../doc/auth/custom-header-signature-2.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`InvestmentsHoldingsGetRequest`](../../doc/models/investments-holdings-get-request.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InvestmentsHoldingsGetResponse`](../../doc/models/investments-holdings-get-response.md).

## Example Usage

```php
$body = InvestmentsHoldingsGetRequestBuilder::init(
    'access_token4'
)->build();

$investmentsApi = $client->getInvestmentsApi();
$apiResponse = $investmentsApi->investmentsHoldingsGet($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'InvestmentsHoldingsGetResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

