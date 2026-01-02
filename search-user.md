- **Overview** : Test API document
- **HTTP Method** : `POST`
- **Endpoint** : `/api/test`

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
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| Key | String | No | API 키 |

### Request Body
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| title | String | No | 제목 |
| content | String | No | 내용 |

<br />

## Response
- `200 OK`

### Response Syntax
```json
{
  "query": "hello world!",
}
```

### Response Elements
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| query | String | No | 검색 결과 |

<br />

## Error Response
- `400 Bad Request`

### Error Response Syntax
```json
{
  "error": "hello world!",
}
```

### Error Response Elements
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| error | String | No | 오류 메시지 |