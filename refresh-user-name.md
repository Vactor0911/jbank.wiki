- **Overview** : Jbank 사용자명 재설정
- **HTTP Method** : `GET`
- **Endpoint** : `/api/user/:steamId/refresh`

---

<br />

## Request
### Request Syntax
```cmd
curl -X GET https://jbank.vactor0911.dev/api/user/76561198120839323/refresh \
  -H "x-api-key: {API_KEY}"
```

### Request Header
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| x-api-key | String | No | Jbank API 키 |

### Request Params
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| steamId | String | No | 사용자 스팀 고유 번호 (SteamID64) |

<br />

## Response
- `200 OK`

### Response Syntax
```json
{
    "success": true,
    "message": "사용자 사용자명이 성공적으로 재설정되었습니다."
}
```

### Response Elements
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| success | Boolean | No | 요청 성공 여부 |
| message | String | No | 요청 성공 메시지 |

<br />

## Error Response
- `400 Bad Request`
- `401 Unauthorized`
- `404 Not Found`

### Error Response Syntax
```json
{
    "success": false,
    "error": "사용자를 찾을 수 없습니다."
}
```

### Error Response Elements
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| success | Boolean | No | 요청 성공 여부 |
| error | String | No | 오류 메시지 |