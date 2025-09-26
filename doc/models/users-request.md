
# Users Request

*This model accepts additional fields of type array.*

## Structure

`UsersRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | Name must be 1-50 characters, empty string returns 422<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50` | getName(): string | setName(string name): void |
| `email` | `string` | Required | Email must be valid format, invalid format returns 422 | getEmail(): string | setEmail(string email): void |
| `age` | `int` | Required | Age must be 18-120, values outside range return 422<br><br>**Constraints**: `>= 18`, `<= 120` | getAge(): int | setAge(int age): void |
| `phone` | `string` | Required | Phone must match pattern, invalid format returns 422<br><br>**Constraints**: *Pattern*: `^\+?[1-9]\d{1,14}$` | getPhone(): string | setPhone(string phone): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": null,
  "email": "invalid-email",
  "age": 82,
  "phone": "phone6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

