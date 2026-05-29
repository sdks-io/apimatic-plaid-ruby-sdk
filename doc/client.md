
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| connection | `Faraday::Connection` | The Faraday connection object passed by the SDK user for making requests |
| adapter | `Faraday::Adapter` | The Faraday adapter object passed by the SDK user for performing http requests |
| timeout | `Float` | The value to use for connection timeout. <br> **Default: 60** |
| max_retries | `Integer` | The number of times to retry an endpoint call if it fails. <br> **Default: 0** |
| retry_interval | `Float` | Pause in seconds between retries. <br> **Default: 1** |
| backoff_factor | `Float` | The amount to multiply each successive retry's interval amount by in order to provide backoff. <br> **Default: 2** |
| retry_statuses | `Array` | A list of HTTP statuses to retry. <br> **Default: [408, 413, 429, 500, 502, 503, 504, 521, 522, 524]** |
| retry_methods | `Array` | A list of HTTP methods to retry. <br> **Default: %i[get put]** |
| http_callback | `HttpCallBack` | The Http CallBack allows defining callables for pre and post API calls. |
| proxy_settings | [`ProxySettings`](../doc/proxy-settings.md) | Optional proxy configuration to route HTTP requests through a proxy server. |
| logging_configuration | [`LoggingConfiguration`](../doc/logging-configuration.md) | The SDK logging configuration for API calls |
| plaid_client_id_credentials | [`PlaidClientIdCredentials`](auth/custom-header-signature.md) | The credential object for Custom Header Signature |
| plaid_secret_credentials | [`PlaidSecretCredentials`](auth/custom-header-signature-1.md) | The credential object for Custom Header Signature |
| plaid_version_credentials | [`PlaidVersionCredentials`](auth/custom-header-signature-2.md) | The credential object for Custom Header Signature |

The API client can be initialized as follows:

## Code-Based Client Initialization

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

## Environment-Based Client Initialization

```ruby
require 'plaid'
include Plaid

# Create client from environment
client = Client.from_env
```

See the [`Environment-Based Client Initialization`](../doc/environment-based-client-initialization.md) section for details.

## The Plaid API Client

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

## Apis

| Name | Description |
|  --- | --- |
| item | Gets ItemApi |
| asset_report | Gets AssetReportApi |
| processor | Gets ProcessorApi |
| payment_initiation | Gets PaymentInitiationApi |
| sandbox | Gets SandboxApi |
| investments | Gets InvestmentsApi |
| institutions | Gets InstitutionsApi |
| application | Gets ApplicationApi |
| accounts | Gets AccountsApi |
| identity | Gets IdentityApi |
| liabilities | Gets LiabilitiesApi |
| auth | Gets AuthApi |
| transactions | Gets TransactionsApi |
| categories | Gets CategoriesApi |
| webhook_verification_key | Gets WebhookVerificationKeyApi |
| deposit_switch | Gets DepositSwitchApi |
| link | Gets LinkApi |
| transfer | Gets TransferApi |
| bank_transfer | Gets BankTransferApi |
| employers | Gets EmployersApi |
| income | Gets IncomeApi |
| signal | Gets SignalApi |

