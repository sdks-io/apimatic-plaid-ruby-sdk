# Application

```ruby
application_api = client.application
```

## Class Name

`ApplicationApi`


# Application Get

Allows financial institutions to retrieve information about Plaid clients for the purpose of building control-tower experiences

```ruby
def application_get(body)
```

## Authentication

This endpoint requires [PLAID-CLIENT-ID](../../doc/auth/custom-header-signature.md) **AND** [PLAID-SECRET](../../doc/auth/custom-header-signature-1.md) **AND** [Plaid-Version](../../doc/auth/custom-header-signature-2.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ApplicationGetRequest`](../../doc/models/application-get-request.md) | Body, Required | - |

## Response Type

**200**: success

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`ApplicationGetResponse`](../../doc/models/application-get-response.md).

## Example Usage

```ruby
body = ApplicationGetRequest.new(
  client_id: 'client_id8',
  secret: 'secret8',
  application_id: 'application_id8'
)

result = application_api.application_get(body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Error response. | [`ErrorErrorException`](../../doc/models/error-error-exception.md) |

