- **Overview** : Jbank 서버 헬스체크
- **HTTP Method** : `GET`
- **Endpoint** : `/api/health`

---

<br />

## Request
### Request Syntax
```cmd
curl -X POST https://{SERVER_URL}/api/test \
  -H "apiKey: {API_KEY}" \
```

### Request Header
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| apiKey | String | No | Jbank API 키 |

<br />

## Response
### Response Syntax
```json
{
  "status": "OK",
  "message": "서버가 정상적으로 작동 중입니다."
}
```

### Response Elements
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| status | String | No | 서버 정상 작동 여부 |
| message | String | No | 헬스체크 메시지 |
