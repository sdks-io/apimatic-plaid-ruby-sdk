
# Custom Header Signature



Documentation for accessing and setting credentials for PLAID-CLIENT-ID.

## Auth Credentials

| Name | Type | Description | Getter |
|  --- | --- | --- | --- |
| PLAID-CLIENT-ID | `String` | - | `plaid_client_id` |



**Note:** Auth credentials can be set using `PlaidClientIdCredentials` object, passed in as named parameter `plaid_client_id_credentials` in the client initialization.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```ruby
require 'plaid'
include Plaid

client = Client.new(
  plaid_client_id_credentials: PlaidClientIdCredentials.new(
    plaid_client_id: 'PLAID-CLIENT-ID'
  )
)
```


