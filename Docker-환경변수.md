# 문제 상황
<img width="1056" height="569" alt="image" src="https://github.com/user-attachments/assets/5170567a-b167-4612-977f-5b8bdcace7ba" />

.env.docker에 설정한 IMAGE_NAME이 읽히지 않는다.

---

# **호스트 단계(.env) vs 컨테이너 단계(.env.docker)**

|**구분**|**위치 / 시점**|**주 목적**|**컨테이너 내부에서 보이나?**|**누락 시 대표 에러**|
|---|---|---|---|---|
|**.env**|docker compose up **파싱 직전** 호스트에서 읽힘|Compose 파일 안 ${VAR} **문자열 치환**|❌ (치환 후 폐기)|이미지 이름/태그 치환 실패 → _이미지 pull/tag 실패_|
|**.env.docker** ( env_file: )|컨테이너 **생성 직전**|애플리케이션이 실행 중 사용할 **런타임 환경변수 주입**|✅ (echo $SPRING_DATASOURCE_URL)|앱 설정값 미존재 → _DB 비밀번호/토큰 없음으로 부팅 실패_|

> **핵심 구분**: .env = _“YAML 완성용 치환 값”_, .env.docker = _“컨테이너 안에서 살아있는 실행 값”_.

### ENV 흐름 다이어그램

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant Compose as docker compose (파싱)
    participant DotEnv as .env
    participant EnvFile as .env.docker
    participant App as Container(app)

    Dev->>Compose: docker compose up
    Compose->>DotEnv: ${IMAGE_NAME} 치환값 로드
    Note right of Compose: 여기까지는 호스트 파싱 단계
    Compose->>EnvFile: env_file=.env.docker 읽기
    EnvFile-->>App: 런타임 ENV 주입
    App-->>Dev: 애플리케이션 실행 (DB PW / TOKEN 사용)

