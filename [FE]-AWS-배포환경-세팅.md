## 1️⃣ S3 생성

1. AWS S3 탭에서 “techcourse-project-2025” > “bether”로 진입
2. S3에서 bether 폴더로 들어간 후, “폴더 만들기” 선택

![image.png](attachment:e035f47d-78fa-4340-b7a7-e384de687efb:image.png)

1. 폴더 이름을 작성하고 다른 추가 설정 없이 폴더 생성 

💡 서버 측 암호화는 무엇인가? 

![image.png](attachment:30893b24-9196-4f73-baed-e555deb95756:image.png)

1. 완료

## 2️⃣ CloudFront 생성

1. cloudFront 탭에서 “배포 생성” 선택 
    
    ![image.png](attachment:81541503-e74a-4c6f-8f18-3a0cfc8038ee:image.png)
    
2. 1단계
    1. “레포 이름”과 “설명”(선택적) 작성 후 “다음” 선택
    2. 나머지는 기본 설정 유지
    3. “다음” 이동
    
    💡 ”사용자 정의 도메인”은 무엇인가? 
    
    💡 ”태그 - 선택 사항”은 무엇인가?
    
    ![image.png](attachment:f85f76f8-00ce-46e1-a6ec-4e7983e73132:image.png)
    
3. 2단계
    1. “아마존 S3” 선택
    2. S3 탐색 (bether/fe-prod) 선택 → 이렇게 선택하면 “웹 사이트 엔드포인트 사용” 뜸 → 선택
    3. 나머지는 기본 설정 유지
    4. “다음” 이동
    
    💡 왜 아마존 S3?
    
    💡 기원은 왜 연결해줌?
    
    💡 아래 설정에서 오리진은 왜 해줌? 
    
    ![image.png](attachment:a07a6f3f-85d7-4a5c-b197-28ae404ed9f0:image.png)
    
4. 3단계
    1. 보안 활성화 “보안 보호 비활성화” 선택 (이거 안하면 최종 생성 때 오류 뜸)
    2. “다음” 이동
    
    💡 보안 활성화는 무엇을 해주는 친구?
    
    💡 이거 비활성화하면 왜 최종 생성 시 오류 뜸?
    
    ![image.png](attachment:bfb235de-72f7-4985-8163-cb8b06f46116:image.png)
    
5. 4단계
    1. “배포 생성” 진행
    2. cloudfront 생성 완료
    
    ![image.png](attachment:21bcdd1a-3e96-4fd6-bb38-83458700820b:image.png)
    
6. 태그 설정
    1. “태그” 목록으로 이동
    
    ![image.png](attachment:56c85929-d7b7-42b4-b0ae-5e8f7a08a609:image.png)
    
    b. “태그 관리” 선택해서 우아한테크코스 관련 태그 3개 추가
    
    💡 태그는 왜 설정? 
    
    ![image.png](attachment:7300f492-1901-42ef-9a05-9f0ce05a67d7:image.png)
    
7. error 리다이렉트 설정
    1. “오류 페이지” 탭에서 “사용자 정의 오류 응답 생성” 선택
    
    ![image.png](attachment:29329741-9ecf-40ee-a3c9-1d4f080e7331:image.png)
    
    b. 오류 종류 선택
    
    c. customize error response Yes 설정
    
    d. 어디로 이동할지 redirect path 설정 (index.html)
    
    e. HTTP Response code 설정 (오류 종류와 동일하게 설정)
    
    ⇒ 이 설정을 해주어야 estime.today/check와 같이 경로가 달라졌을 때에도 다시 index.html로 매칭되어서 정상적으로 라우팅이 이루어진다.
    
    ![image.png](attachment:ee2722bf-59d6-4e26-b045-4800a912c8ff:image.png)
    
8. 완료

## 3️⃣ CodePipeline 생성

1. CodePipeline 탭에서 파이프라인 생성 선택 
    
    ![image.png](attachment:90a7e4ce-36bc-4ee8-b4b0-0b858d251488:image.png)
    
2. Step1
    1. “사용자 지정 파이프라인” 선택
    2. “다음” 이동
    
    ![image.png](attachment:195ac0cc-a1a6-4100-9823-84256601fe39:image.png)
    
3. Step2
    1. 파이프라인 이름 입력
    2. 서비스 역할에서 “기존 서비스 역할” 선택
    3. “역할 ARN”에서 codepipeline-project 설정
    4. 나머지는 다 기본 설정 유지
    5. “다음” 이동
    
    💡 실행 모드는 뭐임?
    
    💡 고급 설정은 뭐임?
    
    ![image.png](attachment:ee7c59db-1895-4b8a-b090-be5519652a49:image.png)
    
4. Step3
    1. 소스 공급자는 Github(OAuth)로 설정
    2. Github 연결
    3. 프로젝트 레포 연결 (woowacourse-teams/2025-estime)
    4. 배포하려는 브랜치 연결 (fe/prod) 
    5. “다음” 이동
    
    ![image.png](attachment:5f88d7bd-c92e-47fe-a4a6-6b8f6fd7d4da:image.png)
    
5. Step4
    1. 빌드 공급자 “기타 빌드 공급자” 선택
    2. AWS CodeBuild 사용
    3. 프로젝트 이름 bether-codebuild 사용
    4. buildspec. 오버라이드 선택
    5. buildspec. 파일 사용 선택 후 파일 경로 입력 (frontend/buildspec.yml)
    
    ![image.png](attachment:a0b2d86c-ca44-4ee0-8638-13a76a7734a5:image.png)
    
    f. 환경 변수 입력 
    
    g. 나머지는 기본 설정 유지
    
    h. “다음” 이동 
    
    ![image.png](attachment:5e9c378f-a605-4201-8548-84bd69a52f76:image.png)
    
6. Step 5
    1. 테스트 스테이지는 패스
    2. “다음” 이동 
    
    ![image.png](attachment:d37a9bb0-ffdb-400e-a7d1-1c6fd068de86:image.png)
    
7. Step6
    1. 배포 공급자 Amazon S3로 설정
    2. 배포하기 전에 파일 압축 풀기 선택 (그래야 의도한 S3 파일에 저장됨)
    3. 버킷 “techcourse-project-2025” 선택 (프로젝트 S3 폴더 저장된 버킷)
    4. 배포 경로 “bether/fe-prod” 작성 (프로젝트 실제 S3 폴더 경로)
    5. “다음” 이동
    
    ![image.png](attachment:3cae37f1-8fb4-400a-be48-09a1d42bea84:image.png)
    
8. Step7
    1. 검토 후 파이프라인 생성
    
    ![image.png](attachment:fa01f335-cd28-494b-8f7a-aec1779f3cd9:image.png)
    

## 📌  production vs development 분리

1. fe/dev 브랜치에서 fe/prod 파생 (Github에서 진행함)
    
    (만약, main이 처음 그대로 남아있다면 fe/prod를 main 브랜치에서 파생시키고 fe/dev에서 PR을 fe/prod로 merge 할 수도 있다.)
    
2. S3와 CloudFront, CodePipeline develope branch와 별개로 따로 생성해줌
3. CloudFront에서 리파지토리 연결을 fe/prod branch로 설정
4. dev랑 prod 도메인 분리
    1. dev 도메인: test.estime.today
    2. prod 도메인: estime.today
5. 각각의 도메인 주소로 인증서 발급
6. 인증서 발급한 걸 바탕으로 CNAME 가비아에 설정
    1. @ & _c으로 시작 → prod
    2. develope & _5로 시작 → test
    
    ![image.png](attachment:a16d08df-75cf-4e1d-a43f-e159155baeab:image.png)
    
7. 각각의 CloudFront에 도메인 연결