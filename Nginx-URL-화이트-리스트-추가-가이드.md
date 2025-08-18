nginx에 봇들이 무분별하게 접근하는 문제가 있어, 이를 막고자 특정 URL이 아니면 404를 return하도록 구성하고자 한다.

# 1. nginx 설정 경로 이동

`/etc/nginx/sites-available` 로 이동하여 작업을 수행해야 한다.

# 2. `default` 파일 수정

위 경로에 `default` 파일이 존재할 것이다. 이를 수정하기 위해 `vim` 이나 `nano` 등 편집기로 들어간다.

# 3. location 블록에 정규식 적용

아래의 형태로 location 경로를 수정한다.

```
...
server {
        root /var/www/html;

				# /api, /docs, /swagger-ui, /v3/api-docs (swagger api 로드 용)를 정규식으로 적용
        location ~ ^/(api|docs|swagger-ui|v3/api-docs) {

                proxy_pass http://127.0.0.1:8080;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;

                proxy_http_version 1.1;
                proxy_set_header Connection '';
                proxy_buffering off;
        }

				# 위 경로 외의 접근은 404 Not Found를 return하도록 설정
        location / {
                return 404; # Not Found
        }
...
}
```

- location 블록에 정규식을 사용하여 `/api, /docs, /swagger-ui, /v3/api-docs`  로 시작하는 URL 외에는 모두 404를 return 할 수 있다.

# 4. nginx config 파일 검증 및 reload

위 작업을 완료하였으면 config 파일에 오류가 없는지 검증하고 reload 과정을 수행해야 한다.

### nginx config 파일 검증

```bash
sudo nginx -t
```

### nginx reload 실행

```bash
sudo systemctl reload nginx
```

## 주의 사항

- `location /` 블록은 최하단에 위치해야 한다. 그렇지 않으면 먼저 실행되어 통과되어야 할 URL도 404로 return되기 때문이다.