
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `0` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| loggingConfiguration | [`LoggingConfigurationBuilder`](../doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](../doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| plaidClientIdCredentials | [`PlaidClientIdCredentials`](auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |
| plaidSecretCredentials | [`PlaidSecretCredentials`](auth/custom-header-signature-1.md) | The Credentials Setter for Custom Header Signature |
| plaidVersionCredentials | [`PlaidVersionCredentials`](auth/custom-header-signature-2.md) | The Credentials Setter for Custom Header Signature |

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

## The Plaid API Client

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

## Apis

| Name | Description |
|  --- | --- |
| getItemApi() | Gets ItemApi |
| getAssetReportApi() | Gets AssetReportApi |
| getProcessorApi() | Gets ProcessorApi |
| getPaymentInitiationApi() | Gets PaymentInitiationApi |
| getSandboxApi() | Gets SandboxApi |
| getInvestmentsApi() | Gets InvestmentsApi |
| getInstitutionsApi() | Gets InstitutionsApi |
| getApplicationApi() | Gets ApplicationApi |
| getAccountsApi() | Gets AccountsApi |
| getIdentityApi() | Gets IdentityApi |
| getLiabilitiesApi() | Gets LiabilitiesApi |
| getAuthApi() | Gets AuthApi |
| getTransactionsApi() | Gets TransactionsApi |
| getCategoriesApi() | Gets CategoriesApi |
| getWebhookVerificationKeyApi() | Gets WebhookVerificationKeyApi |
| getDepositSwitchApi() | Gets DepositSwitchApi |
| getLinkApi() | Gets LinkApi |
| getTransferApi() | Gets TransferApi |
| getBankTransferApi() | Gets BankTransferApi |
| getEmployersApi() | Gets EmployersApi |
| getIncomeApi() | Gets IncomeApi |
| getSignalApi() | Gets SignalApi |

