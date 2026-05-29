
# Custom Header Signature



Documentation for accessing and setting credentials for Plaid-Version.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| Plaid-Version | `string` | - | `plaidVersion` | `getPlaidVersion()` |



**Note:** Auth credentials can be set using `PlaidVersionCredentialsBuilder::init()` in `plaidVersionCredentials` method in the client builder and accessed through `getPlaidVersionCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```php
use PlaidLib\Authentication\PlaidVersionCredentialsBuilder;
use PlaidLib\PlaidClientBuilder;

$client = PlaidClientBuilder::init()
    ->plaidVersionCredentials(
        PlaidVersionCredentialsBuilder::init(
            'Plaid-Version'
        )
    )
    ->build();
```


