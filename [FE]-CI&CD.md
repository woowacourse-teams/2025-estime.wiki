<h3>CI/CD 개요</h3>
<ul>
<li><strong>사용하는 CI/CD 툴</strong>
<ul>
<li><strong>CI</strong> : Github Actions</li>
<li><strong>CD</strong> : CodePipeline</li>
</ul>
</li>
<li><strong>워크플로우의 목적</strong>
<ul>
<li><strong>CI</strong> : 테스트 자동화</li>
<li><strong>CD</strong> : 스테이징/프로덕션 배포</li>
</ul>
</li>
</ul>
<h3>파이프라인 구조 요약</h3>
<ul>
<li><strong>전체 흐름 다이어그램 (Mermaid 예시 등)</strong></li>
</ul>
<img width="645" height="696" alt="스크린샷 2025-11-13 오후 1 49 18" src="https://github.com/user-attachments/assets/8bf47013-fd7f-4512-a8e0-0a620245a862" />
<h3>트리거 조건</h3>
<ul>
<li><strong>언제 파이프라인이 실행되는가?</strong>
<ul>
<li><strong>CI</strong> : <code>pull_request</code></li>
<li><strong>CD</strong> : <code>push</code></li>
</ul>
</li>
</ul>
<h3>Job / Step 상세 설명</h3>
<ul>
<li><strong>각 Job(혹은 Stage)마다 다음 정보를 표 형태로 정리:</strong>
<ul>
<li>
<p><strong>CI</strong></p>

단계 이름 | 설명 | 실행 조건 | 주요 스크립트 / 명령어 | 의존 관계
-- | -- | -- | -- | --
Checkout Repository | 저장소의 코드를 가져옴 | 항상 실행 | actions/checkout@v4 | 없음
Setup Node.js | Node.js 20 설치 및 npm 캐시 설정 | 항상 실행 | actions/setup-node@v4 | Checkout Repository
Install Dependencies | 의존성 설치 | 항상 실행 | npm ci | Setup Node.js
Run Lint | ESLint로 코드 스타일 검사 | 항상 실행 | npm run lint | Install Dependencies
Run Build | 빌드 오류 검증 (프론트엔드 번들링) | 항상 실행 | npm run build | Run Lint
Run Tests | 유닛 테스트 실행 | 항상 실행 | npm test | Run Build


</li>
</ul>
<h3>에러 대응 가이드</h3>
<ul>
<li><strong>S3 cache 삭제 방법</strong>
<ul>
<li>Cloudfront 접속</li>
<li>해당되는 배포 ID 접속</li>
<li>“무표화” 탭 선택 → 무효화 생성 (<code>/*</code> 입력 &amp; 저장)</li>
</ul>
</li>
</ul>
<h3>참고 링크 및 추가 정보</h3>
<!-- notionvc: 5e48cc42-a50c-4269-9940-29f226c3a92c -->