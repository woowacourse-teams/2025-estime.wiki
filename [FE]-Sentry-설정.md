## Sentry

### Sentry란?

개발자가 성능 문제와 에러를 식별하고 디버깅할 수 있도록 도와주는 소프트웨어 모니터링 도구

### Sentry 사용 목적

- 실시간으로 발생하는 오류를 감지하고 추적할 수 있다.
- Slack, Discord와 연결해서 이슈 발생 알림을 받을 수 있습니다. (지금은 같은 에러면 항상 오지는 않음..)

## Sentry 기본 설정

### 1. 센트리 설치

```bash
# 리액트 앱과 Sentry 연동
npm install @sentry/react 

# 소스맵을 Sentry로 업로드할 때 사용 (Webpack 환경에서만 적용됨)
# @sentry/webpack-plugin을 설정하면 JS 빌드 결과의 .map 파일을 통해 에러 발생 위치를 원본 소스 기준으로 확인할 수 있습니다.
# 설치 전 -> main.3a4f1.js:1:12345 / 설치 후 -> src/pages/CreateEventPage.tsx:42:10
npm install @sentry/webpack-plugin
```

### 2. Sentry 기본 설정

- Sentry 초기화

```tsx
// index.tsx에 작성 

Sentry.init({ // Sentry 초기화 
  dsn: process.env.SENTRY_DSN, // 계정 Sentry 키 연결
  sendDefaultPii: true, // 사용자 IP, 브라우저 정보 등을 포함해서 보내겠다는 의미 **// 필요 여부 검토**
  environment: process.env.NODE_ENV, // 개발 환경 설정 
  ...(process.env.NODE_ENV === 'development' && {
    debug: true, // 네트워크 요청 로그, 실패 이유 등을 콘솔에 출력
    enableLogs: true, // Sentry 초기화 성공 여부나 동작 여부에 대한 정보 콘솔에 출력
  }),
});

```

- debug 옵션에 의한 메시지
    
    ```bash
    # Sentry로 보낼 에러가 있는지 주기적으로 확인하고 있음
    Sentry Logger [log]: Flushing outcomes...
    # 현재 전송할 에러가 없다는 것을 확인할 수 있음 
    Sentry Logger [log]: No outcomes to send
    
    # 발생한 에러가 Sentry에 잘 보내졌는지 확인 가능
    Sentry Logger [log]: Captured error event `센트리 테스트`
    ```
    
- **🌅 참고 이미지**
    - **enableLogs**를 통해 **Sentry가 잘 동작하고 있는지**를 확인할 수 있다.
        - 아래 개발자 도구를 보면 `Intenration installed` 를 볼 수 있다.
    - **debug** 속성을 통해서 러가 sentry에 잘 전달되고 있는지를 콘솔에서 확인할 수 있다.
        - 아래 개발자 도구를 보면 `Captured error event` 부분을 볼 수 있다.
    
    ![image.png](attachment:80faa9d1-3c46-4a89-90f8-7224bb0391eb:image.png)
    

### 3. ErrorBoundary 설정

```tsx
// ErrorBoundary.tsx
import { Component, ErrorInfo, ReactNode } from 'react';
import * as Sentry from '@sentry/react';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
}

interface State {
  hasError: boolean;
}

class ErrorBoundary extends Component<Props, State> {
  public state: State = { hasError: false };

  public static getDerivedStateFromError(): State {
    return { hasError: true };
  }

  public componentDidCatch(error: Error, info: ErrorInfo) {
    console.error('[ErrorBoundary]', error, info);
    Sentry.captureException(err);
  }

  public render() {
    if (this.state.hasError) {
      return this.props.fallback;
    }
    return this.props.children;
  }
}

export default ErrorBoundary;

// Layout.tsx
const Layout = ({ isDark, toggleTheme }: { isDark: boolean; toggleTheme: () => void }) => {
  return (
    <>
      <Header isDark={isDark} toggleTheme={toggleTheme} />
      <ErrorBoundary fallback={<ErrorPage />}>
        <S.Container>
          <Outlet />
        </S.Container>
      </ErrorBoundary>
    </>
  );
};
```

### 4. 수동 Sentry captureException 설정

```tsx
// 에러를 잡는 모든 try-catch문에 수동 Sentry 설정
try {
  const response = await getRoomInfo(session);
  const parseData = fromParseRoomInfo(response);
  setRoomInfo(parseData);
} catch (err) {
  const e = err as Error;
  alert(e.message);
  console.error(err);
  Sentry.captureException(err);
}
  
// 👇 에러에 대한 부가 정보 전달 가능
Sentry.captureException(e, {
  extra: {
     step: 'loginAndLoadSchedulingData',
     message: e.message,
   },
});
```

## 🏁 Sentry가 에러를 인식하는 기준은?

### 🟢 자동으로 잡는 에러

- 전역으로 발생하는 에러

### 🔴 자동으로 잡지 않는 에러

- try-catch
- 커스텀 Errorboundary
- 이벤트 핸들러 내 예외
- setTimeout/setInterval 내부 예외