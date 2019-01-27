# Get the home page

## Description
Creates a new ask for a given user.

Does not need to be unique.

## Request

### Method
`POST`

### Mapping
`/ask`

### JSON Body

```javascript
POST /ask
{
  "seeker": {
    "name": String,
    "email": String
  },
  "item": String,
  "quantity": Number
}
```

## Response

### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `201 Created` | Created the ask succesfully |
| `500 Internal Server Error` | The server crapped itself |

### JSON body
```javascript
{
  "id": String UUID
}
```