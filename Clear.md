# Clear all Ask and Give data

## Description
Permanently removes all Ask and Give data.

[Example script to call the API](https://github.com/nwHacks2019/backend/blob/master/scripts/api-calls/clear/clear)

## Request

### Method
`POST`

### Mapping
`/clear`

### JSON Body

```javascript
{
}
```

## Response

### Codes
| HTTP Status Code | Meanings |
| --- | --- |
| `200 OK` | Cleared the data successfully |
| `500 Internal Server Error` | The server crapped itself |

### JSON body
```javascript
{
}