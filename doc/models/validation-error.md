
# Validation Error

*This model accepts additional fields of type array.*

## Structure

`ValidationError`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `field` | `?string` | Optional | Field name that failed validation | getField(): ?string | setField(?string field): void |
| `message` | `?string` | Optional | Validation error message | getMessage(): ?string | setMessage(?string message): void |
| `value` | `?array` | Optional | The invalid value that was provided | getValue(): ?array | setValue(?array value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "field": "email",
  "message": "Invalid email format",
  "value": "invalid-email",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

