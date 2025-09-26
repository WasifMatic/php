
# Auth Login Response

*This model accepts additional fields of type array.*

## Structure

`AuthLoginResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `token` | `?string` | Optional | - | getToken(): ?string | setToken(?string token): void |
| `userId` | `?int` | Optional | - | getUserId(): ?int | setUserId(?int userId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "token": "token2",
  "user_id": 12,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

