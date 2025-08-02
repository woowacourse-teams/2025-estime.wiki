# [BE] AWS CloudWatch 설정 가이드

# 1. Spring log 파일 저장 로직 구현

AWS CloudWatch 대시보드에 log 데이터를 출력하기 위해, spring의 log 데이터를 파일로 저장할 필요가 있음.

또한 AWS CloudWatch 설정을 할 때, `대시보드에 표시하기 위한 log 데이터 디렉토리 경로` 가 필요함.

따라서 spring에서 `application.yml` 과 `docker-compose.yml` 에 log 저장 설정을 추가함.

### application.yml

```yaml
logging:
  file:
    # 로그 파일을 저장할 디렉터리 경로
    path: /app/logs
    # name: /app/logs/{log 파일 이름} 형식으로 작성 가능. path와 병행 사용 불가(하나만 사용)
  # 파일에 출력할 로그 형식 지정
  pattern:
    file: "%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n"
  level:
    org.springframework.boot.context.config: INFO # dev와 prod 범위 다르게 설정 필요
```

### docker-compose.yml

```yaml
...
  api:
    container_name: estime-api
    depends_on:
      - mysql
    env_file:
      - ./estime-api/.env.docker
    volumes:
      - ./logs:/app/logs # docker 내부: /app/logs <-> 외부: ./logs 저장소 연결
```

위와 같이 설정하고 spring boot를 실행하면 아래의 위치에 `logs` 디렉터리가 생성됨.

log파일의 기본 파일명은 `spring.log` 로 설정됨. `application.yml`에 명시적으로 표시 가능함. 

| 환경 | 디렉터리 경로 |
| --- | --- |
| 로컬 | 2025-estime/logs/spring.log |
| docker 컨테이너 | /app/logs/spring.log |
| ec2 | /home/ubuntu/actions-runner/_work/2025-estime/2025-estime/logs/spring.log |

---

# 2. AWS EC2 사전 설정 및 “CloudWatch Agent” 설치

AWS ClouwWatch를 구축하기 전에, EC2에 `IAM 권한 설정`이 필요함.

### IAM 설정 경로

```
작업할 EC2 인스턴스 메인 창 -> 작업 -> 보안 -> IAM 역할 수정 -> "ec2-cloudwatch-api" 선택
```

`IAM 권한` 설정 완료 후, 이제 `CloudWatch Agent` 설치를 진행해야 함.

- **CloudWatch Agent 란?**
    
    ```
    Cloudwatch에서 기본으로 제공하는 모니터링 외에 추가로 메모리, 디스크 사용량 등 더 많은 지표들을 수집할 수 있게 도와주는 소프트웨어
    
    Cloudwatch Agent를 사용하면 추가 비용이 들지만 더 많은 지표들을 추가할 수 있어 클라우드, 온프레미스에서의 원활한 모니터링과 운영에 도움 제공
    ```
    

`CloudWatch Agent`는 `EC2`에 `linux 커맨드`를 활용해서 직접 설치해야 함.

### = CloudWatch Agent 를 위한 deb 패키지 설치

현재 사용하고 있는 ec2의 `OS`와 `CPU 아키텍쳐`에 맞는 deb 패키지를 설치해야 함. 

(현재 우리 ec2는 `Ubuntu` & `ARM64`를 사용 중)

```bash
wget https://s3.amazonaws.com/amazoncloudwatch-agent/ubuntu/arm64/latest/amazon-cloudwatch-agent.deb
```

### = deb 패키지를 사용한 Agent 설치

설치한 deb 패키지를 `dpkg`를 통해 Agent를 설치

```bash
sudo dpkg -i -E ./amazon-cloudwatch-agent.deb
```

- **dpkg란?**
    
    ```text
    dpkg는 데비안(Debian) 리눅스 계열 시스템에서 사용하는 기본 패키지 관리 시스템
    
    .deb 확장자를 가진 파일의 설치, 제거, 정보 조회 등을 담당하는 도구
    ```
    
- **dpkg가 없다면? (오류 발생 시?)**
    
    아래의 command를 활용해서 dpkg를 설치해야 함.
    
    ```bash
    sudo apt-get update
    sudo apt-get install --reinstall dpkg
    ```
    

### **= Agent 설정 파일 생성**

`amazon-cloudwatch-agent-config-wizard` 를 통해서 Agent 설정 파일 생성

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard
```

**주의) wizard 설정이 매우 많다 보니 아래의 가이드를 기반으로 진행하는 것을 추천함.** [참고 링크](https://velog.io/@tco0427/CloudWatch-Logs)

- **사용한 wizard 설정 flow**
    - On which OS are you planning to use the agent? → `1. linux`
    - Are you using EC2 or On-Premises hosts? → `1. EC2`
    - Which user are you planning to run the agent? → `1. cwagent`
    - Do you want to turn on StatsD daemon? → `1. yes`
    - Which port do you want StatsD daemon to listen to? → `8125`
    - What is the collect interval for StatsD daemon? → `1. 10s`
    - What is the aggregation interval for metrics collected by StatsD daemon? → `60s`
    - Do you want to monitor metrics from CollectD? WARNING: CollectD must be installed or the Agent will fail to start → `2. no`
    - Do you want to monitor any host metrics? e.g. CPU, memory, etc.  → `1. yes`
    - Do you want to monitor cpu metrics per core? → `1. yes`
    - Do you want to add ec2 dimensions (ImageId, InstanceId, InstanceType, AutoScalingGroupName) into all of your metrics if the info is available? → `1. yes`
    - Do you want to aggregate ec2 dimensions (InstanceId)? → `1. yes`
    - Would you like to collect your metrics at high resolution (sub-minute resolution)? This enables sub-minute resolution for all metrics, but you can customize for specific metrics in the output json file. → `4. 60s`
    - Which default metrics config do you want? → `2. Standard`
    - Are you satisfied with the above config? Note: it can be manually customized after the wizard completes to add additional items. → `1. yes`
    - Do you have any existing CloudWatch Log Agent (http://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AgentReference.html) configuration file to import for migration? → `2. no`
    - Do you want to monitor any log files? → `1. yes`
    - Log file path: → `{spring이 ec2에 저장하는 경로}`
        
        현재 사용 중인 경로: `/home/ubuntu/actions-runner/_work/2025-estime/2025-estime/logs`
        
    - Log group name: → `{사용하고 싶은 로그 그룹 명}`
    - Log group class: → `1. STANDARD`
    - Log stream name: → `[{instance_id}]`  (기본값)
    - Log Group Retention in days → `2. 1`
    - Do you want to specify any additional log files to monitor? → `2. no`
    - Do you want the CloudWatch agent to also retrieve X-ray traces? → `2. no`
    - Please check the above content of the config.
    The config file is also located at /opt/aws/amazon-cloudwatch-agent/bin/config.json.
    Edit it manually if needed.
    Do you want to store the config in the SSM parameter store? → `2. no`

### = 설정 기반으로 Agent 실행

`wizard`로 생성한 설정 파일을 기반으로 Agent를 실행

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json -s
```

### = Agent 실행 검증

아래의 커맨드를 통해 Agent가 잘 실행되고 있는지 검증할 수 있음.

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -m ec2 -a status 
```

아래와 같이 출력된다면 성공

```text
{
  "status": "running",
  "starttime": "2024-10-27T10:20:30+0900",
  "version": "1.300032.0b348"
}
```

---

# 3. AWS CloudWatch 대시 보드 구성

위 과정을 모두 완료했다면 사전 준비는 모두 마침.

이제 AWS CloudWatch 화면으로 이동하여 `대시 보드`를 구성하면 됨.

### = 대시 보드 생성

먼저 새로운 대시 보드를 생성해야 함.

```text
CloudWatch 메인 -> 대시 보드 -> 대시 보드 생성 -> 대시 보드 이름 작성
```

### = 대시 보드 위젯 추가 1: Resource Useage (CPU, Memory, Disk 사용량 측정)

- 위젯 추가(+) 버튼
- `데이터 유형` → `지표` + `번호` 선택
- `찾아보기` → ec2 인스턴스 ID = `i-012c7f52460899980`  로 검색
    - AWS 네임스페이스 → “EC2 > 인스턴스별 지표”
        
        → `CPUUtilization` 선택 (=CPU 사용량)
        
    - 사용자 지정 네임스페이스 → “CWAgent > InstanceId“
        
        → `mem_used_percent` 선택 (=Memory 사용량)
        
    - 사용자 지정 네임스페이스
        
        → “CWAgent > ImageId, InstanceId, InstanceType, device, fstype, path”
        
        → `disk_used_percent` (path=’/’)선택 (=Disk 사용량)
        
- `옵션` → `스파크라인` 체크 활성화

### = 대시 보드 위젯 추가 2: HeahthCheck Status (EC2 활성화 여부 측정)

- 위젯 추가(+) 버튼
- `데이터 유형` →`지표` + `게이지` 선택
- `찾아보기` → ec2 인스턴스 ID = `i-012c7f52460899980`  로 검색
    - AWS 네임스페이스 → “EC2 > 인스턴스별 지표”
        
        → `StatusCheckFailed_System` & `StatusCheckFailed_Instance` 선택
        
        - **각 변수의 의미 및 해결 방법?**
            
            ### StatusCheckFailed_System (시스템 상태 확인 실패)
            
            = 사용자의 EC2 인스턴스 자체의 OS나 설정이 아닌, 인스턴스를 지탱하는 AWS의 물리적 서버, 네트워크, 전원 등에 문제가 생긴 경우
            
            주요 원인:
            
            - 물리적 호스트의 네트워크 연결 끊김
            - 호스트 시스템의 전원 중단
            - 호스트 하드웨어나 소프트웨어의 문제
            
            해결 방법:
            
            우리 문제가 아닌 AWS 측의 문제.  
            
            - 인스턴스를 중지했다가 다시 시작하기
            - AWS에서 문제를 해결할 때까지 기다리기…
            
            ---
            
            ### StatusCheckFailed_Instance (인스턴스 상태 확인 실패)
            
            = 인스턴스의 OS, 소프트웨어 구성, 네트워크 설정 등에 문제가 생겨 인스턴스가 정상적으로 작동하지 않는 상태
            
            주요 원인:
            
            - 네트워킹 또는 시작 구성 오류
            - 메모리 고갈 (OOM, Out of Memory)
            - 손상된 파일 시스템 또는 호환되지 않는 커널
            - OS 부팅 실패
            - 잘못된 권한 설정으로 인한 부팅 불가
            
            해결 방법:
            
            - 오류 메시지를 확인하고 case 별로 대처
- `옵션` → `게이지 범위` 최소: 0 & 최대: 1 입력
    - **두 변수를 하나로 관리하려면?**
        - `수학 추가` → 빈 표현식으로 시작 → `1 - MAX([m1, m2])` 입력 → 레이블 `HealthCheckStatus` 로 변경 → m1, m2 체크 해제

### = 대시 보드 위젯 추가 3: Log Trace (EC2 내 Log 출력 확인)

- 위젯 추가(+) 버튼
- `데이터 유형` → `로그` + `로그 테이블` 선택
    - 로그 그룹 선택 기준: `로그 그룹 이름`
    - 선택 기준: `{CloudWatch Agent에 설정한 로그 그룹명}` 을 입력
        
        `estime-dev`에서는 `spring.log` 사용 중
        
    - **로그 그룹이 목록에 없다면?**
        
        Agent가 `로그 파일 접근 권한` 이 없어서 생기는 문제가 있을 수 있음.
        
        ### 'logs' 디렉터리와 하위 파일/디렉터리에 읽기(r) 및 실행(x) 권한 부여
        
        ```bash
        sudo setfacl -R -m u:cwagent:rX /home/ubuntu/actions-runner/_work/2025-estime/2025-estime/logs
        ```
        
        ### 'logs' 디렉터리에 새로 생성되는 파일/디렉터리가 자동으로 권한을 상속하도록 설정(로그 로테이션 목적)
        
        ```bash
        sudo setfacl -d -m u:cwagent:rX /home/ubuntu/actions-runner/_work/2025-estime/2025-estime/logs
        ```
        
        ### 상위 경로에 접근(실행) 권한 부여
        
        `cwagent`가 최종 `logs` 디렉터리까지 이동할 수 있으려면 경로에 있는 모든 상위 디렉터리에 실행(x) 권한이 있어야 함. 
        
        아래 명령어를 차례대로 실행
        
        ```bash
        sudo setfacl -m u:cwagent:--x /home/
        sudo setfacl -m u:cwagent:--x /home/ubuntu/
        sudo setfacl -m u:cwagent:--x /home/ubuntu/actions-runner/
        sudo setfacl -m u:cwagent:--x /home/ubuntu/actions-runner/_work/
        sudo setfacl -m u:cwagent:--x /home/ubuntu/actions-runner/_work/2025-estime/
        sudo setfacl -m u:cwagent:--x /home/ubuntu/actions-runner/_work/2025-estime/2025-estime/
        ```
        
- 기호에 맞게 쿼리 작성
    - **쿼리에 사용할 수 있는 파라미터 종류**
        - `@timestamp`: 로그 이벤트가 발생한 시간
        - `@message`: 기록된 원본 로그 메시지 내용 전체
        - `@logStream`: 로그 이벤트가 포함된 로그 스트림의 이름
            
            (예: 특정 EC2 인스턴스 ID나 애플리케이션 로그 파일)
            
        - `@log`: 이 로그 이벤트가 속한 로그 그룹의 식별자
- `위젯 생성` 클릭

## 최종 설정 대시 보드 화면

<img width="100%" height="100%" alt="스크린샷 2025-08-02 014516" src="https://github.com/user-attachments/assets/7437a540-4d38-4f11-bd74-4a754ff7b892" />
