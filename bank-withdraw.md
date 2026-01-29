- **Overview** : 사용자 계좌 내 크레딧 회수
- **HTTP Method** : `POST`
- **Endpoint** : `jbank.vactor0911.dev/api/bank/v1/transaction/withdraw`

---

<br />

## Request
### Request Syntax
```cmd
curl -X POST https://jbank.vactor0911.dev/api/bank/v1/transaction/withdraw \
  -H "x-api-key: {API_KEY}" \
  -d '{ \
      	"userSteamId": "76561198120839323", \
        "amount": "50000" \
      }'
```

### Request Header
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| x-api-key | String | No | API 키 |

### Request Body
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| userSteamId | String | No | 사용자 Steam 고유번호 (SteamID64) |
| amount | number | No | 출금 금액 (1 ~ 100M) |

<br />

## Response
- `200 OK`

### Response Syntax
```json
{
    "success": true,
    "message": "성공적으로 출금되었습니다.",
    "data": {
        "transaction": {
            "uuid": "transaction-uuid",
            "sender": {
                "uuid": "user-account-uuid",
                "steamName": "백터 (Vactor0911)",
                "accountNumber": "1234-5678",
            },
            "receiver": {
                "uuid": "bank-account-uuid",
                "steamName": "Jbank 은행",
                "accountNumber": "0000-0000",
            },
            "currencyCode": "CRD",
            "amount": 50000
        }
    }
}
```

### Response Elements
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| success | String | No | 처리 성공 여부 |
| message | String | No | 처리 결과 메시지 |
| data.transaction.uuid | String | No | 거래 내역 uuid |
| data.transaction.sender.uuid | String | No | 송금인 uuid |
| data.transaction.sender.steamName | String | No | 송금인 Steam 닉네임 |
| data.transaction.sender.accountNumber | String | No | 송금인 계좌 번호 |
| data.transaction.receiver.uuid | String | No | 수취인 uuid |
| data.transaction.receiver.steamName | String | No | 수취인 Steam 닉네임 |
| data.transaction.receiver.accountNumber | String | No | 수취인 계좌 번호 |
| data.transaction.currencyCode | String | No | 거래 통화 코드 |
| data.transaction.amount| String | No | 거래 금액 |

<br />

## Error Response
- `400 Bad Request`
- `401 Unauthorized`
- `403 Forbidden`
- `404 Not Found`
- `422 Unprocessable Content`

### Error Response Syntax
```json
{
    "success": false,
    "error": "유효하지 않은 API 키입니다."
}
```

### Error Response Elements
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| success | String | No | 처리 성공 여부 |
| error | String | No | 에러 메시지 |
