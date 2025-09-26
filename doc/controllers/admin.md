# Admin

Admin-only endpoints

```php
$adminApi = $client->getAdminApi();
```

## Class Name

`AdminApi`


# Get All Users

Returns 403 Forbidden for non-admin users

```php
function getAllUsers(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AdminUsersResponse[]`](../../doc/models/admin-users-response.md).

## Example Usage

```php
$apiResponse = $adminApi->getAllUsers();
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized - Missing or invalid token | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden - Token valid but user lacks admin role (token doesn't contain 'admin') | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

