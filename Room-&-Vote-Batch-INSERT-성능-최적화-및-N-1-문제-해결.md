본 문서는 아인슈타임(Estime) 프로젝트에서 대량의 데이터 처리가 예상되는 `Room`, `RoomAvailableSlot`, `Vote`, `CompactVote` 엔티티의 Batch INSERT 최적화 과정과
N+1 문제 해결 과정을 기술합니다.

## 1. 배경 및 목적

서비스 특성상 사용자가 투표를 할 때 다수의 시간 슬롯(Vote)을 한 번에 선택하거나, 방 생성 시 다수의 가능한 시간대(RoomAvailableSlot)를 생성해야 합니다. 이 과정에서 대량의 INSERT 쿼리가
발생하며, 이를 최적화하지 않을 경우 DB 성능 저하가 우려되었습니다.

초기에는 ID 전략으로 `RoomSession`에도 사용하고 있는 `TSID` 도입을 고려했으나, 검증 결과 기존 복합키(`@EmbeddedId`) 전략과 적절한 JDBC 설정만으로도 충분한 성능 최적화가
가능함을 확인했습니다.

## 2. 결론 요약

### 2.1 Entity별 최적화 전략

|          엔티티          |    PK 전략     |   Batch INSERT    | N+1 발생 여부 | 비고                                                              |
|:---------------------:|:------------:|:-----------------:|:---------:|:----------------------------------------------------------------|
|       **Room**        |  `IDENTITY`  | 불가 (but 단건이라 문제X) |    없음     | 방 생성은 빈도가 낮고 1건씩 발생하므로 성능 영향 미비                                 |
| **RoomAvailableSlot** | `EmbeddedId` |        가능         |    없음     | 부모(`Room`)와 `CascadeType.ALL`로 저장 시 ID 생성 및 조회 없이 Batch 처리됨     |
|       **Vote**        | `EmbeddedId` |        가능         |    없음     | `Persistable` 인터페이스 구현으로 `isNew()` 로직 최적화 (merge로 인한 SELECT 제거) |
|    **CompactVote**    | `EmbeddedId` |        가능         |    없음     | 위와 동일                                                           |

`@EmbeddedId` (복합키)를 사용하는 엔티티는 AUTO INCREMENT를 사용하지 않으므로, Hibernate의 Batch INSERT 제약(IDENTITY 사용 시 Batch 불가)을 받지 않습니다.

### 2.2 핵심 설정

Batch INSERT가 MySQL의 Multi-value INSERT(`VALUES (...), (...)`)로 실행되려면 JDBC URL에 반드시 다음 설정이 필요합니다.

```properties
rewriteBatchedStatements=true
```

---

## 3. 초기 가설 및 분석 과정

### 3.1 초기 문제 인식

Room 저장 시 N+1 INSERT 문제가 발생한다는 이슈가 제기되었습니다.

```
Room 생성 + 슬롯 저장 흐름 (예상):
┌─────────────────────────────────────────────────────────┐
│ 1. Room INSERT → DB가 ID 생성 → flush 필요             │
│ 2. 생성된 Room.id 획득                                  │
│ 3. RoomAvailableSlot N개 INSERT (각각 개별 INSERT)      │
└─────────────────────────────────────────────────────────┘
결과: N+1개의 개별 INSERT 문 발생 (batch 미적용)
```

### 3.2 초기 가설: TSID 도입 필요

Room이 `@GeneratedValue(IDENTITY)` 전략을 사용하기 때문에:

- Hibernate가 batch insert를 수행하지 않음
- IDENTITY는 DB에서 ID를 생성하므로, 각 INSERT 후 생성된 ID를 즉시 가져와야 함
- 이로 인해 cascade로 저장되는 RoomAvailableSlot도 batch로 묶이지 않을 것으로 예상

초기 해결 방안: Room의 PK 전략을 TSID(Time-Sorted Unique Identifier)로 변경하여 애플리케이션에서 ID를 생성하면 batch insert 가능할 것이라 판단

### 3.3 분석 방법

#### Step 1: Hibernate Statistics 확인

```java

@Test
void countInsertQueriesForRoomSave() {
    final Statistics statistics = sessionFactory.getStatistics();
    statistics.setStatisticsEnabled(true);
    statistics.clear();

    roomRepository.save(room);  // Room + 4개 슬롯
    entityManager.flush();

    System.out.println("Entity Insert Count: " + statistics.getEntityInsertCount());
    System.out.println("Prepared Statement Count: " + statistics.getPrepareStatementCount());
}
```

결과:
- Entity Insert Count: 5 (Room 1 + RoomAvailableSlot 4)
- Prepared Statement Count: 2 (SQL 종류: room INSERT, room_available_slot INSERT)

Prepared Statement가 2개라는 것은 SQL 종류가 2개라는 의미이며, 실제 DB 실행 횟수는 알 수 없었습니다.

#### Step 2: MySQL General Query Log로 실제 쿼리 확인

Hibernate 로그가 아닌 MySQL에서 실제 실행된 쿼리를 확인하기 위해 General Query Log를 활성화했습니다.

```bash
# MySQL 컨테이너에서 General Log 위치 확인
mysql> SHOW VARIABLES LIKE 'general_log%';
+------------------+---------------------------------+
| Variable_name    | Value                           |
+------------------+---------------------------------+
| general_log      | ON                              |
| general_log_file | /var/lib/mysql/xxxxx.log        |
+------------------+---------------------------------+

# 로그 확인
tail -100 /var/lib/mysql/xxxxx.log | grep -i room
```

#### Step 3: 실제 쿼리 확인 결과

```sql
2026-01-22T07:04:23.795961Z  12 Query  insert into room (active,created_at,deadline,session,title)
                                       values (1,'2026-01-22 07:04:24','3000-01-06 09:00:00','0P8C7ESS9J9CJ','아인슈타임 회의')

2026-01-22T07:04:23.866556Z  12 Query  insert into room_available_slot (room_id,slot_code)
                                       values (1,91088658),(1,91088659),(1,91088660),(1,91088661),
                                              (1,91088662),(1,91088663),(1,91088664),(1,91088665),
                                              (1,91088914),(1,91088915),(1,91088916),(1,91088917),
                                              (1,91088918),(1,91088919),(1,91088920),(1,91088921)
```

쿼리를 확인해본 결과, 16개 슬롯이 "1개의 Multi-value INSERT"로 이미 저장되고 있었습니다!

### 3.4 초기 가설이 틀렸던 이유

| 예상                                          | 실제                        |
|---------------------------------------------|---------------------------|
| Room의 IDENTITY가 RoomAvailableSlot batch에 영향 | 영향 없음                     |
| N+1 개별 INSERT 발생                            | 1개의 Multi-value INSERT 발생 |
| TSID 변경 필요                                  | 불필요                       |

1. RoomAvailableSlot은 `@EmbeddedId`(복합키)를 사용하여 애플리케이션에서 ID를 구성
2. DB에서 ID를 생성하지 않으므로 IDENTITY 제약이 없음
3. Room.id는 cascade 저장 전에 이미 획득되어 있어 RoomAvailableSlot 저장에 영향 없음
4. `rewriteBatchedStatements=true` 설정이 Multi-value INSERT 변환의 핵심

### 3.5 추가 검증: batch_size 설정 적용 확인

설정이 실제로 적용되는지 확인하기 위해 `batch_size`를 변경하여 테스트했습니다.

```yaml
# application-test.yml
spring:
  jpa:
    properties:
      hibernate:
        jdbc:
          batch_size: 2  # 기본값 50에서 2로 변경
```

결과 비교:

| batch_size | 슬롯 4개 저장 시 INSERT 횟수 |
|------------|----------------------|
| 50 (기본값)   | 1회 (4개 모두 포함)        |
| 2          | 2회 (2개씩 분리)          |

```sql
-- batch_size=50
INSERT INTO room_available_slot (room_id, slot_code)
VALUES (1, 30996),
       (1, 30997),
       (1, 30998),
       (1, 30999);

-- batch_size=2
INSERT INTO room_available_slot (room_id, slot_code)
VALUES (1, 30996),
       (1, 30997);
INSERT INTO room_available_slot (room_id, slot_code)
VALUES (1, 30998),
       (1, 30999);
```

결과적으로 Hibernate batch 설정이 정상 적용되고 있음을 확인하였습니다.

---

## 4. N+1 문제 분석 및 해결 (Vote)

### 4.1 문제 상황: Vote/CompactVote 저장 시 N+1

`Vote`와 `CompactVote`는 복합키를 사용하지만, `saveAll()` 호출 시 각 엔티티마다 `SELECT` 쿼리가 먼저 실행(N+1 문제) 되는 현상이 발생했습니다.

#### Spring Data JPA `save()` 동작 원리

```java
// SimpleJpaRepository.java
@Override
public <S extends T> S save(S entity) {
    if (entityInformation.isNew(entity)) {
        em.persist(entity);  // 새 엔티티 → INSERT
        return entity;
    } else {
        return em.merge(entity);  // 기존 엔티티 → SELECT 후 UPDATE/INSERT
    }
}
```

`isNew()` 기본 판단 기준:

- ID가 `null`이면 → 새 엔티티 → `persist()`
- ID가 `null`이 아니면 → 기존 엔티티 → `merge()`

문제: `@EmbeddedId`(복합키)를 사용하면 ID 객체가 항상 존재(not null)하므로, Spring Data JPA는 이를 기존 엔티티로 판단하여 `merge()`를 호출합니다.

`merge()` 동작:

1. 해당 ID로 DB에서 기존 데이터 **SELECT**
2. 존재하면 UPDATE, 존재하지 않으면 INSERT

-> 결과적으로 새로운 Vote를 저장할 때마다 불필요한 SELECT가 발생합니다.

### 4.2 해결 방안: `Persistable` 구현

Spring Data JPA의 `Persistable<ID>` 인터페이스를 구현하여 `isNew()` 메서드를 오버라이딩했습니다. 이를 통해 Hibernate에게 "이 엔티티는 확실히 새로운 엔티티다"라고 명시적으로
알려주어 `SELECT` 과정을 생략하게 만들었습니다.

```java

@Entity
public class Vote implements Persistable<VoteId> {
    @EmbeddedId
    private VoteId id;

    @Transient
    private boolean isNew = true; // 기본값 true

    @Override
    public boolean isNew() {
        return isNew; // 항상 true 반환 (저장 시점)
    }

    @PostLoad
    @PostPersist
    void markNotNew() {
        this.isNew = false; // 저장 후에는 false로 변경
    }

    // ...
}
```

### 4.3 주의사항: `equals`/`hashCode`

`Persistable` 구현을 위해 추가된 `isNew` 필드가 Lombok의 `@EqualsAndHashCode`에 포함될 경우, 엔티티의 상태(저장 전/후)에 따라 동등성이 변하게 되어 `Set` 컬렉션 사용
시 `DuplicateKeyException` 등의 버그를 유발할 수 있습니다.
따라서 반드시 비즈니스 키(ID) 만을 사용하여 동등성을 비교하도록 설정해야 합니다.

```java

@EqualsAndHashCode(of = "id") // id만 사용해서 동등성을 비교하도록 설정
public class Vote { ...
}
```

---

## 5. 검증 환경 및 과정

### 5.1 Testcontainers & MySQL General Log

실제 발생하는 쿼리를 정확히 검증하기 위해 Testcontainers의 MySQL 컨테이너에 `general_log` 옵션을 활성화하여 모든 쿼리를 기록하고 파싱했습니다.

```java
// TestContainersConfig.java
new MySQLContainer<>("mysql:8.0")
        .

withUrlParam("rewriteBatchedStatements","true") // Batch 활성화
    .

withCommand("--general-log=1","--general-log-file=/var/log/mysql/general.log"); // 로그 활성화
```

### 5.2 검증 결과 (Log 확인)

#### Case 1: RoomAvailableSlot (4개 저장)

```sql
-- Before (최적화 전): 4번의 INSERT
INSERT INTO room_available_slot...;
INSERT INTO room_available_slot...;
INSERT INTO room_available_slot...;
INSERT INTO room_available_slot...;

-- After (최적화 후): 1번의 Multi-value INSERT
INSERT INTO room_available_slot (room_id, slot_code)
VALUES (1, 30996),
       (1, 30997),
       (1, 30998),
       (1, 30999);
```

#### Case 2: Vote (10개 저장)

`Persistable` 적용 전에는 10번의 SELECT와 10번의 INSERT가 발생했으나, 적용 후에는 0번의 SELECT와 1번의 INSERT만 발생함을 확인했습니다.
