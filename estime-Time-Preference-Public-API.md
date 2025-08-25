# Time Preference Public API

모든 집계는 **Asia/Seoul** 기준으로 수행한다.  
집계 기간은 "오늘로부터 windowDays일 전(포함) ~ 오늘(포함)"까지이다.

- **timeframe.start** = 오늘 - (windowDays - 1)일  
- **timeframe.end** = 오늘

집계된 카운트를 기반으로 **Top N / Bottom N** 결과를 반환한다.  
(Top N = 사람들이 가장 선호하는 시간, Bottom N = 사람들이 가장 덜 선호하는 시간)

---

## 데이터 형식
- **dayOfWeek**: 요일 (`{"월","화","수","목","금","토","일"}`)
- **time**: `"HH:mm"` 포맷 (예: `"09:00"`, `"18:30"`)
- **count**: 해당 요일/시간대의 집계된 참여 횟수

---

## 페르소나
- **추세 탐색자**  
  사람들이 언제 시간을 가장/가장 덜 선호하는지 단순히 확인하고 싶은 사용자.  
  → Top 3 / Bottom 3만 확인해도 충분하다.

---

## 엔드포인트

GET /v1/public/weekly-time-stats

### Query Parameters
- **windowDays** : 집계 일수 (기본값 30, 최소 1일 이상)  
- **topN** : 상위 개수 (기본값 3, 최대 제한 필요 시 설정 가능)  
- **bottomN** : 하위 개수 (기본값 3, 최대 제한 필요 시 설정 가능)

---

## 요청 예시

GET /v1/public/weekly-time-stats?windowDays=30&topN=3&bottomN=3

---

## 응답 예시
```json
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

⸻

보안 및 개인정보 보호
- 응답에는 개별 사용자 정보가 포함되지 않는다.
- 오직 **집계된 통계값(count)**만 제공된다.
- 특정 개인의 활동을 추적할 수 없으며, 익명성이 보장된다.

⸻

활용 예시
- 서비스 운영자는 어떤 요일/시간대가 가장 인기 있는지 파악 가능 → 기능 개선/추천 시간 제공
- 일반 사용자는 다른 사람들이 선호하는 시간대를 참고하여 회의/약속을 잡는 데 활용 가능
- Top/Bottom N 결과를 시각화(차트, 그래프)하여 한눈에 추세를 확인할 수 있음

⸻

특징 정리
- 타임존 고정: Asia/Seoul
- 응답 범위: 집계 기간(timeframe)과 Top/Bottom N 리스트
- 단순하고 직관적인 API → 빠르게 트렌드 파악 가능
- 개인정보 최소화 → 집계 통계 전용 Public API

