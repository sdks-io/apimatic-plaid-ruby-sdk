
# Getting Started with The Plaid API

## Introduction

The Plaid REST API. Please see https://plaid.com/docs/api for more details.

## Install the Package

Install the gem from the command line:

```bash
gem install apimatic-plaid-sdk -v 0.0.1
```

Or add the gem to your Gemfile and run `bundle`:

```ruby
gem 'apimatic-plaid-sdk', '0.0.1'
```

For additional gem details, see the [RubyGems page for the apimatic-plaid-sdk gem](https://rubygems.org/gems/apimatic-plaid-sdk/versions/0.0.1).

## IRB Console Usage

You can explore the SDK interactively using IRB in two ways

### 1. Use IRB with Installed Gem

Open your system terminal (Command Prompt, Git Bash or macOS Terminal) and type the following command to start the irb console.

```bash
irb
```

Now you can load the SDK in the IRB

```ruby
require 'plaid'
include Plaid
```

### 2. Use IRB within SDK

Open your system terminal (Command Prompt, Git Bash or macOS Terminal) and navigate to the root folder of SDK.

```
cd path/to/plaid
```

Now you can start the preconfigured irb console by running the following command

```bash
ruby bin/console
```

**_Note:_** This automatically loads the SDK from lib/

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| connection | `Faraday::Connection` | The Faraday connection object passed by the SDK user for making requests |
| adapter | `Faraday::Adapter` | The Faraday adapter object passed by the SDK user for performing http requests |
| timeout | `Float` | The value to use for connection timeout. <br> **Default: 60** |
| max_retries | `Integer` | The number of times to retry an endpoint call if it fails. <br> **Default: 0** |
| retry_interval | `Float` | Pause in seconds between retries. <br> **Default: 1** |
| backoff_factor | `Float` | The amount to multiply each successive retry's interval amount by in order to provide backoff. <br> **Default: 2** |
| retry_statuses | `Array` | A list of HTTP statuses to retry. <br> **Default: [408, 413, 429, 500, 502, 503, 504, 521, 522, 524]** |
| retry_methods | `Array` | A list of HTTP methods to retry. <br> **Default: %i[get put]** |
| http_callback | `HttpCallBack` | The Http CallBack allows defining callables for pre and post API calls. |
| proxy_settings | [`ProxySettings`](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/proxy-settings.md) | Optional proxy configuration to route HTTP requests through a proxy server. |
| logging_configuration | [`LoggingConfiguration`](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/logging-configuration.md) | The SDK logging configuration for API calls |
| plaid_client_id_credentials | [`PlaidClientIdCredentials`](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/auth/custom-header-signature.md) | The credential object for Custom Header Signature |
| plaid_secret_credentials | [`PlaidSecretCredentials`](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/auth/custom-header-signature-1.md) | The credential object for Custom Header Signature |
| plaid_version_credentials | [`PlaidVersionCredentials`](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/auth/custom-header-signature-2.md) | The credential object for Custom Header Signature |

The API client can be initialized as follows:

### Code-Based Client Initialization

```ruby
require 'plaid'
include Plaid

client = Client.new(
  plaid_client_id_credentials: PlaidClientIdCredentials.new(
    plaid_client_id: 'PLAID-CLIENT-ID'
  ),
  plaid_secret_credentials: PlaidSecretCredentials.new(
    plaid_secret: 'PLAID-SECRET'
  ),
  plaid_version_credentials: PlaidVersionCredentials.new(
    plaid_version: 'Plaid-Version'
  ),
  environment: Environment::PRODUCTION,
  logging_configuration: LoggingConfiguration.new(
    log_level: Logger::INFO,
    request_logging_config: RequestLoggingConfiguration.new(
      log_body: true
    ),
    response_logging_config: ResponseLoggingConfiguration.new(
      log_headers: true
    )
  )
)
```

### Environment-Based Client Initialization

```ruby
require 'plaid'
include Plaid

# Create client from environment
client = Client.from_env
```

See the [`Environment-Based Client Initialization`](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/environment-based-client-initialization.md) section for details.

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

* [`PLAID-CLIENT-ID (Custom Header Signature)`](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/auth/custom-header-signature.md)
* [`PLAID-SECRET (Custom Header Signature)`](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/auth/custom-header-signature-1.md)
* [`Plaid-Version (Custom Header Signature)`](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/auth/custom-header-signature-2.md)

## List of APIs

* [Item](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/item.md)
* [Asset Report](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/asset-report.md)
* [Processor](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/processor.md)
* [Payment Initiation](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/payment-initiation.md)
* [Sandbox](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/sandbox.md)
* [Investments](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/investments.md)
* [Institutions](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/institutions.md)
* [Application](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/application.md)
* [Accounts](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/accounts.md)
* [Identity](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/identity.md)
* [Liabilities](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/liabilities.md)
* [Auth](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/auth.md)
* [Transactions](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/transactions.md)
* [Categories](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/categories.md)
* [Webhook Verification Key](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/webhook-verification-key.md)
* [Deposit Switch](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/deposit-switch.md)
* [Link](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/link.md)
* [Transfer](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/transfer.md)
* [Bank Transfer](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/bank-transfer.md)
* [Employers](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/employers.md)
* [Income](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/income.md)
* [Signal](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/controllers/signal.md)

## SDK Infrastructure

### Configuration

* [ProxySettings](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/proxy-settings.md)
* [Environment-Based Client Initialization](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/environment-based-client-initialization.md)
* [AbstractLogger](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/abstract-logger.md)
* [LoggingConfiguration](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/logging-configuration.md)
* [RequestLoggingConfiguration](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/request-logging-configuration.md)
* [ResponseLoggingConfiguration](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/response-logging-configuration.md)

### HTTP

* [HttpResponse](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/http-response.md)
* [HttpRequest](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/api-helper.md)
* [DateTimeHelper](https://www.github.com/sdks-io/apimatic-plaid-ruby-sdk/tree/0.0.1/doc/date-time-helper.md)

