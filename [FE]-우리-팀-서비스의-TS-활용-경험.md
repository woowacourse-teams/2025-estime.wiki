<h1><strong>🧐 우리팀의 생각</strong></h1>
<h2><strong>우리 팀/서비스의 TS 활용 경험</strong></h2>
<h3><strong>TypeScript는 우리 팀에 도움이 되고 있나요? 어떤 측면에서 도움이 되고, 혹은 어떤 측면에서는 어려움이나 불편을 겪고 있나요?</strong></h3>
<h3>도움이 되는 부분</h3>
<ol>
<li>컴포넌트 props, Request, API Response 등 타입으로 모두 선언 해놓아서 타입스크립트의 자동 완성, 오타 탐지, 타입 오류 체크, 빠른 개발 등의 이점을 얻을 수 있었다.</li>
<li>런타임 환경이 아닌, 컴파일 단계에서 에러가 체크되기 때문에 불필요한 디버깅 과정을 줄일 수 있다.</li>
</ol>
<h3>불편한 부분</h3>
<ol>
<li>타입 지정하기 귀찮다.</li>
</ol>
<h3><strong>우리 팀에서 TypeScript를 사용할 때 중요하게 생각하는 부분은?</strong></h3>
<ul>
<li>가능한 추론이 되도록 타입을 좁혀서 작성하기를 원한다.</li>
<li>any 사용하지 않기</li>
<li>as로 타입 단언 하지 않기</li>
<li>공통으로 사용되는 타입 SSOT 지키기</li>
<li>타입 네이밍을 명확히 구분하기 위해서 최대한 명시적으로 작성하되 뒤에 Type을 붙여서 사용한다.</li>
</ul>
<h2><strong>Component</strong></h2>
<h3><strong>선언 방식</strong></h3>
<ul>
<li>화살표 함수 표현식</li>
</ul>
<h3><strong>Props</strong></h3>
<ul>
<li>컴포넌트 파일 내에 ‘컴포넌트 이름 + props’로 네이밍</li>
<li>ComponentProps&lt;요소&gt; 확장한 형태로 사용</li>
</ul>
<pre><code class="language-jsx">interface ButtonProps extends ComponentProps&lt;'button'&gt; {
  size?: 'small' | 'medium' | 'large';
  color: ColorsKey;
  selected?: boolean;
  disabled?: boolean;
  children: React.ReactNode;
}

const Button = ({ size, color, selected, disabled, children, ...props }: ButtonProps) =&gt; {
  return (
    &lt;S.Container size={size} color={color} selected={selected} disabled={disabled} {...props}&gt;
      {children}
    &lt;/S.Container&gt;
  );
};

export default Button;
</code></pre>
<h3><strong>Component with Children / Component without Children</strong></h3>
<p>(1) Component with Children</p>
<ul>
<li>children 타입 : props에서 <code>React.ReactNode</code>로 지정</li>
</ul>
<pre><code class="language-jsx">interface AccordionProps {
  children: React.ReactNode;
  title: string;
  isOpen: boolean;
  onToggle: () =&gt; void;
}

const Accordion = ({ title, children, isOpen, onToggle }: AccordionProps) =&gt; {
  return (
    &lt;S.Container&gt;
      &lt;S.Header onClick={onToggle}&gt;
        &lt;Text variant={'h3'}&gt;{title}&lt;/Text&gt;
        &lt;ArrowButton isOpen={isOpen} /&gt;
      &lt;/S.Header&gt;
      &lt;S.Content isOpen={isOpen}&gt;{children}&lt;/S.Content&gt;
    &lt;/S.Container&gt;
  );
};

export default Accordion;

</code></pre>
<p>(2) Component without Children</p>
<ul>
<li>따로 타입 지정하지 X</li>
</ul>
<pre><code class="language-jsx">interface ArrowButtonProps {
  isOpen: boolean;
}

const ArrowButton = ({ isOpen }: ArrowButtonProps) =&gt; {
  const { colors } = useTheme();

  return (
    &lt;S.Container isOpen={isOpen}&gt;
      &lt;IArrow color={colors.text} /&gt;
    &lt;/S.Container&gt;
  );
};

export default ArrowButton;

</code></pre>
<h3><strong>Event</strong></h3>
<ul>
<li><code>e: React.~~ Event</code> 형식으로 사용</li>
</ul>
<pre><code class="language-jsx">  const onMouseUp = useCallback((e?: React.MouseEvent) =&gt; {
    if (!draggingRef.current) return;

    if (e) {
      e.preventDefault();
      e.stopPropagation();
    }

    draggingRef.current = false;
  }, []);
</code></pre>
<h2><strong>Hooks</strong></h2>
<h3><strong>기본 훅</strong></h3>
<p>(1) 타입 추론 되는 경우 타입 추론 이용 (따로 명시 X)</p>
<p>(2) 타입을 지정해줘야 하는 경우 <code>useState&lt;T&gt;(초기값)</code> 형태로 지정</p>
<pre><code class="language-jsx">  const [isDark, setIsDark] = useState(false);

  
  const [roomInfo, setRoomInfo] = useState&lt;RoomInfo&gt;(initialRoomInfo);
</code></pre>
<h3><strong>Ref</strong></h3>
<ul>
<li>처음에는 ref가 Null 이기 때문에 null도 가능하도록 설정</li>
</ul>
<pre><code class="language-jsx">  const modalRef = useRef&lt;HTMLElement | null&gt;(null);
</code></pre>
<h2><strong>모듈</strong></h2>
<h3><strong>type 관리 방식</strong></h3>
<p>(1) 네이밍 컨벤션</p>
<ul>
<li>도메인 이름과 관련지어 네이밍 ex) 방 정보 → RoomInfo</li>
<li>타입임을 구분하기 위해서 뒤에 Type을 붙여준다.</li>
</ul>
<p>(2) 디렉터리 구조</p>
<p><code>src/types/~~~~.ts</code></p>
<p>(3) 선언 위치</p>
<ul>
<li>props인 경우 컴포넌트 내부에 같이 작성</li>
<li>공통으로 사용되는 타입인 경우 <code>src/types</code> 에 따로 타입 파일 생성하여 작성</li>
</ul>
<h3><strong>type import/export</strong></h3>
<p>(1) import type</p>
<pre><code class="language-jsx">import type { RoomInfo } from '@/types/roomInfo';
</code></pre>
<p>(2) export type/interface</p>
<pre><code class="language-jsx">export interface RoomInfo {
  title: string;
  availableDates: Set&lt;string&gt;;
  time: { startTime: string; endTime: string };
  deadLine: { date: string; time: string };
  isPublic: 'public' | 'private';
}
</code></pre>
<pre><code class="language-jsx">export type HTTPMethod = 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE';
</code></pre>
<h2><strong>API</strong></h2>
<h3><strong>Request / Response Type</strong></h3>
<p>apis 폴더 하위에 도메인별로 폴더 분리 → API 요청 핸들러 함수 및 타입 모두 정의</p>
<p><code>apis/room/room.ts</code></p>
<pre><code class="language-jsx">export const createRoom = async (body: CreateRoomRequestType): Promise&lt;CreateRoomResponseType&gt; =&gt; {
  return await api.post(`${ROOM_API_PATH}`, body);
};
</code></pre>
<p><code>apis/room/type.ts</code></p>
<pre><code class="language-jsx">export interface CreateRoomRequestType {
  title: string;
  availableDates: string[];
  startTime: string;
  endTime: string;
  deadLine: string;
  isPublic: boolean;
}

export interface CreateRoomResponseType {
  session: string;
}
</code></pre>
<h2><strong>빌드 설정</strong></h2>
<h3><strong>loader</strong></h3>
<p>(1) babel-loader</p>

@babel/preset-env | 최신 JS 문법을 브라우저 호환 가능한 문법으로 변환
-- | --
@babel/preset-typescript | TypeScript를 JS로 변환 (타입 제거)
@babel/preset-react | JSX → React.createElement 또는 자동 변환 (React 17+)


<p><strong>production 환경</strong></p>
<ol>
<li>
<p>css-loader: JS에서 CSS import 할 수 있도록 해줌</p>
</li>
<li>
<p>MiniCssExtractPlugin.loader: CSS를 JS 번들에 포함하지 않고, 별도의 .css 파일로 추출해서 &lt;link&gt; 태그로 넣어줌</p>
<p><strong>→ 성능 최적화, 캐싱을 위해 사용</strong></p>
</li>
</ol>
<p><strong>dev 환경</strong></p>
<ol>
<li>
<p>style-loader: <strong>브라우저에서 따로 CSS 파일을 다운로드할 필요 없이</strong>, JS가 실행될 때 자동으로 스타일이 적용</p>
<p><strong>→ 개발 중 빠른 스타일 반영을 위해 사용</strong></p>
</li>
</ol>
<h3><strong>tsconfig</strong></h3>
<pre><code class="language-json">{
  &quot;compilerOptions&quot;: {
    &quot;target&quot;: &quot;ES2020&quot;,
    &quot;lib&quot;: [&quot;DOM&quot;, &quot;DOM.Iterable&quot;, &quot;ES6&quot;],
    &quot;allowJs&quot;: true,
    // node_modules 안의 타입 정의 검사는 건너뜀 — 빌드 속도↑
    &quot;skipLibCheck&quot;: true,

    // CommonJS ↔ ES Module 간 import/require 혼용 시 편하게 동작
    &quot;esModuleInterop&quot;: true,
    &quot;allowSyntheticDefaultImports&quot;: true,

    // 모든 타입 오류를 엄격하게 체크
    &quot;strict&quot;: true,

    // 대·소문자 다른 파일 이름을 OS마다 혼동하지 않도록 강제
    &quot;forceConsistentCasingInFileNames&quot;: true,

    // switch 문에서 case 누락(떨어지는) 방지
    &quot;noFallthroughCasesInSwitch&quot;: true,

    // 번들 결과 모듈 형식 — 최신 ESNext(rollup·webpack이 후처리)
    &quot;module&quot;: &quot;ESNext&quot;,

    // Node 방식의 모듈 탐색 규칙 사용
    &quot;moduleResolution&quot;: &quot;node&quot;,

    // *.json 파일도 import 가능
    &quot;resolveJsonModule&quot;: true,

    // 각 파일을 독립 모듈로 취급하여 빠른 트랜스파일 (Babel처럼)
    &quot;isolatedModules&quot;: true,

    // tsc가 실제 .js를 내보내지 않음 — 타입 검사 전용 설정
    &quot;noEmit&quot;: true,

    // React 17+의 새 JSX 변환 방식 사용
    &quot;jsx&quot;: &quot;react-jsx&quot;,

    // 절대 경로 import에 기준이 될 루트
    &quot;baseUrl&quot;: &quot;.&quot;,

    // &quot;@/컴포넌트&quot; 같이 별칭 경로 지정
    &quot;paths&quot;: {
      &quot;@/*&quot;: [&quot;src/*&quot;]
    }
  },

  // 타입 검사 대상 소스
  &quot;include&quot;: [&quot;src/**/*&quot;, &quot;.storybook/**/*&quot;],

  // 검사 대상에서 제외할 디렉터리
  &quot;exclude&quot;: [&quot;node_modules&quot;, &quot;dist&quot;]
}

</code></pre>
<h1><strong>🧙‍♂️ 공유하고 싶은 내용</strong></h1>
<blockquote>
<p>뿌듯한 부분, 도움이 필요한 부분, 우리 팀의 팁 등등</p>
</blockquote>
<ul>
<li>Flex와 Wrapper
<ul>
<li>
<p>Flex와 Wrapper 공통 레이아웃 컴포넌트 작성</p>
</li>
<li>
<p>공통 레이아웃 컴포넌트를 작성해놓음으로써 코드의 일관성을 유지하고 레이아웃 컴포넌트의 역할을 명확히 할 수 있다</p>
</li>
<li>
<p>레이아웃을 지정할 때 이 컴포넌트를 재사용하면 돼서 편리함</p>
<ul>
<li>Wrapper: flex를 제외한 전체적인 스타일을 지정할 수 있는 Wrapper 컴포넌트 사용</li>
</ul>
<pre><code class="language-tsx">const Wrapper = ({ maxWidth = 'fit-content', center = true, children, ...rest }: WrapperProps) =&gt; {
  return (
    &lt;S.Container maxWidth={maxWidth} center={center} {...rest}&gt;
      {children}
    &lt;/S.Container&gt;
  );
};
</code></pre>
<ul>
<li>Flex: flex와 관련된 스타일을 지정하는 Flex 컴포넌트 사용</li>
</ul>
<pre><code class="language-tsx">const Flex = ({ children, ...rest }: FlexProps) =&gt; {
  return &lt;S.Container {...rest}&gt;{children}&lt;/S.Container&gt;;
};

const FlexItem = ({ children, flex }: FlexItemProps) =&gt; {
  return &lt;S.Item flex={flex}&gt;{children}&lt;/S.Item&gt;;
};
</code></pre>
</li>
<li>
<p>Flex와 Wrapper 내부에 타입으로 스타일 변수 지정</p>
<ul>
<li>디자인 시스템을 기반으로 gap 변수 값을 타입으로 지정해서 Flex와 같은 공통 레이아웃 컴포넌트에서 추론이 되게 함으로써 편하게 작성할 수 있도록 설정</li>
</ul>
<pre><code class="language-tsx">// 디자인 시스템을 기반으로 작성된 변수를 타입으로 관리 
export type CSSGapVar =
  | 'var(--gap-1)'
  | 'var(--gap-2)'
  | 'var(--gap-3)'
  | 'var(--gap-4)'
  | 'var(--gap-5)'
  | 'var(--gap-6)'
  | 'var(--gap-7)'
  | 'var(--gap-8)'
  | 'var(--gap-9)'
  | 'var(--gap-10)'
  | 'var(--gap-11)'
  | 'var(--gap-12)';
</code></pre>
<pre><code class="language-tsx">export interface FlexProps {
  children: React.ReactNode;
  justify?: 'flex-start' | 'center' | 'flex-end' | 'space-between' | 'space-around';
  align?: 'flex-start' | 'center' | 'flex-end' | 'stretch' | 'baseline';
  direction?: 'row' | 'column';
  wrap?: 'nowrap' | 'wrap' | 'wrap-reverse';
  gap?: CSSGapVar; // 타입으로 불러와서 gap에 지정
}
</code></pre>
</li>
</ul>
</li>
</ul>
<!-- notionvc: 8feba5c0-143e-449b-ab3b-7e998f80c56b -->