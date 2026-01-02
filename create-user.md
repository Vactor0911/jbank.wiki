- **Overview** : Jbank 사용자 생성 (추후 로직 변경 예정)
- **HTTP Method** : `POST`
- **Endpoint** : `/api/user/`

---

> [!NOTE]
> 추후 별도 웹 페이지를 개발함에 따라 로직이 변경될 예정입니다.

<br />

## Request
### Request Syntax
```cmd
curl -X POST https://jbank.vactor0911.dev/api/user/ \
  -H "x-api-key: {API_KEY}" \
  -d '{ \
      	"steamId": "76561198045021237", \
        "password": "1234" \
      }'
```

### Request Header
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| x-api-key | String | No | Jbank API 키 |

### Request Body
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| steamId | String | No | 스팀 고유번호 (SteamID64) |
| password | String | No | 숫자 4자리 계좌 비밀번호 |

<br />

## Response
- `201 Created`

### Response Syntax
```json
{
    "success": true,
    "message": "사용자가 성공적으로 생성되었습니다.",
    "data": {
        "userUuid": "be850f22-2ccc-4055-b185-02a2c8a70a25"
    }
}
```

### Response Elements
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| success | Boolean | No | 요청 성공 여부 |
| message | String | No | 성공 응답 메시지 |
| data | Object | No | 응답 데이터 |
| data.userUuid | String | No | 생성된 사용자 uuid |

<br />

## Error Response
- `400 Bad Request`
- `401 Unauthorized`
- `409 Conflict`

### Error Response Syntax
```json
{
    "success": false,
    "error": "이미 존재하는 스팀 고유번호입니다."
}
```

### Error Response Elements
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| success | Boolean | No | 응답 성공 여부 |
| error | String | No | 오류 메시지 |