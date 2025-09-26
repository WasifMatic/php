
# Getting Started with Error Testing API

## Introduction

API designed to test various HTTP error responses for SDK testing

## Install the Package

Run the following command to install the package and automatically add the dependency to your composer.json file:

```bash
composer require "acme/acme-payments-sdk:1.0.0"
```

Or add it to the composer.json file manually as given below:

```json
"require": {
    "acme/acme-payments-sdk": "1.0.0"
}
```

You can also view the package at:
https://packagist.org/packages/acme/acme-payments-sdk#1.0.0

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/WasifMatic/php/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `30` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| loggingConfiguration | [`LoggingConfigurationBuilder`](https://www.github.com/WasifMatic/php/tree/1.0.0/doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](https://www.github.com/WasifMatic/php/tree/1.0.0/doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| bearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/WasifMatic/php/tree/1.0.0/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

```php
use ErrorTestingApiLib\Logging\LoggingConfigurationBuilder;
use ErrorTestingApiLib\Logging\RequestLoggingConfigurationBuilder;
use ErrorTestingApiLib\Logging\ResponseLoggingConfigurationBuilder;
use Psr\Log\LogLevel;
use ErrorTestingApiLib\Authentication\BearerAuthCredentialsBuilder;
use ErrorTestingApiLib\ErrorTestingApiClientBuilder;

$client = ErrorTestingApiClientBuilder::init()
    ->bearerAuthCredentials(
        BearerAuthCredentialsBuilder::init(
            'AccessToken'
        )
    )
    ->loggingConfiguration(
        LoggingConfigurationBuilder::init()
            ->level(LogLevel::INFO)
            ->requestConfiguration(RequestLoggingConfigurationBuilder::init()->body(true))
            ->responseConfiguration(ResponseLoggingConfigurationBuilder::init()->headers(true))
    )
    ->build();
```

## Authorization

This API uses the following authentication schemes.

* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/WasifMatic/php/tree/1.0.0/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Authentication](https://www.github.com/WasifMatic/php/tree/1.0.0/doc/controllers/authentication.md)
* [Users](https://www.github.com/WasifMatic/php/tree/1.0.0/doc/controllers/users.md)
* [Admin](https://www.github.com/WasifMatic/php/tree/1.0.0/doc/controllers/admin.md)
* [Billing](https://www.github.com/WasifMatic/php/tree/1.0.0/doc/controllers/billing.md)

## SDK Infrastructure

### Configuration

* [ProxyConfigurationBuilder](https://www.github.com/WasifMatic/php/tree/1.0.0/doc/proxy-configuration-builder.md)
* [LoggingConfigurationBuilder](https://www.github.com/WasifMatic/php/tree/1.0.0/doc/logging-configuration-builder.md)
* [RequestLoggingConfigurationBuilder](https://www.github.com/WasifMatic/php/tree/1.0.0/doc/request-logging-configuration-builder.md)
* [ResponseLoggingConfigurationBuilder](https://www.github.com/WasifMatic/php/tree/1.0.0/doc/response-logging-configuration-builder.md)

### HTTP

* [HttpRequest](https://www.github.com/WasifMatic/php/tree/1.0.0/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/WasifMatic/php/tree/1.0.0/doc/api-response.md)

