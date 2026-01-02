- **HTTP Method** : `POST`
- **Endpoint** : `/api/test`
- **Overview** : Test API document

---

<br />

## Request
### Request Syntax
```cmd
curl -X POST https://{SERVER_URL}/api/test \
  -H "Key: {API_KEY}" \
  -d '{ \
      	"title": "제목", \
        "content": "내용" \
      }'
```

### Request Header
| parameter | domain | optional | description |
| --------- | ------ | -------- | ----------- |
| Key | String | No | API 키 |

### Request Body
| parameter | domain | optional | description |
| --------- | ------ | -------- | ----------- |
| title | String | No | 제목 |
| content | String | No | 내용 |

<br />

## Response
### Response Syntax
```json
{
  "key": "value",
}
```

### Response Elements
| parameter | domain | optional | description |
| --------- | ------ | -------- | ----------- |
| Value1 | String | No | Test Value |
