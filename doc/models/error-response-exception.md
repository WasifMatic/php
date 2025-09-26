
# Error Response Exception

*This model accepts additional fields of type array.*

## Structure

`ErrorResponseException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `error` | `string` | Required | Error message | getError(): string | setError(string error): void |
| `code` | `int` | Required | Error code | getCode(): int | setCode(int code): void |
| `timestamp` | `DateTime` | Required | When the error occurred | getTimestamp(): \DateTime | setTimestamp(\DateTime timestamp): void |
| `requestId` | `?string` | Optional | Unique request identifier for debugging | getRequestId(): ?string | setRequestId(?string requestId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "error": "Unauthorized - Invalid credentials",
  "code": 401,
  "timestamp": "01/15/2024 10:30:00",
  "request_id": "req_123456789",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

