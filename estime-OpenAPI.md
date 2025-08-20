# Time Preference Public API (초안)

모든 집계는 Asia/Seoul 기준으로 수행한다.

집계 기간: 오늘로부터 windowDays일 전(포함) ~ 오늘(포함)

- timeframe.start = 오늘 - (windowDays - 1)일, timeframe.end = 오늘.

카운트 → Top N / Bottom N 반환

dayOfWeek ∈ {"월","화","수","목","금","토","일"}

time = "HH:mm" (예: "09:00", "18:30")

---

# 페르소나

추세를 탐색하는 사람: 사람들이 언제 시간을 가장/가장 덜 선호하는지 한눈에 알고 싶다. (Top 3 / Bottom 3만 보면 됨)

---

엔드포인트

GET /v1/time-stats

Query param
- windowDays : 집계 일수 (기본 30)
- topN : 상위 개수 (기본 3)
- bottomN : 하위 개수 (기본 3)

⸻

요청 예시
- GET /v1/public/weekly-time-stats?windowDays=30&topN=3&bottomN=3


응답 예시
```
{
  "tz": "Asia/Seoul",
  "timeframe": { "start": "2025-05-22", "end": "2025-08-20" },
  "top": [
    { "dayOfWeek": "금", "time": "19:00", "count": 18340 },
    { "dayOfWeek": "수", "time": "20:00", "count": 17510 },
    { "dayOfWeek": "화", "time": "18:30", "count": 17022 }
  ],
  "bottom": [
    { "dayOfWeek": "월", "time": "05:00", "count": 63 },
    { "dayOfWeek": "목", "time": "05:30", "count": 64 },
    { "dayOfWeek": "일", "time": "04:30", "count": 66 }
  ]
}
```
> 응답에는 개별 사용자 정보가 포함되지 않는다(집계값만 제공).