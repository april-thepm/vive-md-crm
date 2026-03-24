# Solapi-ClickUp 연동 가이드

## 개요
Solapi에서 수신한 메시지를 ClickUp 태스크로 자동 생성하는 간단한 연동 방법.

## 1. Solapi Webhook 설정

### Solapi Console에서:
1. Solapi Console > Webhooks > 새 Webhook 추가
2. URL: `https://your-api.com/webhooks/solapi`
3. Event 선택: `MESSAGE.RECEIVED` (또는 필요한 이벤트)

### Webhook 수신 엔드포인트:
```typescript
// POST /webhooks/solapi
{
  "messageId": "M4V...",
  "from": "01012345678",
  "to": "01087654321",
  "text": "고객 문의: 제품 A 재고 문의",
  "type": "SMS",
  "receivedAt": "2026-03-24T10:30:00Z"
}
```

## 2. ClickUp API 연동

### ClickUp API 키 발급:
1. ClickUp > Settings > Apps > API Token 생성
2. 환경변수에 저장: `CLICKUP_API_KEY=pk_...`

### 태스크 생성 포맷:
```typescript
// POST https://api.clickup.com/api/v2/list/{list_id}/task

{
  "name": "[SMS] 01012345678 - 고객 문의",
  "description": "**발신번호**: 01012345678\n**수신시간**: 2026-03-24 10:30\n**내용**: 고객 문의: 제품 A 재고 문의",
  "status": "inbox",
  "priority": 3,
  "tags": ["solapi", "sms"],
  "custom_fields": [
    {
      "id": "phone_number_field_id",
      "value": "01012345678"
    },
    {
      "id": "message_id_field_id",
      "value": "M4V..."
    }
  ]
}
```

## 3. 연동 코드 (간단 버전)

```typescript
// webhooks/solapi.ts
import axios from 'axios';

export async function handleSolapiWebhook(req, res) {
  const { messageId, from, text, receivedAt } = req.body;

  // ClickUp 태스크 생성
  await axios.post(
    `https://api.clickup.com/api/v2/list/${process.env.CLICKUP_LIST_ID}/task`,
    {
      name: `[SMS] ${from} - ${text.substring(0, 30)}`,
      description: `**발신번호**: ${from}\n**수신시간**: ${receivedAt}\n**내용**: ${text}`,
      status: 'inbox',
      priority: 3,
      tags: ['solapi', 'sms']
    },
    {
      headers: {
        'Authorization': process.env.CLICKUP_API_KEY,
        'Content-Type': 'application/json'
      }
    }
  );

  res.json({ success: true });
}
```

## 4. 필수 환경변수

```bash
# .env
CLICKUP_API_KEY=pk_your_api_key
CLICKUP_LIST_ID=123456789  # "Inbox" 리스트 ID
```

## 5. ClickUp 커스텀 필드 설정 (선택)

ClickUp List > Customize > Add Custom Field:
- `phone_number` (Text)
- `message_id` (Text)
- `message_type` (Dropdown: SMS, LMS, MMS)

## 6. 테스트

```bash
# Solapi Webhook 테스트 (curl)
curl -X POST http://localhost:3000/webhooks/solapi \
  -H "Content-Type: application/json" \
  -d '{
    "messageId": "TEST123",
    "from": "01012345678",
    "to": "01087654321",
    "text": "테스트 메시지",
    "type": "SMS",
    "receivedAt": "2026-03-24T10:30:00Z"
  }'
```

## 7. 운영 팁

- **중복 방지**: `messageId`를 DB에 저장해서 중복 태스크 생성 방지
- **우선순위 자동화**: 특정 키워드(긴급, 장애 등) 포함 시 우선순위 상향
- **자동 할당**: 발신번호가 기존 고객이면 담당자 자동 할당

## 끝

이제 Solapi로 메시지가 들어오면 자동으로 ClickUp 태스크가 생성됩니다.
