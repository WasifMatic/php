
# Billing Subscription Request

*This model accepts additional fields of type array.*

## Structure

`BillingSubscriptionRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `planId` | `string` | Required | Plan ID - use 'free' for success, anything else returns 402 | getPlanId(): string | setPlanId(string planId): void |
| `paymentMethod` | `string` | Required | Payment method - use 'none' for free plan, anything else returns 402 | getPaymentMethod(): string | setPaymentMethod(string paymentMethod): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "plan_id": "premium",
  "payment_method": "card",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

