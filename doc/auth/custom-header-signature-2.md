
# Custom Header Signature



Documentation for accessing and setting credentials for Plaid-Version.

## Auth Credentials

| Name | Type | Description | Getter |
|  --- | --- | --- | --- |
| Plaid-Version | `String` | - | `plaid_version` |



**Note:** Auth credentials can be set using `PlaidVersionCredentials` object, passed in as named parameter `plaid_version_credentials` in the client initialization.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```ruby
require 'plaid'
include Plaid

client = Client.new(
  plaid_version_credentials: PlaidVersionCredentials.new(
    plaid_version: 'Plaid-Version'
  )
)
```


