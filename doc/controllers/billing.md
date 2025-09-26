# Billing

Billing and subscription endpoints

```php
$billingApi = $client->getBillingApi();
```

## Class Name

`BillingApi`


# Create Subscription

Returns 402 Payment Required for unpaid accounts

```php
function createSubscription(BillingSubscriptionRequest $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`BillingSubscriptionRequest`](../../doc/models/billing-subscription-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BillingSubscriptionResponse`](../../doc/models/billing-subscription-response.md).

## Example Usage

```php
$body = BillingSubscriptionRequestBuilder::init(
    'premium',
    'card'
)->build();

$apiResponse = $billingApi->createSubscription($body);
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized - Missing or invalid token | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 402 | Payment Required - Account has unpaid invoices (any plan_id/payment_method except free/none) | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

