Time Preference Public API (초안)

한 줄 개념

모든 투표된 시간(선택·확정) 을 주간 버킷으로 집계해 Top 3 / Bottom 3만 돌려준다.

⸻

엔드포인트

GET /v1/public/weekly-time-stats

Query 파라미터
- windowDays : 집계 기간 일수 (기본 90)
- granularity : 버킷 분 단위 (60 기본; 30/15 가능)
- topN : 상위 개수 (기본 3)
- bottomN : 하위 개수 (기본 3)

카운팅 규칙
action_type ∈ {select, confirm} 만 단순 카운트
동점 정렬: count DESC/ASC → dow ASC → minuteOfDay ASC

⸻

응답 예시

{
  "tz": "Asia/Seoul",
  "granularity": 60,
  "timeframe": { "start": "2025-05-22", "end": "2025-08-20" },
  "top": [
    { "dow": 5, "minuteOfDay": 1140, "count": 18340 },
    { "dow": 3, "minuteOfDay": 1200, "count": 17510 },
    { "dow": 2, "minuteOfDay": 1110, "count": 17022 }
  ],
  "bottom": [
    { "dow": 1, "minuteOfDay": 300, "count": 63 },
    { "dow": 4, "minuteOfDay": 330, "count": 64 },
    { "dow": 7, "minuteOfDay": 270, "count": 66 }
  ]
}

표기 규칙
	•	dow : 1=월 … 7=일
	•	minuteOfDay : 0=00:00, 60=01:00, … (분 단위)

⸻

집계 로직(의사 코드)

WITH events AS (
  SELECT
    CONVERT_TZ(timeslot_start, 'UTC', :tz) AS local_time
  FROM selection_event
  WHERE action_type IN ('select', 'confirm')
    AND created_at BETWEEN :start AND :end
)
, buckets AS (
  SELECT
    ((DAYOFWEEK(local_time) + 6) % 7) + 1 AS dow,        -- 1=월 … 7=일
    FLOOR((HOUR(local_time)*60 + MINUTE(local_time)) / :g) * :g AS minuteOfDay,
    COUNT(*) AS count
  FROM events
  GROUP BY 1, 2
)
SELECT * FROM buckets WHERE count >= :minSamples;

-- Top N
-- ORDER BY count DESC, dow ASC, minuteOfDay ASC LIMIT :topN;

-- Bottom N
-- ORDER BY count ASC, dow ASC, minuteOfDay ASC LIMIT :bottomN;
