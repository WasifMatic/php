
# Auth Login Request

*This model accepts additional fields of type array.*

## Structure

`AuthLoginRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `username` | `string` | Required | - | getUsername(): string | setUsername(string username): void |
| `password` | `string` | Required | - | getPassword(): string | setPassword(string password): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "username": "testuser",
  "password": "wrongpassword",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

