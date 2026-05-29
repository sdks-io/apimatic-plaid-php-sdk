
# Custom Header Signature



Documentation for accessing and setting credentials for PLAID-SECRET.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| PLAID-SECRET | `string` | - | `plaidSecret` | `getPlaidSecret()` |



**Note:** Auth credentials can be set using `PlaidSecretCredentialsBuilder::init()` in `plaidSecretCredentials` method in the client builder and accessed through `getPlaidSecretCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```php
use PlaidLib\Authentication\PlaidSecretCredentialsBuilder;
use PlaidLib\PlaidClientBuilder;

$client = PlaidClientBuilder::init()
    ->plaidSecretCredentials(
        PlaidSecretCredentialsBuilder::init(
            'PLAID-SECRET'
        )
    )
    ->build();
```


