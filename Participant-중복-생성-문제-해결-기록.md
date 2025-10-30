# 배경

현재, 방 투표를 진행하기 위해서는 닉네임을 통한 로그인 작업이 필요하다. 닉네임은 각 방에 유일하게 존재해야 한다. 아래는 API 요청 형식 및 응답이다.

## API 요청/응답

URI: `/api/v1/rooms/{session}/participants`

### 요청 body

```json
{
    "participantName": "test1"
}
```

### 응답 body

```json

{
	"code": 200,
	"success": true,
	"message": true,
	"data": {
		"isDuplicateName": true
	}
}
```

### 제약 조건

- 닉네임 길이는 6자 이하여야 함
- 이미 DB에 저장된 닉네임일 경우, isDuplicateName = true로 리턴해야 함

---

# 해결 방안 후보 고려

현재, 동시성 처리를 전혀 수행하지 않기 때문에 100% 문제가 발생하는 것을 확인하였고 이를 해결하기 위한 3가지 방법을 고안함

## 1. 비관적 락

`existsByRoomIdAndName`에 `setLockMode(LockModeType.PESSIMISTIC_WRITE)` 를 적용하여 비관적 락을 설정

### 장점

- 적은 코드 수정
- DB 차원에서 락이 걸리므로 다중 인스턴스에서 사용 가능

### 단점

- DB 수준에서 락을 잡기 때문에 트래픽이 몰릴 경우 대기열이 생김 → TPS 감소 우려
- 락 타임아웃이나 데드락 발생 가능성 존재

## 2. 낙관적 락

`existsByRoomIdAndName`에 `.setLockMode(LockModeType.OPTIMISTIC)` 과 `@Version`을 적용하여 낙관적 락을 설정

### 장점

- DB 버전 충돌 시점에서만 실패 처리하므로 다중 인스턴스에서 사용 가능

### 단점

- 재시도 로직으로 인한 서버 부하 증가
- 사용자의 UX 경험 저하 (많은 재시도 등)
- 현재 API의 요구사항과 잘 맞지 않음. 닉네임 충돌은 재시도로 해결하는 성격이 아님. "닉네임 중복"은 자연스럽게 실패해야 하고, 무한 재시도는 UX를 해침
- 낙관적 락은 엔티티 업데이트 충돌 해결용이지, 단순 존재 확인/삽입 시에는 어울리지 않음

## 3. 유니크 제약 조건

DB participant 테이블에 (room_id, name) 다중 열 유니크 제약 조건을 설정

### 장점

- 다중 인스턴스에서 사용 가능
- DB가 무결성을 보장하므로 가장 단순하고 확실
- 코드 복잡도 최소. (예외 발생 시, true로 응답)

### 단점

- 예외 기반 제어 흐름이라서 트래픽이 몰릴 경우 예외 처리 비용(스택 트레이스 생성 등) 문제 가능성 존재

따라서 위 3가지 방법 중, API 구조에 맞지 않는 낙관적 락 제외한 비관적 락, 유니크 제약 조건을 고려

# 테스트 설계

1. **테스트 도구 및 스크립트**
    - `k6` 부하 테스트 도구를 사용
    - 50명의 가상 사용자(VUs)가 동시에 동일한 API를 호출하도록 구성
    - 테스트 시간은 30초로 고정, 짧은 시간 내에 높은 동시성을 유발하도록 설계
2. **부하 모델 설계 근거**
    - **VUs=50**: 단일 인스턴스 환경에서 DB 레벨 충돌을 강제로 유발하기 위해 수십 TPS 수준을 가정
    - **duration=30s**: 시스템이 워밍업·쿨다운 영향 없이 안정된 패턴에서 부하를 처리하는지 확인하기 위해 최소 30초 실행
    - **Payload 구성**: 모든 요청이 동일한 `participantName`(예: `dupl1`)을 사용 → 의도적으로 충돌을 발생시켜 동시성 제어 효과를 검증
3. **지표 정의**
    - **http_req_duration (p95 < 1000ms)**: 95%의 요청을 1초 이내 처리
    - **http_req_failed (rate < 0.05)**: 네트워크·서버 에러 5% 미만
    - **biz_fail_rate (rate < 0.01)**: 중복 삽입으로 인한 비즈니스 로직 실패가 1% 미만
4. **평가 방식**
    - 요청/응답 로그를 JSON 파싱해 `code`와 `success` 값을 기준으로 “비즈니스 실패” 여부를 산정
    - DB 테이블 최종 상태 확인 → 특정 `room_id` 내 동일 이름(`dupl1`)이 단 1건만 존재해야 무결성 보장으로 판단

---

# 테스트 결과

## 무설정

<img alt="image" src="https://github.com/user-attachments/assets/acae48be-9184-4ac0-90b3-d4d01810a6cb" />
<img alt="image" src="https://github.com/user-attachments/assets/7247b1d4-34ed-45b7-a7b3-76fce5177c7e" />

### 1. 비즈니스 로직 실패율

- `biz_fail_rate`가 **99.95%** → 거의 모든 요청이 비즈니스 로직 상 실패(중복 삽입 허용됨)

### 2. HTTP 지표

- `p(95)` 응답시간: **198.58ms** → 매우 빠름
- 평균 응답시간: **145.66ms**, 99% 타일도 224ms 수준
- 성능 자체는 우수하지만, 이는 락이나 제약이 없어 경합 처리를 안 해서 빠르게 끝난 것

### 3. 처리량

- **341 req/s** 처리 → 같은 환경에서 락/제약 조건 있을 때보다 확연히 높음
- 제약 없는 삽입으로 DB가 충돌 없이 바로 insert 처리

### 4. DB 지표

- MySQL Row Locks: 0 → 락 대기 없음
- InnoDB `Innodb_row_lock_waits`도 증가하지 않음 → 동시성 제어가 전혀 안 됨
- 결과 테이블 확인 시 `dupl1`이 room_id=78에 다수 삽입 → 데이터 무결성 깨짐

### 결론

- 무 설정 상태에서 성능(응답속도·처리량)은 가장 높음
- 그러나 비즈니스 로직 실패율이 거의 100%로, 데이터 무결성을 보장하지 못함

---

## 비관적 락

<img alt="image" src="https://github.com/user-attachments/assets/18fae320-dec8-45f4-a316-8c08de56ee80" />
<img alt="image" src="https://github.com/user-attachments/assets/141cf522-c423-4b37-aecb-ae1ca87eeecd" />


### 1. 비즈니스 로직 실패율

- `biz_fail_rate` = **0.07% (4건/5539건)**
- 락 충돌 상황에서 극히 일부 요청만 Deadlock으로 실패
- 대부분의 중복 삽입 요청이 제어됨 → 데이터 무결성 보장

### 2. HTTP 지표

- `p(95)` 응답시간: **409.74ms** (무설정보다 증가)
- 평균 응답시간: **270.98ms**, 최대값 **1.53s** → 락 경합 시 지연 발생
- 응답은 모두 `200 OK`였음 → Deadlock 발생 시에도 예외 처리되어 HTTP 에러는 없음

### 3. 처리량

- **183 req/s** 처리 (무설정: ~341 req/s 대비 감소)
- 락 대기와 재시도 로직 때문에 TPS는 줄었지만, 데이터 정합성을 확보

### 4. DB 지표

- MySQL `row lock waits` 지표 증가 (그래프에서 확인됨)
- Deadlock 4건 발생 → InnoDB가 교착상태 해소를 위해 일부 트랜잭션을 강제 중단
- 그 외 대부분의 요청은 정상적으로 반영됨
- 최종 테이블 확인 시 `dupl1`은 단 1건만 존재 → 중복 데이터 삽입 방지 성공

### 결론

성능은 하락했으나, 무결성 확보함. Deadlock이 소수 발생했지만 전체 실패율은 0.07% 수준으로 관리 가능

- 데드락 로그
    
    ```java
    2025-10-28T15:38:23.494+09:00 ERROR 1 --- [http-nio-8080-exec-1] c.e.exception.GlobalExceptionHandler     : could not execute statement [Deadlock found when trying to get lock; try restarting transaction] [insert into participant (active,name,room_id) values (?,?,?)]; SQL [insert into participant (active,name,room_id) values (?,?,?)]
    	2025-10-28 15:38:23.753	
    2025-10-28T15:38:23.494+09:00 ERROR 1 --- [http-nio-8080-exec-2] c.e.exception.GlobalExceptionHandler     : could not execute statement [Deadlock found when trying to get lock; try restarting transaction] [insert into participant (active,name,room_id) values (?,?,?)]; SQL [insert into participant (active,name,room_id) values (?,?,?)]
    	2025-10-28 15:38:23.749	
    2025-10-28T15:38:23.494+09:00 ERROR 1 --- [http-nio-8080-exec-4] c.e.exception.GlobalExceptionHandler     : could not execute statement [Deadlock found when trying to get lock; try restarting transaction] [insert into participant (active,name,room_id) values (?,?,?)]; SQL [insert into participant (active,name,room_id) values (?,?,?)]
    	2025-10-28 15:38:23.746	
    2025-10-28T15:38:23.494+09:00 ERROR 1 --- [http-nio-8080-exec-3] c.e.exception.GlobalExceptionHandler     : could not execute statement [Deadlock found when trying to get lock; try restarting transaction] [insert into participant (active,name,room_id) values (?,?,?)]; SQL [insert into participant (active,name,room_id) values (?,?,?)]
    	2025-10-28 15:38:23.498	
    2025-10-28T15:38:23.429+09:00 ERROR 1 --- [http-nio-8080-exec-2] o.h.engine.jdbc.spi.SqlExceptionHelper   : Deadlock found when trying to get lock; try restarting transaction
    	2025-10-28 15:38:23.498	
    2025-10-28T15:38:23.429+09:00 ERROR 1 --- [http-nio-8080-exec-4] o.h.engine.jdbc.spi.SqlExceptionHelper   : Deadlock found when trying to get lock; try restarting transaction
    	2025-10-28 15:38:23.498	
    2025-10-28T15:38:23.429+09:00 ERROR 1 --- [http-nio-8080-exec-3] o.h.engine.jdbc.spi.SqlExceptionHelper   : Deadlock found when trying to get lock; try restarting transaction
    	2025-10-28 15:38:23.498	
    2025-10-28T15:38:23.429+09:00 ERROR 1 --- [http-nio-8080-exec-1] o.h.engine.jdbc.spi.SqlExceptionHelper   : Deadlock found when trying to get lock; try restarting transaction
    ```
- 왜 데드락이 발생하였는가?
    - 두 트랜잭션이 동일한 유니크 인덱스 키(`room_id=78, name=dupl1`)에 INSERT 시도
    - 각각 인덱스 페이지에 **Gap Lock + X락**을 선점
    - 서로가 삽입을 완료하려면 **Insert Intention Lock**을 추가로 얻어야 하는데, 상대방이 이미 Gap Lock을 잡고 있어 불가능
    - 양쪽이 동시에 대기 → **Deadlock**
    - InnoDB는 교착을 감지하고 트랜잭션 (2)를 롤백시켜 데드락 해소
    
    ### 트랜잭션 별 데드락 flow
    
    ```
    트랜잭션 (1)                             트랜잭션 (2)
         |                                        |
         | INSERT dupl1                           | INSERT dupl1
         |--------------------------------------->|
         |                                        |
         |---[갭락 + X락 획득]------------------> |  (동일 인덱스 구간)
         |                                        |
         | 대기: insert intention lock            |---[갭락 + X락 획득]---
         | (2)가 점유한 영역 필요                 |                     |
         |                                        | 대기: insert intention lock
         |                                        | (1)이 점유한 영역 필요
         |                                        |
         |<----------- 교착상태 (서로 대기) ------|
         |
         | InnoDB Deadlock Detector 동작
         | → 트랜잭션 (2) 롤백 결정
         |                                        X  (ROLLBACK)
         |
         | 트랜잭션 (1) INSERT 성공
    
    ```

---

## 유니크 제약 조건

<img alt="image" src="https://github.com/user-attachments/assets/6c0c2ae8-2416-4b6c-bed2-b33ff6be2931" />
<img alt="image" src="https://github.com/user-attachments/assets/d88a8f0a-1840-48db-8977-1e19f1647f39" />

### 1. 비즈니스 로직 실패율

- `biz_fail_rate`: **0.07% (4건/5162건)**
- 실패 원인: `Duplicate entry '78-dupl1' for key 'uk_participant_room_id_name'` (DB가 유니크 제약 조건 위반으로 롤백)
- 대부분은 정상 처리, 아주 일부만 중복 삽입 경쟁에서 실패

### 2. HTTP 지표

- `p(95)` 응답시간: **491.75ms**, `p(99)`는 최대 **~870ms**
- 평균 응답시간: **290ms** → 비관적 락과 유사한 수준
- 요청 실패율(`http_req_failed`): 0% (HTTP 200 OK 응답은 모두 정상 반환됨, 애플리케이션 레벨에서 처리)

### 3. 처리량

- 처리량: **171 req/s**
- 무설정(약 341 req/s) 대비 절반 수준
- 비관적 락 적용(약 183 req/s)과 유사하지만, 극단적 데드락 없이 안정적으로 동작

### 4. DB 지표

- MySQL Row Locks: 소폭 발생 (`row_lock_waits` 증가), 하지만 비관적 락보다는 훨씬 낮음
- Deadlock 없음 → DB 자체의 유니크 인덱스 충돌만 감지
- 로그에서도 Deadlock 대신 `Duplicate entry` 예외만 확인됨

### 결론

- **데이터 무결성** 완벽히 보장 (중복 삽입 차단)
- 비관적 락과 유사한 응답속도, 하지만 처리량은 더 낮음
- 데드락은 발생하지 않고, 단순히 충돌 건이 유니크 제약 위반으로 롤백됨
- 따라서 "비관적 락"은 동시성 충돌 상황에서 데드락 리스크가 있고, "유니크 제약 조건"은 처리량 손실을 감수하더라도 안정적으로 데이터 무결성을 보장한다는 차이가 드러남

---

## 유니크 제약 조건 + Insert Ignore

- **비관적 락 문제**
    - 데드락 발생으로 일부 요청 실패 → 운영 안정성 저해
    - 락 경쟁 시 성능 하락 명확
- **유니크 제약 조건 단독 문제**
    - Duplicate Key 에러 발생 시 로그 노이즈 → 모니터링·분석 시 장애 탐지 신호를 흐림
    - 대량 동시 삽입 환경에서 불필요한 에러 핸들링 비용 증가

## INSERT IGNORE

- **구문 예시**
    
    ```sql
    INSERT IGNORE INTO participant (room_id, name, active)
    VALUES (78, 'dupl1', true);
    ```
    
- UNIQUE 제약 조건에 위배될 경우, 에러를 발생시키지 않고 해당 행을 무시
- 삽입 성공 시 정상 Insert, 중복일 경우 아무 동작 없이 성공 처리
- `affected_rows` 값으로 실제 삽입 여부 확인 가능
- **INSERT IGNORE 특성**
    - 중복 삽입 요청은 무시 → 무결성 보장 + 오류 로그 없음
    - 비즈니스적으로 "참가자 update 없음" 구조에 적합
    - 예외 처리가 필요 없어 애플리케이션 코드 단순화

<img alt="image" src="https://github.com/user-attachments/assets/4714d14b-84d1-4302-9cc5-8dff8326a628" />
<img alt="image" src="https://github.com/user-attachments/assets/045c1930-785f-4762-9e4e-3d5255cce3d2" />

### 1. 비즈니스 로직 실패율

- `biz_fail_rate = 0.00%`
- 모든 요청에서 **중복 삽입 차단 성공**, 비즈니스 실패 없음
- 이전 방식(락, 단순 제약) 대비 가장 안정적

---

### 2. HTTP 지표

- 응답시간 `p(95) ≈ 593.5ms` → 여전히 1초 이내, 안정적
- 평균 응답시간: **273.96ms**
- 99% 타일도 895ms 수준 → outlier도 수용 가능 범위
- `http_req_failed = 0%` → 네트워크/서버 에러 없음
- **예외 로그도 발생하지 않아** 운영 노이즈 최소화

---

### 3. 처리량

- 처리량 **~181 req/s**
- 비관적 락(183 req/s)과 거의 동일, 유니크 제약+예외 처리(171 req/s)보다 우수
- **에러 처리 없이 높은 안정성**으로 TPS 확보

---

### 4. DB 지표

- MySQL Row Locks: 일부 대기 발생 (`~1400`) → 삽입 경쟁 시도는 존재
- 하지만 Deadlock 없음, 삽입 충돌은 **DB 레벨에서 무시(IGNORE)** 처리됨
- 테이블 결과 확인: `dupl1`은 **단 1개 row만 삽입**, 데이터 무결성 완전 보장
- 로그에 불필요한 `ERROR` 출력 없음

## 결론

이번 기회를 통해 세 가지 접근(비관적 락, 유니크 제약 조건, 유니크 제약 조건 + `INSERT IGNORE`)을 비교

1. **비관적 락 (Pessimistic Lock)**
    - 장점: 데이터 무결성 보장, 중복 삽입 원천 차단
    - 단점: Deadlock 발생 가능, 트랜잭션 충돌 시 에러 로그 증가, TPS 하락
    - 결과: 처리량은 확보했지만 운영 안정성 측면에서 부담이 존재
2. **유니크 제약 조건 (Unique Constraint + 예외 처리)**
    - 장점: DB 레벨에서 중복 방지, 애플리케이션 단 단순화
    - 단점: 충돌 시 `Duplicate entry` 예외 발생 → 로그가 과도하게 남을 수 있음
    - 결과: 데이터 무결성은 확보되지만, 운영 환경에서 로그 노이즈 증가
3. **유니크 제약 조건 + `INSERT IGNORE`**
    - 장점:
        - 충돌 발생 시 DB가 조용히 무시 → 예외 로그 없음
        - Deadlock 발생 없음
        - 데이터 무결성 유지(중복 row 미삽입)
    - 단점: 삽입 실패 여부를 애플리케이션 단에서 직접 알 수 없음 → 필요한 경우 `ROW_COUNT()` 조회 필요
    - 결과: **성능(TPS)·안정성·운영성**을 모두 균형 있게 만족. 이번 실험 조건에서는 최적의 전략
4. **종합 분석**
- 성능만 고려하면 "무설정"이 가장 빠르지만, 데이터 무결성 붕괴
- 데이터 무결성을 최우선하면 "비관적 락”이 필요하지만 Deadlock 위험으로 운영 복잡성 증가
- 안정성과 운영성을 함께 고려하면 "유니크 제약 조건 + `INSERT IGNORE`"가 가장 합리적

## 부록

- 무설정 k6 실행 결과
    
    ```java
    █ THRESHOLDS
    
      biz_fail_rate
      ✗ 'rate<0.01' rate=99.95%
    
      http_req_duration
      ✓ 'p(95)<1000' p(95)=198.58ms
    
      http_req_failed
      ✓ 'rate<0.05' rate=0.00%     
    
    █ TOTAL RESULTS
    
      checks_total.......: 20540  682.759396/s
      checks_succeeded...: 50.02% 10275 out of 20540
      checks_failed......: 49.97% 10265 out of 20540
    
      ✓ status is 200  
      ✗ no server error
        ↳  0% — ✓ 5 / ✗ 10265
    
      CUSTOM
      biz_fail_rate..................: 99.95% 10265 out of 10270
    
      HTTP
      http_req_duration..............: min=38.42ms avg=145.66ms med=125.41ms max=3.27s p(90)=190.29ms p(95)=198.58ms p(99)=224.34ms
        { expected_response:true }...: min=38.42ms avg=145.66ms med=125.41ms max=3.27s p(90)=190.29ms p(95)=198.58ms p(99)=224.34ms
      http_req_failed................: 0.00%  0 out of 10270    
      http_reqs......................: 10270  341.379698/s
    
      EXECUTION    
      iteration_duration.............: min=38.62ms avg=146.2ms  med=125.85ms max=3.29s p(90)=191.02ms p(95)=199.28ms p(99)=224.54ms
      iterations.....................: 10270  341.379698/s      
      vus............................: 50     min=50             max=50
      vus_max........................: 50     min=50             max=50
    
      NETWORK      
      data_received..................: 3.6 MB 120 kB/s          
      data_sent......................: 2.1 MB 68 kB/s
    
    running (0m30.1s), 00/50 VUs, 10270 complete and 0 interrupted iterations
    pessimistic_lock_test ✓ [ 100% ] 50 VUs  30s
    time="2025-10-28T06:03:19Z" level=error msg="thresholds on metrics 'biz_fail_rate' have been crossed"
    ```
    
- 비관적 락 k6 실행 결과
    
    ### k6 실행 결과
    
    ```java
    █ THRESHOLDS
    
      biz_fail_rate
      ✓ 'rate<0.01' rate=0.07%
    
      http_req_duration
      ✓ 'p(95)<1000' p(95)=484.59ms
    
      http_req_failed
      ✓ 'rate<0.05' rate=0.00%
    
    █ TOTAL RESULTS
    
      checks_total.......: 10488  347.503743/s
      checks_succeeded...: 99.96% 10484 out of 10488
      checks_failed......: 0.03%  4 out of 10488
    
      ✓ status is 200
      ✗ no server error
        ↳  99% — ✓ 5240 / ✗ 4
    
      CUSTOM
      biz_fail_rate..................: 0.07%  4 out of 5244
    
      HTTP
      http_req_duration..............: min=11.73ms avg=286.17ms med=273.12ms max=1.48s p(90)=405.74ms p(95)=484.59ms p(99)=601.46ms
        { expected_response:true }...: min=11.73ms avg=286.17ms med=273.12ms max=1.48s p(90)=405.74ms p(95)=484.59ms p(99)=601.46ms
      http_req_failed................: 0.00%  0 out of 5244
      http_reqs......................: 5244   173.751872/s
    
      EXECUTION
      iteration_duration.............: min=12.84ms avg=286.96ms med=275.03ms max=1.5s  p(90)=406.08ms p(95)=484.91ms p(99)=601.84ms
      iterations.....................: 5244   173.751872/s
      vus............................: 50     min=50        max=50
      vus_max........................: 50     min=50        max=50
    
      NETWORK
      data_received..................: 1.6 MB 54 kB/s
      data_sent......................: 1.0 MB 35 kB/s
    
    running (0m30.2s), 00/50 VUs, 5244 complete and 0 interrupted iterations
    pessimistic_lock_test ✓ [ 100% ] 50 VUs  30s
    ```
    
    ### 데드락 에러 로그
    
    ```
    2025-10-28T15:38:23.494+09:00 ERROR 1 --- [http-nio-8080-exec-1] c.e.exception.GlobalExceptionHandler     : could not execute statement [Deadlock found when trying to get lock; try restarting transaction] [insert into participant (active,name,room_id) values (?,?,?)]; SQL [insert into participant (active,name,room_id) values (?,?,?)]
    	2025-10-28 15:38:23.753	
    2025-10-28T15:38:23.494+09:00 ERROR 1 --- [http-nio-8080-exec-2] c.e.exception.GlobalExceptionHandler     : could not execute statement [Deadlock found when trying to get lock; try restarting transaction] [insert into participant (active,name,room_id) values (?,?,?)]; SQL [insert into participant (active,name,room_id) values (?,?,?)]
    	2025-10-28 15:38:23.749	
    2025-10-28T15:38:23.494+09:00 ERROR 1 --- [http-nio-8080-exec-4] c.e.exception.GlobalExceptionHandler     : could not execute statement [Deadlock found when trying to get lock; try restarting transaction] [insert into participant (active,name,room_id) values (?,?,?)]; SQL [insert into participant (active,name,room_id) values (?,?,?)]
    	2025-10-28 15:38:23.746	
    2025-10-28T15:38:23.494+09:00 ERROR 1 --- [http-nio-8080-exec-3] c.e.exception.GlobalExceptionHandler     : could not execute statement [Deadlock found when trying to get lock; try restarting transaction] [insert into participant (active,name,room_id) values (?,?,?)]; SQL [insert into participant (active,name,room_id) values (?,?,?)]
    	2025-10-28 15:38:23.498	
    2025-10-28T15:38:23.429+09:00 ERROR 1 --- [http-nio-8080-exec-2] o.h.engine.jdbc.spi.SqlExceptionHelper   : Deadlock found when trying to get lock; try restarting transaction
    	2025-10-28 15:38:23.498	
    2025-10-28T15:38:23.429+09:00 ERROR 1 --- [http-nio-8080-exec-4] o.h.engine.jdbc.spi.SqlExceptionHelper   : Deadlock found when trying to get lock; try restarting transaction
    	2025-10-28 15:38:23.498	
    2025-10-28T15:38:23.429+09:00 ERROR 1 --- [http-nio-8080-exec-3] o.h.engine.jdbc.spi.SqlExceptionHelper   : Deadlock found when trying to get lock; try restarting transaction
    	2025-10-28 15:38:23.498	
    2025-10-28T15:38:23.429+09:00 ERROR 1 --- [http-nio-8080-exec-1] o.h.engine.jdbc.spi.SqlExceptionHelper   : Deadlock found when trying to get lock; try restarting transaction
    ```
    
- 유니크 제약 조건 k6 실행 결과
    
    ```java
    █ THRESHOLDS
    
    biz_fail_rate
    ✓ 'rate<0.01' rate=0.07%
    
    http_req_duration
    ✓ 'p(95)<1000' p(95)=491.75ms
    
    http_req_failed
    ✓ 'rate<0.05' rate=0.00%
    
    █ TOTAL RESULTS
    
    checks_total.......: 10324  342.720099/s
    checks_succeeded...: 99.96% 10320 out of 10324
    checks_failed......: 0.03%  4 out of 10324
    
    ✓ status is 200
    ✗ no server error
    ↳  99% — ✓ 5158 / ✗ 4
    
    CUSTOM
    biz_fail_rate..................: 0.07%  4 out of 5162
    
    HTTP
    http_req_duration..............: min=69.68ms avg=290.58ms med=274.97ms max=1.8s  p(90)=408.39ms p(95)=491.75ms p(99)=870.17ms
    { expected_response:true }...: min=69.68ms avg=290.58ms med=274.97ms max=1.8s  p(90)=408.39ms p(95)=491.75ms p(99)=870.17ms
    http_req_failed................: 0.00%  0 out of 5162
    http_reqs......................: 5162171.36005/s
    
    EXECUTION
    iteration_duration.............: min=69.93ms avg=291.22ms med=275.49ms max=1.81s p(90)=408.83ms p(95)=492.19ms p(99)=872.2ms
    iterations.....................: 5162171.36005/s
    vus............................: 50  min=50  max=50
    vus_max........................: 50  min=50  max=50
    
    NETWORK
    data_received..................: 1.6 MB 54 kB/s
    data_sent......................: 1.0 MB 34 kB/s
    
    running (0m30.1s), 00/50 VUs, 5162 complete and 0 interrupted iterations
    pessimistic_lock_test ✓ [ 100% ] 50 VUs  30s
    
    ```
    
    ### 제약 조건 에러 로그
    
    ```
    2025-10-28T16:36:47.204+09:00 ERROR 1 --- [http-nio-8080-exec-1] c.e.exception.GlobalExceptionHandler     : Transaction silently rolled back because it has been marked as rollback-only
    	2025-10-28 16:36:47.376	
    2025-10-28T16:36:47.203+09:00 ERROR 1 --- [http-nio-8080-exec-5] c.e.exception.GlobalExceptionHandler     : Transaction silently rolled back because it has been marked as rollback-only
    	2025-10-28 16:36:47.373	
    2025-10-28T16:36:47.203+09:00 ERROR 1 --- [http-nio-8080-exec-4] c.e.exception.GlobalExceptionHandler     : Transaction silently rolled back because it has been marked as rollback-only
    	2025-10-28 16:36:47.371	
    2025-10-28T16:36:47.204+09:00 ERROR 1 --- [http-nio-8080-exec-3] c.e.exception.GlobalExceptionHandler     : Transaction silently rolled back because it has been marked as rollback-only
    	2025-10-28 16:36:47.370	
    2025-10-28T16:36:47.136+09:00 ERROR 1 --- [http-nio-8080-exec-5] o.h.engine.jdbc.spi.SqlExceptionHelper   : Duplicate entry '78-dupl1' for key 'participant.uk_participant_room_id_name'
    	2025-10-28 16:36:47.370	
    2025-10-28T16:36:47.136+09:00 ERROR 1 --- [http-nio-8080-exec-3] o.h.engine.jdbc.spi.SqlExceptionHelper   : Duplicate entry '78-dupl1' for key 'participant.uk_participant_room_id_name'
    	2025-10-28 16:36:47.370	
    2025-10-28T16:36:47.135+09:00 ERROR 1 --- [http-nio-8080-exec-4] o.h.engine.jdbc.spi.SqlExceptionHelper   : Duplicate entry '78-dupl1' for key 'participant.uk_participant_room_id_name'
    	2025-10-28 16:36:47.370	
    2025-10-28T16:36:47.135+09:00 ERROR 1 --- [http-nio-8080-exec-1] o.h.engine.jdbc.spi.SqlExceptionHelper   : Duplicate entry '78-dupl1' for key 'participant.uk_participant_room_id_name'
    2025-10-28 16:36:47.370	
    2025-10-28T16:36:47.135+09:00  WARN 1 --- [http-nio-8080-exec-5] o.h.engine.jdbc.spi.SqlExceptionHelper   : SQL Error: 1062, SQLState: 23000
    	2025-10-28 16:36:47.370	
    2025-10-28T16:36:47.135+09:00  WARN 1 --- [http-nio-8080-exec-3] o.h.engine.jdbc.spi.SqlExceptionHelper   : SQL Error: 1062, SQLState: 23000
    	2025-10-28 16:36:47.370	
    2025-10-28T16:36:47.135+09:00  WARN 1 --- [http-nio-8080-exec-1] o.h.engine.jdbc.spi.SqlExceptionHelper   : SQL Error: 1062, SQLState: 23000
    	2025-10-28 16:36:47.370	
    2025-10-28T16:36:47.135+09:00  WARN 1 --- [http-nio-8080-exec-4] o.h.engine.jdbc.spi.SqlExceptionHelper   : SQL Error: 1062, SQLState: 23000
    ```
    
- 유니크 제약 조건 + Insert Ignore k6 실행 결과
    
    ```
    █ THRESHOLDS
    
    biz_fail_rate
    ✓ 'rate<0.01' rate=0.00%
    
    http_req_duration
    ✓ 'p(95)<1000' p(95)=400.64ms
    
    http_req_failed
    ✓ 'rate<0.05' rate=0.00%
    
    █ TOTAL RESULTS
    
    checks_total.......: 12616   417.828693/s
    checks_succeeded...: 100.00% 12616 out of 12616
    checks_failed......: 0.00%   0 out of 12616
    
    ✓ status is 200
    ✓ no server error
    
    CUSTOM
    biz_fail_rate..................: 0.00%  0 out of 6308
    
    HTTP
    http_req_duration..............: min=41.78ms avg=238.06ms med=203.1ms  max=1.45s p(90)=382.75ms p(95)=400.64ms p(99)=492.25ms
      { expected_response:true }...: min=41.78ms avg=238.06ms med=203.1ms  max=1.45s p(90)=382.75ms p(95)=400.64ms p(99)=492.25ms
    http_req_failed................: 0.00%  0 out of 6308
    http_reqs......................: 6308   208.914347/s
    
    EXECUTION
    iteration_duration.............: min=41.95ms avg=238.57ms med=203.62ms max=1.48s p(90)=383.07ms p(95)=400.95ms p(99)=492.53ms
    iterations.....................: 6308   208.914347/s
    vus............................: 50     min=50        max=50
    vus_max........................: 50     min=50        max=50
    
    NETWORK
    data_received..................: 2.0 MB 65 kB/s
    data_sent......................: 1.3 MB 42 kB/s
    
    running (0m30.2s), 00/50 VUs, 6308 complete and 0 interrupted iterations
    pessimistic_lock_test ✓ [ 100% ] 50 VUs  30s
    ```