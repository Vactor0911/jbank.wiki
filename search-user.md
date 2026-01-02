- **Overview** : Jbank 사용자 검색
- **HTTP Method** : `GET`
- **Endpoint** : `/api/user/:keyword`

---

<br />

## Request
### Request Syntax
```cmd
curl -X GET https://jbank.vactor0911.dev/api/user/76561198120839323 \
  -H "x-api-key: {API_KEY}"
```

### Request Header
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| x-api-key | String | No | Jbank API 키 |

### Request Params
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| keyword | String | No | 검색 키워드 (사용자명 혹은 스팀 고유 번호) |

<br />

## Response
- `200 OK`

### Response Syntax
```json
{
    "success": true,
    "message": "사용자가 성공적으로 검색되었습니다.",
    "data": {
        "users": [
            {
                "uuid": "279689f8-e4cd-462a-86a2-b7f8d8be2f76",
                "name": "백터 (Vactor0911)",
                "steamId": "76561198120839323",
                "status": "active",
                "createdAt": "2026-01-02T09:27:26.000Z",
                "updatedAt": "2026-01-02T12:35:44.000Z"
            }
        ]
    }
}
```

### Response Elements
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| success | Boolean | No | 요청 성공 여부 |
| message | String | No | 요청 성공 메시지 |
| data | Object | No | 응답 데이터 |
| data.users | Array | No | 검색된 사용자 배열 |
| data.users.uuid | String | No | 사용자 uuid |
| data.users.name | String | No | 사용자명 |
| data.users.steamId | String | No | 사용자 스팀 고유 번호 (SteamID64)
| data.users.status | ENUM('active', 'disabled', 'banned') | No | 사용자 계정 상태 |
| data.users.createdAt | String | No | 계정 생성일자 |
| data.users.updatedAt| String | No | 계정 정보 수정일자 |

<br />

## Error Response
- `400 Bad Request`
- `401 Unauthorized`
- `404 Not Found`

### Error Response Syntax
```json
{
    "success": false,
    "error": "검색된 사용자가 없습니다."
}
```

### Error Response Elements
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| success | Boolean | No | 요청 성공 여부 |
| error | String | No | 오류 메시지 |