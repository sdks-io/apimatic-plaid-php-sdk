# Application

```php
$applicationApi = $client->getApplicationApi();
```

## Class Name

`ApplicationApi`


# Application Get

Allows financial institutions to retrieve information about Plaid clients for the purpose of building control-tower experiences

```php
function applicationGet(ApplicationGetRequest $body): ApiResponse
```

## Authentication

This endpoint requires [PLAID-CLIENT-ID](../../doc/auth/custom-header-signature.md) **AND** [PLAID-SECRET](../../doc/auth/custom-header-signature-1.md) **AND** [Plaid-Version](../../doc/auth/custom-header-signature-2.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ApplicationGetRequest`](../../doc/models/application-get-request.md) | Body, Required | - |

## Response Type

**200**: success

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`ApplicationGetResponse`](../../doc/models/application-get-response.md).

## Example Usage

```php
$body = ApplicationGetRequestBuilder::init(
    'client_id8',
    'secret8',
    'application_id8'
)->build();

$applicationApi = $client->getApplicationApi();
$apiResponse = $applicationApi->applicationGet($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'ApplicationGetResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Error response. | [`ErrorErrorException`](../../doc/models/error-error-exception.md) |

