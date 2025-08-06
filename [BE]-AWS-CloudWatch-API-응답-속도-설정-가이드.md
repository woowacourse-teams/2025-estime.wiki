# Spring actuator & micrometer 의존성 추가

`build.gradle` 에 Spring actuator와 사용하고자 하는 라이브러리에 맞는 micrometer 의존성을 추가해야 함.

```groovy
dependencies {
    ...
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    
    // 사용하고자 하는 라이브러리에 맞는 mocrometer registry 의존성 추가(cloudwatch, prometheus, ... etc)
    implementation 'io.micrometer:micrometer-registry-cloudwatch2'
    
    // cloudwatch 사용 시, AWS CloudWatch로 손쉽게 전송하도록 자동 구성해주는 라이브러리
    implementation 'io.awspring.cloud:spring-cloud-aws-starter-metrics:3.4.0'
}
```

- **Spring Actuator 란?**
    
    애플리케이션이 실행될 때, 내부를 확인하고 관리할 수 있도록 도와주는 라이브러리
    
    actuator를 통해, 애플리케이션의 상태 검사, 메모리 사용량, 어떤 설정으로 동작하고 있는지 등을 HTTP 엔드포인트(ex: `/actuator/health`, `/actuator/metrics`, etc)를 통해 확인할 수 있음.
    
- **micrometer 란?**
    
    JVM 기반 애플리케이션의 성능 지표(메트릭)를 수집하고 모니터링 시스템으로 전송하는 라이브러리
    
    `Counter`, `Timer`, `Gauge` 등 micrometer의 표준 API로 애플리케이션의 메트릭(예: HTTP 요청 수, 특정 메소드 실행 시간)을 기록할 수 있음. 이 메트릭을 최종적으로 어느 모니터링 시스템(Prometheus, AWS CloudWatch, Datadog 등)으로 보낼지는 해당 시스템에 맞는 **레지스트리(Registry)** 구현체를 선택해 결정함. (이번 문서에서는 `AWS CloudWatch`를 기준으로 설명)
    

---

# application.yml 설정 추가

`spring actuator`와 `micrometer` 의존성을 추가했다면, 이제 `application.yml` 을 작성해야 함.

```yaml
...

management:
  endpoints:
    web:
      exposure:
        include: "health, info, metrics" # actuator의 endpoint 중 무엇을 노출할지 결정
  metrics:
    enable:
      all: false # Micrometer가 자동으로 수집하는 모든 기본 메트릭 비활성화 (aws 비용 최적화 목적)
      http.server.requests: true # 서버 요청과 관련된 지표(예: API별 응답 시간, 요청 수, 에러 횟수 등)만 수집
    export:
      cloudwatch:
        namespace: "EC2/estime-api/dev" # 메트릭들을 그룹화할 네임스페이스 지정
        region: ap-northeast-2 # 리전 지정
```

---

# CloudWatchRegistry 명시적 Bean 등록

현재 상황에서는 `application.yml` 기본 설정만으로는 `CloudWatchRegistry` 가 등록되지 않는 문제가 있었음. 따라서 명시적으로 `CloudWatchRegistry` 를 등록하는 과정을 수행함.

```java
@Component
public class CloudWatchUtil {

    @Bean
    public MeterRegistry meterRegistry() {

        // AWS CloudWatch와 통신하기 위한 비동기 클라이언트를 생성
        final CloudWatchAsyncClient cloudWatchClient = CloudWatchAsyncClient.builder()
                // 메트릭을 전송할 AWS 리전 설정 (Region.AP_NORTHEAST_2=서울 리전)
                .region(Region.AP_NORTHEAST_2)
                .build();
        
        // CloudWatchMeterRegistry에 필요한 설정을 정의
        final CloudWatchConfig cloudWatchConfig = new CloudWatchConfig() {

            // 네임스페이스 외 다른 설정은 기본값을 사용을 위해 null을 return
            @Override
            public String get(final String key) {
                return null;
            }

            // 메트릭이 저장될 CloudWatch의 네임스페이스 지정
            @Override
            public String namespace() {
                return "EC2/estime-api/dev";
            }
        };

				// 메트릭의 타임스탬프를 찍을 때 사용하기 위해 Clock.SYSYEM 적용
        return new CloudWatchMeterRegistry(cloudWatchConfig, Clock.SYSTEM, cloudWatchClient);
    }
}
```

- `CloudWatchRegistry` 가 등록되지 않는다면 무엇이 등록?
    
    `SimpleMeterRegistry` 가 등록됨. 
    
    `SimpleMeterRegistry` 란, 수집한 메트릭을 외부 시스템으로 보내지 않고, 애플리케이션의 메모리 안에만 저장하는 `MeterRegistry` 구현체. 주로 로컬 테스트용으로 사용되고 앱 종료 시, 데이터는 사라짐.
    
- `micrometer-registry-prometheus` 와 CloudWatch Agent를 연동하여 사용하는 방법도 있던데?
    
    위 방법을 사용해보기 전에 해당 방법을 사용해보려 했으나 문제가 발생하였음.
    
    Spring에 `micrometer-registry-prometheus`  등록과 설정까지는 완료하였으나, Agent config 과정에서 에러가 발생함.
    
    ## 1. prometheus.yml 작성
    
    프로메테우스 방식을 사용하려면 `prometheus.yml` 파일을 작성해야 함.
    
    ```java
    global:
      scrape_interval: 1m
      scrape_timeout: 10s
    scrape_configs:
      - job_name: 'estime-api-spring-app'
        static_configs:
          - targets: ['localhost:8080']
    ```
    
    ## 2. config.json 수정
    
    아래의 command를 통해 config.json을 수정해야 함.
    
    ```bash
    sudo vim /opt/aws/amazon-cloudwatch-agent/bin/config.json
    ```
    
    `config.json` 수정 양식 일부
    
    ```json
    {
        ...
        "metrics": {
            "aggregation_dimensions": [],
            "append_dimensions": {
                ...
            },
            "metrics_collected": {
                "cpu": {
                    ...
                },
                ...
                "swap": {},
                // 프로메테우스 설정 추가
                "prometheus": {
                    "prometheus_config_path": "/opt/aws/amazon-cloudwatch-agent/etc/prometheus.yml",
                    "log_group_name": "estime-api-dev-prometheus-metrics-logs",
                    "namespace": "estime-api-dev-app",
                    "ecs_service_discovery": {
                        "sd_frequency": "1m"
                    }
                }
            }
        }
    }
    ```
    
    ## 3. CloudWatch Agent 재시작
    
    ```bash
    sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json -s
    ```
    
    하지만 재시작 과정에서 에러가 발생하여 더 이상 진행하지 못함.
    
    ### 에러 메시지 출력
    
    ```bash
    ****** processing amazon-cloudwatch-agent ******
    
    I! Trying to detect region from ec2 D! [EC2] Found active network interface I! imds retry client will retry 1 timesSuccessfully fetched the config and saved in /opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.d/file_config.json.tmp
    
    Start configuration validation...
    
    2025/08/05 12:51:59 Reading json config file path: /opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.d/file_config.json.tmp ...
    
    2025/08/05 12:51:59 E! Invalid Json input schema.
    
    2025/08/05 12:51:59 E! Invalid Json input schema.
    
    # 여기서 validation 오류 발생 & 실패
    2025/08/05 12:51:59 Under path : /metrics/metrics_collected/prometheus | Error : Additional property log_group_name is not allowed
    
    2025/08/05 12:51:59 Under path : /metrics/metrics_collected/prometheus | Error : Additional property namespace is not allowed
    
    2025/08/05 12:51:59 Configuration validation first phase failed. Agent version: 1.0. Verify the JSON input is only using features supported by this version.
    ```
    

---

# AWS CloudWatch 대시보드 위젯 생성

위 과정을 정상적으로 수행했다면 `EC2/estime-api/dev` 네임스페이스가 생성된 것을 확인할 수 있다.

<img width="100%" height="100%" alt="스크린샷 2025-08-06 194749" src="https://github.com/user-attachments/assets/4cda3fad-a347-4b13-8d8a-48d9d6616242" />

이제, 대시보드에 spring api 관련 위젯을 추가할 수 있다.

## **= 대시 보드 위젯 추가:** API 요청 수 총합

- 위젯 추가(+) 버튼
- `데이터 유형` → `지표` + `행` 선택
- `수학 추가` → `빈 표현식으로 시작` 선택
- 아래 수식을 입력

```
SUM(SEARCH('{EC2/estime-api/dev,error,exception,method,outcome,status,uri} MetricName="http.server.requests.count"', 'Sum', 60))
```

## **= 대시 보드 위젯 추가: 전체** API 평균 응답 시간

- 위젯 추가(+) 버튼
- `데이터 유형` → `지표` + `행` 선택
- `수학 추가` → `빈 표현식으로 시작` 선택
- 아래 수식을 추가

```
SUM(SEARCH('{EC2/estime-api/dev,error,exception,method,outcome,status,uri} MetricName="http.server.requests.sum"', 'Sum', 60))
```

- 동일한 방법으로 아래 수식을 추가(**모든 API의 총 응답 횟수 합계**)

```
SUM(SEARCH('{EC2/estime-api/dev,error,exception,method,outcome,status,uri} MetricName="http.server.requests.count"', 'Sum', 60))
```

- 동일한 방법으로 최종 수식을 추가(**전체 API 평균 응답 시간**)

여기서, if문을 통해 e3(모든 API의 총 응답 횟수 합계)가 0이 되는 예외 상황 처리

```
IF(e3 > 0, e2 / e3, 0)
```

- **모든 API의 총 응답 횟수 합계**, **전체 API 평균 응답 시간** 수식은 체크 해제하여 지표 출력에서 제외

---

# 최종적으로 구성한 대시보드 형태
<img width="100%" height="100%" alt="스크린샷 2025-08-06 204127" src="https://github.com/user-attachments/assets/2fb63334-09a6-49fe-8bdf-e022dfc73eea" />

