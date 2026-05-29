
# Getting Started with The Plaid API

## Introduction

The Plaid REST API. Please see https://plaid.com/docs/api for more details.

## Install the Package

Run the following command to install the package and automatically add the dependency to your composer.json file:

```bash
composer require "sdksio/apimatic-plaid-sdk:0.0.1"
```

Or add it to the composer.json file manually as given below:

```json
"require": {
    "sdksio/apimatic-plaid-sdk": "0.0.1"
}
```

You can also view the package at:
https://packagist.org/packages/sdksio/apimatic-plaid-sdk#0.0.1

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `0` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| loggingConfiguration | [`LoggingConfigurationBuilder`](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| plaidClientIdCredentials | [`PlaidClientIdCredentials`](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |
| plaidSecretCredentials | [`PlaidSecretCredentials`](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/auth/custom-header-signature-1.md) | The Credentials Setter for Custom Header Signature |
| plaidVersionCredentials | [`PlaidVersionCredentials`](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/auth/custom-header-signature-2.md) | The Credentials Setter for Custom Header Signature |

The API client can be initialized as follows:

```php
use PlaidLib\Logging\LoggingConfigurationBuilder;
use PlaidLib\Logging\RequestLoggingConfigurationBuilder;
use PlaidLib\Logging\ResponseLoggingConfigurationBuilder;
use Psr\Log\LogLevel;
use PlaidLib\Environment;
use PlaidLib\Authentication\PlaidClientIdCredentialsBuilder;
use PlaidLib\Authentication\PlaidSecretCredentialsBuilder;
use PlaidLib\Authentication\PlaidVersionCredentialsBuilder;
use PlaidLib\PlaidClientBuilder;

$client = PlaidClientBuilder::init()
    ->plaidClientIdCredentials(
        PlaidClientIdCredentialsBuilder::init(
            'PLAID-CLIENT-ID'
        )
    )
    ->plaidSecretCredentials(
        PlaidSecretCredentialsBuilder::init(
            'PLAID-SECRET'
        )
    )
    ->plaidVersionCredentials(
        PlaidVersionCredentialsBuilder::init(
            'Plaid-Version'
        )
    )
    ->environment(Environment::PRODUCTION)
    ->loggingConfiguration(
        LoggingConfigurationBuilder::init()
            ->level(LogLevel::INFO)
            ->requestConfiguration(RequestLoggingConfigurationBuilder::init()->body(true))
            ->responseConfiguration(ResponseLoggingConfigurationBuilder::init()->headers(true))
    )
    ->build();
```

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** Production |
| ENVIRONMENT2 | Development |
| ENVIRONMENT3 | Sandbox |

## Authorization

This API uses the following authentication schemes.

* [`PLAID-CLIENT-ID (Custom Header Signature)`](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/auth/custom-header-signature.md)
* [`PLAID-SECRET (Custom Header Signature)`](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/auth/custom-header-signature-1.md)
* [`Plaid-Version (Custom Header Signature)`](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/auth/custom-header-signature-2.md)

## List of APIs

* [Item](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/item.md)
* [Asset Report](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/asset-report.md)
* [Processor](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/processor.md)
* [Payment Initiation](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/payment-initiation.md)
* [Sandbox](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/sandbox.md)
* [Investments](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/investments.md)
* [Institutions](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/institutions.md)
* [Application](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/application.md)
* [Accounts](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/accounts.md)
* [Identity](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/identity.md)
* [Liabilities](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/liabilities.md)
* [Auth](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/auth.md)
* [Transactions](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/transactions.md)
* [Categories](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/categories.md)
* [Webhook Verification Key](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/webhook-verification-key.md)
* [Deposit Switch](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/deposit-switch.md)
* [Link](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/link.md)
* [Transfer](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/transfer.md)
* [Bank Transfer](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/bank-transfer.md)
* [Employers](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/employers.md)
* [Income](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/income.md)
* [Signal](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/controllers/signal.md)

## SDK Infrastructure

### Configuration

* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/proxy-configuration-builder.md)
* [LoggingConfigurationBuilder](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/logging-configuration-builder.md)
* [RequestLoggingConfigurationBuilder](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/request-logging-configuration-builder.md)
* [ResponseLoggingConfigurationBuilder](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/response-logging-configuration-builder.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/apimatic-plaid-php-sdk/tree/0.0.1/doc/api-response.md)

