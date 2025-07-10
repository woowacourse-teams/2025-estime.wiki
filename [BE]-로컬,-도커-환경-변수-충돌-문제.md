<h3><strong>1. 문제 상황 — MySQL 포트와 호스트가 달랐다</strong></h3>

구분 | MySQL 호스트 | MySQL 포트
-- | -- | --
로컬 PC에서 IDE 실행 | localhost | 13306
Docker 컨테이너 내부에서 앱 → DB | mysql (서비스명) | 3306 (컨테이너 내부)


<blockquote>
<p>단일 application.yml을 쓰다 보니 SPRING_DATASOURCE_URL 하나로는 두 환경을 동시에 만족할 수 없었다.</p>
</blockquote>
<hr>
<h3><strong>2. 1차 시도 — 단일 .env에 변수만 두 개</strong></h3>
<pre><code>SPRING_DATASOURCE_URL=jdbc:mysql://localhost:13306/...
DOCKER_SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/...
</code></pre>
<pre><code>spring:
  datasource:
    url: ${SPRING_DATASOURCE_URL}   # 실제로는 하나만 바인딩됨
</code></pre>
<ul>
<li><strong>문제</strong>: application.yml에서 어떤 키를 쓸지 분기해야 하므로 YML 파일도 분리해야 했다.</li>
<li><strong>결론</strong>: 유지보수가 더 복잡해져 <strong>폐기</strong>.</li>
</ul>
<hr>
<h3><strong>3. 2차 시도 — .env 를 환경별로 분리</strong></h3>
<h3><strong>파일 구조</strong></h3>
<pre><code>.env.local    # 로컬 IDE 실행용
.env.docker   # docker-compose 전용
</code></pre>
<h3><strong>예시 내용</strong></h3>
<pre><code># .env.local
SPRING_DATASOURCE_URL=jdbc:mysql://localhost:13306/betherdb?...
...

# .env.docker
SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/betherdb?...
...
</code></pre>
<h3><strong>docker-compose.yml</strong></h3>
<pre><code>services:
  mysql:
    image: mysql:8.0
    ports: [&quot;13306:3306&quot;]
    env_file: [.env.docker]

  app:
    build: .
    env_file: [.env.docker]   # 컨테이너 실행 시점에 주입
</code></pre>
<h3><strong>application.yml</strong></h3>
<pre><code>spring:
  config:
    import: optional:file:.env.local[.properties]
  datasource:
    url: ${SPRING_DATASOURCE_URL}
</code></pre>
<ul>
<li><strong>IDE 실행</strong></li>
</ul>
<pre><code>$ SPRING_CONFIG_IMPORT=optional:file:.env.local java -jar ...
</code></pre>
<ul>
<li>
<p><strong>docker-compose 실행</strong></p>
<p>.env.docker가 env_file로 주입되므로 추가 설정 필요 없음.</p>
</li>
</ul>
<hr>
<h3><strong>4. “빌드 때 URL이 굳어지는 건 아닐까?” — 오해 해소</strong></h3>
<ul>
<li><strong>Spring Boot</strong>는 <em>실행 시점</em>에 application.yml과 env 파일을 읽어 <strong>Environment</strong>를 구성한다.</li>
<li>JAR 파일 안에는 SPRING_DATASOURCE_URL 값이 굳어져 들어가지 않는다.</li>
<li>따라서 <strong>빌드 아티팩트는 그대로</strong>이고, 실행할 때 넘겨주는 .env만 바꾸면 된다.</li>
</ul>
<hr>
<h3></h3>
<!-- notionvc: 9698e227-14f7-46d4-80c1-330a97ee1a34 -->

5. application.yml을 수정해보자! application-prod.yml와 application-local.yml로 구분해보자! (추후)