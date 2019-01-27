# Create an Ask

## Description
Creates a new Ask for a given user.

Does not need to be unique.

[Example script to call the API](https://github.com/nwHacks2019/backend/blob/master/scripts/api-calls/asks/add-ask)

## Request

### Method
`POST`

### Mapping
`/ask`

### JSON Body

```javascript
{
  "user": {
    "name": String,
    "email": String,
    "location": String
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

# Retrieve all Asks

## Description
Returns all Asks from all users.

[Example script to call the API](https://github.com/nwHacks2019/backend/blob/master/scripts/api-calls/asks/get-all-asks)

## Request

### Method
`GET`

### Mapping
`/ask`

## Response

### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Retrieved all Asks successfully |
| `500 Internal Server Error` | The server crapped itself |

### JSON body
```javascript
[ array
  {
    "posted": Number (Unix timestamp)
    "id": String UUID,
    "user": {
      "name": String,
      "email": String,
      "location": String
    }
    "item": String,
    "quantity": Number,
    "status": String
  }
]
```

For the possible values of `status`, see [Values](https://github.com/nwHacks2019/backend/wiki/Values).