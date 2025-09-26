# Users

User management endpoints

```php
$usersApi = $client->getUsersApi();
```

## Class Name

`UsersApi`

## Methods

* [Get User by Id](../../doc/controllers/users.md#get-user-by-id)
* [Create User](../../doc/controllers/users.md#create-user)


# Get User by Id

Returns 400 Bad Request for invalid user ID format

:information_source: **Note** This endpoint does not require authentication.

```php
function getUserById(string $userId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userId` | `string` | Template, Required | User ID must be numeric only. Non-numeric values return 400<br><br>**Constraints**: *Pattern*: `^[0-9]+$` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UsersResponse`](../../doc/models/users-response.md).

## Example Usage

```php
$userId = 'userId0';

$apiResponse = $usersApi->getUserById($userId);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request - Invalid user ID format (non-numeric userId) | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Create User

Returns 422 Unprocessable Entity for validation errors

:information_source: **Note** This endpoint does not require authentication.

```php
function createUser(UsersRequest $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UsersRequest`](../../doc/models/users-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UsersResponse1`](../../doc/models/users-response-1.md).

## Example Usage

```php
$body = UsersRequestBuilder::init(
    '',
    'invalid-email',
    18,
    'phone4'
)->build();

$apiResponse = $usersApi->createUser($body);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 422 | Unprocessable Entity - Validation errors (any field fails validation) | [`ValidationErrorResponseException`](../../doc/models/validation-error-response-exception.md) |

