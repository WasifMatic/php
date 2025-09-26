# Authentication

Authentication related endpoints

```php
$authenticationApi = $client->getAuthenticationApi();
```

## Class Name

`AuthenticationApi`


# Login

Returns 401 Unauthorized for testing authentication errors

:information_source: **Note** This endpoint does not require authentication.

```php
function login(AuthLoginRequest $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AuthLoginRequest`](../../doc/models/auth-login-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AuthLoginResponse`](../../doc/models/auth-login-response.md).

## Example Usage

```php
$body = AuthLoginRequestBuilder::init(
    'testuser',
    'wrongpassword'
)->build();

$apiResponse = $authenticationApi->login($body);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized - Invalid credentials | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

