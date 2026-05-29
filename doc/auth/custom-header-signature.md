
# Custom Header Signature



Documentation for accessing and setting credentials for PLAID-CLIENT-ID.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| PLAID-CLIENT-ID | `string` | - | `plaidClientId` | `getPlaidClientId()` |



**Note:** Auth credentials can be set using `PlaidClientIdCredentialsBuilder::init()` in `plaidClientIdCredentials` method in the client builder and accessed through `getPlaidClientIdCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```php
use PlaidLib\Authentication\PlaidClientIdCredentialsBuilder;
use PlaidLib\PlaidClientBuilder;

$client = PlaidClientBuilder::init()
    ->plaidClientIdCredentials(
        PlaidClientIdCredentialsBuilder::init(
            'PLAID-CLIENT-ID'
        )
    )
    ->build();
```


