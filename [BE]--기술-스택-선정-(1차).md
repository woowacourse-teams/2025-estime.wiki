
영역 | 핵심 키워드 | 세부 내용
-- | -- | --
Spring | 숙련도 | 팀 전원 우테코 레벨 2 수료
  | 레퍼런스 풍부 | 강의·한국어 블로그·오픈소스·공식문서
  | 신뢰성 | 장기간 업데이트 & 지속 가능성
  |   |  
Lombok | 보일러플레이트 제거 | Getter/Setter, 생성자, equals 등 자동 생성
  | 개발 집중도↑ | 핵심 로직에만 집중
  | 의도 강조 | 예외 상황은 직접 메서드 구현 → “여기엔 로직이 있다” 표시 (예: getId() 재정의)
  | 주의사항 | https://kwonnam.pe.kr/wiki/java/lombok/pitfall
  |   |  
Spring Data JPA | 더티 체킹 | 엔티티 변경 → 자동 SQL 전송
  | 생산성 | CRUD 자동화, SQL 작성 최소화
  | 유지보수 | 스키마 변경 시 엔티티만 수정
  | 성능 | Lazy Loading
  | 확장성 | 엔티티 이벤트(@PrePersist 등), Auditing
  | 단점 인지 | https://maily.so/devpill/posts/x1zg04jkrqg
  |   |  
Swagger / OpenAPI | 협업 | 프론트 요구 즉시 반영
  | Try it out | 웹 UI에서 API 호출·검증
  | 참고 | https://tech.kakaopay.com/post/openapi-documentation/
  |   |  
QueryDSL | 타입 안전 | 컴파일 시점 오류 방지, IDE 자동완성
  | 동적 쿼리 | BooleanBuilder, 다중 where 파라미터
  | 가독성 | 메서드 체이닝
  | JPA 한계 보완 | 복잡 조인·조건 검색 수월
  | 단점 인지 | https://github.com/woowacourse/spring-roomescape-waiting/pull/318#discussion_r2109080594
|   |  
MySQL (RDBMS) | ACID | 트랜잭션·무결성
  | 풍부한 레퍼런스 | 커뮤니티·문서·예제 많음
  | SQL 친숙도 | 팀원 경험치 높음
  | Spring/JPA 친화 | 공식 가이드 다수 (MySQL 기준)
|   |  
Docker | 환경 일관성 | “내 로컬에선 되는데…” 제거
  | 배포·롤백 빠름 | 이미지 태그만 교체
  | 리소스 격리 | CPU/메모리 제한, 볼륨 분리
  | 모듈화 | 컨테이너별 버전·설정 독립
  | CI/CD 연동 | 이미지 빌드→배포 자동화
  | DB 샌드박스 | 볼륨 스냅샷·복제·초기화 용이
  | 공식 가이드 | https://spring.io/guides/gs/accessing-data-mysql?utm_source=chatgpt.com


<!-- notionvc: e8d0727b-712c-4edf-acb8-30f73577160e -->