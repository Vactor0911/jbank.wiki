- **Overview** : 사용자에게 크레딧 입금
- **HTTP Method** : `POST`
- **Endpoint** : `jbank.vactor0911.dev/api/bank/v1/transaction/deposit`

---

<br />

## Request
### Request Syntax
```cmd
curl -X POST https://jbank.vactor0911.dev/api/bank/v1/transaction/deposit \
  -H "x-api-key: {API_KEY}" \
  -d '{ \
      	"userSteamId": "76561198120839323", \
        "amount": "100000" \
      }'
```

### Request Header
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| x-api-key | String | No | API 키 |

### Request Body
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| userSteamId | String | No | 사용자 Steam 고유번호 |
| amount | number | No | 입금 금액 |

<br />

## Response
- `200 OK`

### Response Syntax
```json
{
    "success": true,
    "message": "성공적으로 입금되었습니다.",
    "data": {
        "transaction": {
            "uuid": "transaction-uuid",
            "sender": {
                "uuid": "bank-account-uuid",
                "steamName": "Jbank 은행",
                "accountNumber": "0000-0000",
                "currentBalance": "99900000"
            },
            "receiver": {
                "uuid": "user-account-uuid",
                "steamName": "백터 (Vactor0911)",
                "accountNumber": "1234-5678",
                "currentBalance": "150000"
            },
            "currencyCode": "CRD",
            "amount": 100000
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
| data.transaction.sender.currentBalance | String | No | 송금인 계좌 잔액 |
| data.transaction.receiver.uuid | String | No | 수취인 uuid |
| data.transaction.receiver.steamName | String | No | 수취인 Steam 닉네임 |
| data.transaction.receiver.accountNumber | String | No | 수취인 계좌 번호 |
| data.transaction.receiver.currentBalance | String | No | 수취인 계좌 잔액 |
| data.transaction.currencyCode | String | No | 거래 통화 코드 |
| data.transaction.amount| String | No | 거래 금액 |

<br />

## Error Response
- `400 Bad Request`
- `401 Unauthorized`
- `403 Forbidden`
- `404 Not Found`

### Error Response Syntax
```json
{
    "success": false,
    "message": "유효하지 않은 API 키입니다."
}
```

### Error Response Elements
| parameter | type | optional | description |
| --------- | ------ | -------- | ----------- |
| success | String | No | 처리 성공 여부 |
| message | String | No | 처리 결과 메시지 |
