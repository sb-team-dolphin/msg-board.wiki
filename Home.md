# 메시지 보드 API 명세서

## 개요
- 기본 URL: `/api/feedbacks`
- 포트: `8080`
- 인증: X
- 공통 헤더: `Content-Type: application/json`(POST), `Accept: application/json`

모든 success 응답은 `ApiResponse<T>`( `success`, `message`, `data`) 구조를 따릅니다. 목록 조회의 `data`는 `PageResponse<T>`(`content`, `totalElements`, `totalPages`, `currentPage`, `size`, `first`, `last`)입니다.

에러 응답은 `ErrorResponse`(`timestamp`, `status`, `error`, `message`, `path`, `fieldErrors[]`) 포맷을 사용하며, 검증 실패 시 HTTP `400`, 기타 예외는 HTTP `500`이 반환됩니다.

> `username`(선택/ 없으면 익명처리하면 될거 같습니다)과 `message`(필수)는 저장 전에 XSS 방지를 위한 HTML escape가 적용됩니다. 응답 문자열을 그대로 렌더링하면 될겁닏.

## POST /api/feedbacks
새 피드백 등록.

### 요청 본문
| 필드 | 타입 | 필수 | 제약 | 설명 |
| --- | --- | --- | --- | --- |
| `username` | string | 선택 | 최대 100자 | 작성자 이름, 미입력 시 익명 처리 |
| `message` | string | 필수 | 비어 있으면 안 됨, 최대 1000자 | 피드백 내용 |

### 성공 응답
`201 Created`, `data`는 생성된 `FeedbackResponse`(`id`, `username`, `message`, `createdAt`).

```http
POST /api/feedbacks
Content-Type: application/json

{
  "username": "이용자A",
  "message": "서비스 잘 사용하고 있습니다!"
}
```

```http
HTTP/1.1 201 Created

{
  "success": true,
  "message": "요청이 성공했습니다",
  "data": {
    "id": 42,
    "username": "이용자A",
    "message": "서비스 잘 사용하고 있습니다!",
    "createdAt": "2025-11-18T04:33:12.103"
  }
}
```

### 검증 오류 예시 (400)
```http
{
  "timestamp": "2025-11-18T04:33:12.245",
  "status": 400,
  "error": "Validation Failed",
  "message": "입력값 검증에 실패했습니다",
  "path": "/api/feedbacks",
  "fieldErrors": [
    { "field": "message", "message": "메시지는 필수입니다" }
  ]
}
```

## GET /api/feedbacks
피드백 목록 조회(최신순). `username` 파라미터로 특정 작성자만 필터링 가능.

### 쿼리 파라미터
| 파라미터 | 타입 | 기본값 | 설명 |
| --- | --- | --- | --- |
| `page` | number | 0 | 0부터 시작하는 페이지 번호 |
| `size` | number | 20 | 페이지당 개수 |
| `username` | string | 없음 | 특정 사용자 필터 (공백이면 무시) |

### 성공 응답
`200 OK`, `data`는 `PageResponse<FeedbackResponse>`.

```http
GET /api/feedbacks?page=0&size=10
Accept: application/json
```

```http
HTTP/1.1 200 OK

{
  "success": true,
  "message": "요청이 성공했습니다",
  "data": {
    "content": [
      {
        "id": 42,
        "username": "이용자A",
        "message": "서비스 잘 사용하고 있습니다!",
        "createdAt": "2025-11-18T04:33:12.103"
      },
      {
        "id": 41,
        "username": "익명",
        "message": "개선 아이디어 하나 제안드립니다",
        "createdAt": "2025-11-18T03:58:07.221"
      }
    ],
    "totalElements": 128,
    "totalPages": 13,
    "currentPage": 0,
    "size": 10,
    "first": true,
    "last": false
  }
}
```

## 에러 가이드
- `400 Bad Request`: 필드 검증 실패. `fieldErrors` 배열로 상세 확인.
- `500 Internal Server Error`: 서버 내부 오류. 사용자에게는 일반화된 문구를 표시하고, 상세 메시지는 프런트 로깅용으로만 사용.

## 프런트엔드 유의사항
- `createdAt`은 서버 로컬 시간 기반 ISO-8601 문자열이므로 필요 시 타임존 변환 처리.
- 새 피드백을 저장하면 서버는 항상 최신순(가장 최근 항목이 먼저)으로 정렬한 데이터를 돌려주니, 프런트에서도 응답에서 받은 data(방금 등록된 피드백)를  
  목록의 맨 앞에 붙이면 서버와 같은 정렬 상태를 유지 가능할겁니다.
- 서버에서 이미 이스케이프한 문자열이므로 프런트에서 추가 인코딩하면 이중 이스케이프가 발생할 수 있습니다.
