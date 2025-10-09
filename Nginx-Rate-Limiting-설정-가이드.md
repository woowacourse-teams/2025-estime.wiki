# 개요

이 가이드는 Nginx의 Rate Limiting 기능을 사용하여 서버를 악의적인 요청과 DDoS 공격으로부터 보호하는 방법을 안내한다.

# 1. Rate Limiting 전략 분석

## 1.1 적용 방식 비교

### A. IP 기반 Rate Limiting (현재 적용)

**특징:**

- 클라이언트의 IP 주소를 기준으로 요청 횟수 제한
- Nginx의 `limit_req_zone`을 사용하여 구현

**장점:**

- Nginx 설정만으로 가능, 애플리케이션 코드 수정 불필요
- 애플리케이션 레벨 이전에 차단되어 서버 리소스 절약
- 특정 IP의 과도한 요청을 원천 차단
- Nginx 로그로 쉽게 추적 가능
- 설정 한 번으로 전체 보호

**단점:**

- 회사/학교 등 공용 네트워크에서 여러 사용자가 동일 IP 사용 시 제한
- IP 변경으로 제한 회피 가능
- 읽기/쓰기 작업에 동일한 제한 적용

### B. API별 (엔드포인트별) Rate Limiting (추후 확장 계획)

**특징:**

- 각 API 엔드포인트마다 다른 제한 적용
- Spring Boot의 `Bucket4j`, `Resilience4j` 등을 활용

**장점:**

- 엔드포인트 특성에 맞는 맞춤형 제한
- 비용이 큰 작업(DB 쓰기, SSE 연결)을 집중 보호

**단점:**

- 별도 라이브러리 및 코드 작성 필요
- 애플리케이션 레벨에서 처리되어 리소스 사용
- 다중 서버 시 `Redis`등 공유 저장소 필요

## 1.2 현재 적용 전략

**선택: IP 기반 Rate Limiting**

**이유:**

1. 즉시 효과를 볼 수 있음
2. 소규모 서비스에는 IP 기반만으로도 충분
3. 설정 관리가 단순함
4. 필요시 API별 제한 추가 가능

---

# 2. Nginx Rate Limiting 설정

## 2.1 Rate Limit 기준값 설정

### 설정 목표

- 초기에는 여유있게 설정하고 실제 사용 패턴을 모니터링한 후 점진적으로 조정
- 정상 사용자를 차단하지 않는 것이 최우선
- 명확한 악의적 트래픽(자동화 스크립트)만 차단

### 초기 설정값

| 구분 | Rate | Burst | 근거 |
| --- | --- | --- | --- |
| **일반 API** | 60r/m (분당 60회) | 100 | 정상 사용자가 여유있게 사용할 수 있는 수준 |
| **SSE 연결** | 10r/m (분당 10회) | 5 | 연결은 1회만 필요하나 재연결 시나리오 고려 |

**핵심 파라미터 설명:**

- `rate=60r/m`: 평균 속도 (분당 60회, 초당 1회)
- `burst=100`: 순간적으로 허용할 최대 요청 수 (큐에 대기)
- `nodelay`: 버스트 범위 내 요청은 즉시 처리 (대기 없음)
- `limit_req_status 429`: 제한 초과 시 HTTP 429 응답

## 2.2 nginx.conf 설정

**경로:** `/etc/nginx/nginx.conf`

```
http {
    # Rate Limiting Zone 정의
    limit_req_zone $binary_remote_addr zone=api_general:10m rate=60r/m;
    limit_req_zone $binary_remote_addr zone=api_sse:10m rate=10r/m;

    # Rate limit 로그 레벨 (warn으로 설정하여 모니터링)
    limit_req_log_level warn;
    limit_req_status 429;

    # 기본 설정들...
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;
}

```

**메모리 할당 설명:**

- `10m`: 10MB 메모리 할당
- 약 160,000개의 IP 주소 추적 가능

## 2.3 Virtual Host 설정 (sites-available/default)

**경로:** `/etc/nginx/sites-available/default`

```
server {
    root /var/www/html;
    server_name prod.estime.today;

    # SSE 엔드포인트 (장시간 연결, 낮은 제한)
    location ^~ /api/v1/sse {
        # =================================================================
        # limit_req 설정
        # =================================================================
        limit_req zone=api_sse burst=5 nodelay;

        # 백엔드 서버로 요청 전달
        proxy_pass          <http://127.0.0.1:8081>;

        # SSE 스트리밍을 위한 필수 설정
        proxy_http_version  1.1;
        proxy_set_header    Connection '';
        proxy_buffering     off;
        proxy_cache         off;

        # 클라이언트 원본 정보를 백엔드로 전달
        proxy_set_header    Host $host;
        proxy_set_header    X-Real-IP $remote_addr;
        proxy_set_header    X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header    X-Forwarded-Proto $scheme;

        # 연결 타임아웃을 길게 설정 (24시간)
        proxy_read_timeout  86400s;
    }

    # 일반 API 엔드포인트
    location ~ ^/(api|docs|swagger-ui|v3/api-docs|actuator) {
        limit_req zone=api_general burst=100 nodelay;

        # Docker 컨테이너의 호스트 포트로 모든 요청을 전달
        proxy_pass <http://127.0.0.1:8081>;

        # 클라이언트의 원래 요청 정보를 백엔드에 전달
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        return 404; # Not Found
    }

    listen [::]:443 ssl ipv6only=on; # managed by Certbot
    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/prod.estime.today/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/prod.estime.today/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
    if ($host = prod.estime.today) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    listen 80 ;
    listen [::]:80 ;
    server_name prod.estime.today;
    return 404; # managed by Certbot
}

```

## 3. 설정 적용 및 테스트

### 3.1 설정 파일 검증

```bash
# Nginx 설정 검증
sudo nginx -t

```

### 3.2 서비스 재시작

```bash
# Nginx 재시작 (설정 reload)
sudo systemctl reload nginx

```

### 3.3 Rate Limit 테스트

```bash
# 1. 정상 케이스 (60회 요청 - 성공해야 함)
for i in {1..60}; do
    curl -s -o /dev/null -w "%{http_code}\\n" <https://prod.estime.today/api/v1/rooms/0N6N8SGKGP0C2>
    sleep 1
done

# 2. 초과 케이스 (100회 연속 빠른 요청 - burst 이후 429 발생)
for i in {1..100}; do
    curl -s -o /dev/null -w "%{http_code}\\n" <https://prod.estime.today/api/v1/rooms/0N6N8SGKGP0C2>
done

# 3. SSE 엔드포인트 테스트
for i in {1..15}; do
    curl -s -o /dev/null -w "%{http_code}\\n" <https://prod.estime.today/api/v1/sse/rooms/{session}/stream>
    sleep 6
done

```

## 4. 모니터링

### 4.1 Rate Limiting 모니터링

```bash
# Nginx 에러 로그에서 rate limit 확인
sudo tail -f /var/log/nginx/error.log | grep "limiting requests"

# Access 로그에서 429 응답 확인
sudo tail -f /var/log/nginx/access.log | grep " 429 "

# 최근 1시간 동안 429 응답 통계
sudo grep " 429 " /var/log/nginx/access.log | awk '{print $1}' | sort | uniq -c | sort -rn

```

## 5. 운영 가이드

### 5.1 1주차: 모니터링 집중 기간

**목표:** 실제 사용 패턴 파악 및 오탐 확인

```bash
# 매일 확인할 사항
# 1. 429 에러 발생 빈도
sudo grep " 429 " /var/log/nginx/access.log | wc -l

# 2. 어떤 IP가 429를 받았는지
sudo grep " 429 " /var/log/nginx/access.log | awk '{print $1}' | sort | uniq -c | sort -rn | head -10

# 3. 어떤 엔드포인트에서 발생했는지
sudo grep " 429 " /var/log/nginx/access.log | awk '{print $7}' | sort | uniq -c | sort -rn

```

**조정 기준:**

- **오탐 많음** (정상 사용자가 차단됨) → rate/burst 20-50% 증가
- **차단 없음** (1주일간 429 발생 0건) → 현재 설정 유지
- **악의적 요청 차단 확인** → 성공, 필요시 더 엄격하게 조정

### 5.2 점진적 조정 계획

**1단계 (현재):** 여유있는 설정으로 시작

```
일반 API: 60req/min, burst 100
SSE: 10req/min, burst 5
```

**2단계 (2주 후):** 모니터링 결과 기반 조정

```
# 예시: 실제 최대 사용량이 30req/min이었다면
일반 API: 50req/min, burst 80
SSE: 5req/min, burst 3
```

**3단계 (1개월 후):** 최적화

```
# 예시: 안정적인 패턴 파악 완료
일반 API: 40req/min, burst 60
SSE: 5req/min, burst 3
```

### 5.3 보안 레벨별 설정 예시

### 개발/테스트 환경

```
# nginx.conf
limit_req_zone $binary_remote_addr zone=api_general:10m rate=120r/m;
```

### 운영 환경 (초기)

```
# nginx.conf
limit_req_zone $binary_remote_addr zone=api_general:10m rate=60r/m;
```

### 운영 환경 (최적화 후)

```
# nginx.conf
limit_req_zone $binary_remote_addr zone=api_general:10m rate=40r/m;
```

## 6. 추후 확장 계획

### 6.1 API별 Rate Limiting 적용 (Phase 2)

**적용 시기:**

- 트래픽 증가 (일 100명 이상 동시 사용)
- 특정 API에 대한 남용 패턴 확인
- 비용이 큰 작업(DB 쓰기)과 가벼운 작업(조회)의 명확한 구분 필요

**구현 방안:**

1. **Nginx 레벨 - 엔드포인트별 zone 분리**
    
    ```
    # 방 생성 API (비용이 큼)
    limit_req_zone $binary_remote_addr zone=api_create:10m rate=10r/m;
    
    location ~ ^/api/v1/rooms$ {
        limit_req zone=api_create burst=5 nodelay;
        # ...
    }
    ```
    
2. **애플리케이션 레벨 - Bucket4j 도입**
    
    ```java
    @Configuration
    public class RateLimitConfig {
        @Bean
        public Bucket roomCreateBucket() {
            return Bucket.builder()
                .addLimit(Bandwidth.simple(10, Duration.ofMinutes(1)))
                .build();
        }
    }
    ```
    

### 6.3 분산 환경 대응 (Phase 3)

**적용 시기:**

- 다중 서버 환경 전환 시
- 로드 밸런서 뒤에서 여러 Nginx 인스턴스 운영 시

**구현 방안:**

- Redis 기반 분산 Rate Limiting
- API Gateway (Kong, AWS API Gateway) 도입

## 7. 성능 고려사항

### 7.1 메모리 사용량

- **Rate limiting zone:** 10MB당 약 160,000개 IP 저장 가능

### 7.2 로그 로테이션

**경로:** `/etc/logrotate.d/nginx`

```bash
/var/log/nginx/*.log {
    daily
    missingok
    rotate 52
    compress
    delaycompress
    notifempty
    create 644 www-data adm
    sharedscripts
    postrotate
        if [ -f /var/run/nginx.pid ]; then
            kill -USR1 `cat /var/run/nginx.pid`
        fi
    endscript
}

```

## 8. 체크리스트

### 설정 전

- [ ]  현재 Nginx 로그 형식 확인
- [ ]  백업 설정 파일 생성

### 설정 후

- [ ]  `nginx -t` 검증 통과
- [ ]  서비스 재시작 성공
- [ ]  Rate limit 테스트 완료

### 운영 중

- [ ]  주 1회 429 에러 로그 확인
- [ ]  월 1회 설정값 조정 검토
- [ ]  분기 1회 보안 설정 전체 리뷰