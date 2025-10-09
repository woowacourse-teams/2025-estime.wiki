# 개요

이 가이드는 Fail2ban을 사용하여 Nginx Rate Limiting과 연동하고, 반복적인 악의적 요청을 자동으로 차단하는 방법을 안내한다.

# 1. Fail2ban 설치

## 1.1 사전 준비

**관리자 IP 확인 및 메모**

자신의 IP를 fail2ban 화이트리스트에 추가해야 실수로 차단되지 않는 점을 유의해야 함

```bash
# 현재 접속 중인 IP 확인
echo $SSH_CLIENT | awk '{print $1}'

# 또는
who am i

# 또는 외부 IP 확인
curl ifconfig.me

```

**메모:** `YOUR_ADMIN_IP = ___________________`

## 1.2 패키지 설치

```bash
# 1. 패키지 목록 업데이트
sudo apt update

# 2. Fail2ban 설치
sudo apt install fail2ban -y

# 3. 설치 확인
fail2ban-client --version
```

**예상 출력:**

```
Fail2Ban v0.11.x
```

## 1.3 서비스 활성화

```bash
# 서비스 상태 확인
sudo systemctl status fail2ban

# 부팅 시 자동 시작 설정
sudo systemctl enable fail2ban

# 서비스 시작
sudo systemctl start fail2ban
```

**예상 출력:**

```
● fail2ban.service - Fail2Ban Service
     Loaded: loaded (/lib/systemd/system/fail2ban.service; enabled; vendor preset: enabled)
     Active: active (running) since ...
```

---

## 2. 필터 설정

**경로:** `/etc/fail2ban/filter.d/nginx-limit-req.conf`

```
[Definition]
# Nginx access.log 형식에 맞춘 정규식
# 429, 404, 500 에러를 감지
failregex = ^<HOST> - - \\[.*\\] "(GET|POST|PUT|DELETE|HEAD|PATCH|OPTIONS) .* HTTP/1\\.[01]" (429|404|500) .*$
ignoreregex =

```

**중요:**

- `^<HOST> - - \\[.*\\]` 부분이 Nginx의 기본 로그 형식과 일치해야 함
- 커스텀 로그 형식을 사용하는 경우 정규식을 조정해야 함

**필터 테스트:**

```bash
# 필터가 제대로 동작하는지 테스트
sudo fail2ban-regex /var/log/nginx/access.log /etc/fail2ban/filter.d/nginx-limit-req.conf
```

**예상 출력:**

```
Failregex: XX total  (0이 아닌 숫자가 나와야 성공)
```

---

## 3. Jail 설정

**경로:** `/etc/fail2ban/jail.local`

**중요:** `#` 주석은 반드시 별도 줄에 작성해야 함. 설정값과 같은 줄에 있으면 오류가 발생함

```bash
# jail.local 파일 생성/수정
sudo nano /etc/fail2ban/jail.local

```

```
[DEFAULT]
# 화이트리스트 IP (로컬호스트 + 관리자 IP)
# YOUR_ADMIN_IP를 실제 IP로 변경
ignoreip = 127.0.0.1/8 ::1 YOUR_ADMIN_IP

[nginx-limit-req]
enabled = true
port = http,https
filter = nginx-limit-req
logpath = /var/log/nginx/access.log
backend = polling

# 차단 정책
maxretry = 10
findtime = 600
bantime = 1800

action = iptables-multiport[name=NoNginx, port="http,https", protocol=tcp]

```

**설정 매개변수 설명:**

| 매개변수 | 설명 | 초기값 | 조정 방향 |
| --- | --- | --- | --- |
| `maxretry` | 차단 기준 실패 횟수 | 10 | 오탐 많으면 증가, 공격 많으면 감소 |
| `findtime` | 실패 횟수 카운트 기간 | 600초 (10분) | 필요시 조정 |
| `bantime` | 차단 지속 시간 | 1800초 (30분) | 악의적 트래픽 많으면 증가 |

---

## 4. 설정 적용 및 테스트

### 4.1 설정 파일 검증

```bash
# Fail2ban 설정 검증
sudo fail2ban-client --test
```

### 4.2 서비스 재시작

```bash
# Fail2ban 재시작
sudo systemctl restart fail2ban
```

### 4.3 Fail2ban 필터 테스트

```bash
# 필터 정규식 테스트
sudo fail2ban-regex /var/log/nginx/access.log /etc/fail2ban/filter.d/nginx-limit-req.conf
```

## 5. 모니터링 및 관리

### 5.1 Fail2ban 차단 현황 확인

```bash
# 활성화된 jail 목록
sudo fail2ban-client status

# 특정 jail 상세 정보 (현재 차단된 IP 확인)
sudo fail2ban-client status nginx-limit-req

# 실시간 로그 모니터링
sudo tail -f /var/log/fail2ban.log
```

### 5.2 차단 해제 방법

```bash
# 특정 IP 차단 해제
sudo fail2ban-client set nginx-limit-req unbanip 123.456.789.0

# 전체 fail2ban 차단 해제 (모든 jail의 모든 IP)
sudo fail2ban-client unban --all
```

---

## 6. 운영 가이드

### 6.1 점진적 조정 계획

**1단계 (현재):** 여유있는 설정으로 시작

```
maxretry = 10
findtime = 600 (10분)
bantime = 1800 (30분)

```

**2단계 (2주 후):** 모니터링 결과 기반 조정

```
maxretry = 7
findtime = 600
bantime = 3600

```

**3단계 (1개월 후):** 최적화

```
maxretry = 5
findtime = 300
bantime = 3600

```

### 6.2 보안 레벨별 설정 예시

### 개발/테스트 환경

```
# jail.local
maxretry = 20
findtime = 600
bantime = 600

```

### 운영 환경 (초기)

```
# jail.local
maxretry = 10
findtime = 600
bantime = 1800

```

### 운영 환경 (최적화 후)

```
# jail.local
maxretry = 5
findtime = 300
bantime = 3600

```

---

## 7. 문제 해결 가이드

### 7.1 Rate Limiting(429 에러)은 작동하는데 Ban이 안 되는 경우

### 증상

```bash
# 429 에러는 발생
sudo grep " 429 " /var/log/nginx/access.log | wc -l
# 50  (50개 발생)

# 하지만 Ban은 0
sudo fail2ban-client status nginx-limit-req
# Currently banned: 0
# Total failed: 0

```

### 원인 1: 필터 정규식이 로그 형식과 불일치

**진단:**

```bash
# 필터 테스트
sudo fail2ban-regex /var/log/nginx/access.log /etc/fail2ban/filter.d/nginx-limit-req.conf --print-all-matched

```

**결과가 "Failregex: 0 total"이면 문제:**

```
Failregex: 0 total
Lines: 1065 lines, 0 ignored, 0 matched, 1065 missed

```

**해결 방법:**

1. **실제 로그 형식 확인:**

```bash
sudo tail -3 /var/log/nginx/access.log

```

**예시 출력:**

```
123.456.789.123 - - [09/Oct/2025:13:19:10 +0000] "GET /api/v1/rooms/0N6N8SGKGP0C2 HTTP/1.1" 429 178 "-" "curl/8.5.0"

```

1. **필터 정규식 수정:**

```bash
sudo vim /etc/fail2ban/filter.d/nginx-limit-req.conf

```

다음과 같이 설정해야 함:

```
[Definition]
# Nginx access.log 형식에 맞춘 정규식
failregex = ^<HOST> - - \\[.*\\] "(GET|POST|PUT|DELETE|HEAD|PATCH|OPTIONS) .* HTTP/1\\.[01]" (429|404|500) .*$
ignoreregex =

```

**핵심 차이점:**

- ❌ 잘못된: `^<HOST> .* "(GET|...` (날짜 부분 생략)
- ✅ 올바른: `^<HOST> - - \\[.*\\] "(GET|...` (날짜 부분 명시)
1. **필터 재테스트:**

```bash
sudo fail2ban-regex /var/log/nginx/access.log /etc/fail2ban/filter.d/nginx-limit-req.conf --print-all-matched

```

**성공 시 출력:**

```
Failregex: 176 total
|- Matched line(s):
|  123.456.789.123 - - [09/Oct/2025:13:19:10 +0000] "GET /api/v1/rooms/0N6N8SGKGP0C2 HTTP/1.1" 429 178 "-" "curl/8.5.0"

```

1. **Fail2ban 재시작:**

```bash
sudo systemctl restart fail2ban

```

### 원인 2: Fail2ban이 과거 로그를 읽지 않음

**중요:** Fail2ban은 시작된 시점 이후의 **새로운 로그만** 읽음

**진단:**

```bash
# Fail2ban 시작 시간 확인
sudo journalctl -u fail2ban | grep "Started"
# Oct 09 13:07:17 ... Started Fail2Ban Service.

# 로그 파일 포지션 확인
sudo grep "Added logfile" /var/log/fail2ban.log | tail -1
# Added logfile: '/var/log/nginx/access.log' (pos = 96292, ...)

```

**pos = 96292**는 Fail2ban이 96292 바이트 위치부터 읽기 시작한다는 의미. 즉, **그 이전의 429 에러는 모두 무시됨**

**해결 방법:**

Fail2ban 재시작 후 **새로운 429 에러를 발생**시켜야 함

```bash
# 1. Fail2ban 재시작
sudo systemctl restart fail2ban

# 2. 즉시 테스트 요청 (새로운 429 생성)
for i in {1..150}; do
    curl -s -o /dev/null -w "%{http_code}\\n" <https://prod.estime.today/api/v1/rooms/0N6N8SGKGP0C2>
done | grep -c "429"

```

### 원인 3: maxretry 값이 너무 높음

**설정 확인:**

```bash
sudo grep "maxretry" /etc/fail2ban/jail.local
# maxretry = 10

```

**의미:** 10분(findtime) 내에 10번(maxretry) 429 에러가 발생해야 ban됨

**해결:** 테스트를 위해 값을 낮춰야 함

```bash
sudo nano /etc/fail2ban/jail.local

```

```
[nginx-limit-req]
# 테스트를 위해 낮춤
maxretry = 3
findtime = 300
bantime = 600

```

```bash
sudo systemctl restart fail2ban

```

### 완전한 테스트 프로세스

**터미널 1: Fail2ban 로그 모니터링**

```bash
sudo tail -f /var/log/fail2ban.log | grep -E "nginx-limit-req|Ban"

```

**터미널 2: Nginx Access 로그 모니터링**

```bash
sudo tail -f /var/log/nginx/access.log | grep " 429 "

```

**터미널 3: 테스트 요청**

```bash
# 150번 빠른 요청
for i in {1..150}; do
    echo "Request $i: $(curl -s -o /dev/null -w "%{http_code}" <https://prod.estime.today/api/v1/rooms/0N6N8SGKGP0C2>)"
done

```

**예상 결과 (터미널 1):**

```
[nginx-limit-req] INFO Jail 'nginx-limit-req' started
[nginx-limit-req] INFO Found 112.77.126.218 - 2025-10-09 13:27:45
[nginx-limit-req] INFO Found 112.77.126.218 - 2025-10-09 13:27:46
...
[nginx-limit-req] INFO Found 112.77.126.218 - 2025-10-09 13:27:46 (10번째)
[nginx-limit-req] NOTICE Ban 112.77.126.218

```

**Ban 확인:**

```bash
# Jail 상태 확인
sudo fail2ban-client status nginx-limit-req

# iptables 규칙 확인
sudo iptables -L -n -v | grep "112.77.126.218"

```

**예상 출력:**

```
Status for the jail: nginx-limit-req
|- Filter
|  |- Currently failed: 10
|  |- Total failed:     10
|  `- File list:        /var/log/nginx/access.log
`- Actions
   |- Currently banned: 1
   |- Total banned:     1
   `- Banned IP list:   112.77.126.218

```

**Ban 해제 (테스트 후):**

```bash
sudo fail2ban-client set nginx-limit-req unbanip 123.456.789.123

```

### 7.2 일반적인 문제들

**Journal matches 오류**

```bash
# jail.local에서 backend 명시적 설정
backend = polling
journalmatch =

```

**로그 파일 권한 문제**

```bash
# 권한 수정
sudo chmod 644 /var/log/nginx/access.log
sudo chown www-data:adm /var/log/nginx/access.log

```

**필터가 매치하지 않는 경우**

```bash
# nginx 로그 형식 확인
sudo tail -5 /var/log/nginx/access.log

# 필터 정규식 재테스트
sudo fail2ban-regex /var/log/nginx/access.log /etc/fail2ban/filter.d/nginx-limit-req.conf --print-all-missed

```

### 7.3 디버깅 명령어

```bash
# Jail 상세 설정 확인
sudo fail2ban-client -d

# 로그 경로 확인
sudo fail2ban-client get nginx-limit-req logpath

# 현재 실패한 IP 목록
sudo fail2ban-client get nginx-limit-req currently-failed

```

## 8. 성능 고려사항

### 8.1 메모리 사용량

- **Fail2ban 메모리:** 기본적으로 낮은 사용량 (수십 MB)

## 9. 체크리스트

### 설정 전

- [ ]  관리자 IP를 Fail2ban ignoreip에 추가
- [ ]  현재 Nginx 로그 형식 확인
- [ ]  백업 설정 파일 생성

### 설정 후

- [ ]  `fail2ban-client --test` 검증 통과
- [ ]  서비스 재시작 성공
- [ ]  Fail2ban 필터 매칭 확인

### 운영 중

- [ ]  주 1회 차단된 IP 목록 리뷰
- [ ]  월 1회 설정값 조정 검토
- [ ]  분기 1회 보안 설정 전체 리뷰