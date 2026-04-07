# 상세 스펙 — The Kibitzer

## 1. 프로젝트 범위

체스 게임 PGN을 import하여 수 단위로 재생하고, Stockfish 평가치를 보며, 분기를 만들고, LLM에게 해설을 요청하는 브라우저 기반 단일 페이지 앱.

서버 없음. 모든 연산은 브라우저에서 실행된다. Anthropic API 키는 사용자가 직접 입력하며 localStorage에만 보관한다.

---

## 2. 기능 요구사항

### 2.1 PGN Import / Export

- 파일 드롭 또는 텍스트 붙여넣기로 PGN 로드
- 세션당 게임 하나. 새 PGN import 시 기존 게임 교체 (확인 다이얼로그 포함)
- variation(분기)이 있는 PGN 파싱 지원
- NAG(`!`, `?`, `!!`, `??`, `!?`, `?!`) 파싱/표시
- PGN export: 현재 트리 상태를 표준 PGN으로 직렬화 (variation, NAG, 코멘트 포함)
- lichess/chessbase 호환 `[%cal]`, `[%csl]` 주석으로 shapes export

### 2.2 보드 재생

- cm-chessboard로 보드 렌더링
- ←/→ 키 또는 버튼으로 수 단위 이동
- 보드에서 직접 기물을 드래그해서 수를 두면 새 자식 노드 생성(variation)
- 현재 노드의 `shapes`(화살표/하이라이트) 렌더링
- 우클릭 드래그로 화살표 그리기, 우클릭으로 스퀘어 하이라이트 (lichess 방식)
- 기물 드래그 중 합법 이동 가능 스퀘어 표시

### 2.3 Stockfish 엔진

- stockfish.js WASM, Web Worker로 실행 (UI 블로킹 없음)
- 기본값: depth 18, MultiPV 3
- UI 슬라이더로 depth(10~30) / MultiPV(1~5) 조절 가능
  - 각 설정 변경 시 설명 툴팁: depth 변경 → "더 깊이 탐색, 시간 증가", MultiPV 변경 → "표시되는 후보수 변경"
- 수 이동 시 분석 자동 시작. 같은 FEN이면 캐시 사용(재분석 없음)
- 평가 바: 백/흑 유불리 시각화. 폰 단위 환산 표시
- MultiPV 목록: 상위 N수를 SAN 표기 + 평가치로 표시. 클릭하면 해당 수로 이동(노드 생성)

### 2.4 게임 트리

- 루트 노드(초기 포지션)에서 수가 쌓이면 자식 노드 추가
- `childrenIds[0]` = 메인라인, 나머지 = variations
- 수 목록 패널: 메인라인 수 목록 + variation 들여쓰기 표시. 클릭으로 노드 이동
- 분기 수를 메인라인으로 승격 가능
- 노드 삭제(서브트리 전체 삭제)

### 2.5 LLM 해설

- 현재 노드에서 "해설 요청" 버튼
- Anthropic API에 스트리밍 요청. 응답을 실시간으로 표시
- 완료 후 `llmComments` 배열에 저장 (tone, model, createdAt 포함)
- 같은 노드에서 다른 톤으로 재요청 가능. 기존 해설 덮어쓰지 않음
- 저장된 해설 목록 표시 + 개별 삭제

#### 해설 톤 프리셋

UI에서 선택 가능한 시스템 프롬프트 프리셋:
- `friendly_coach`: 격려 중심, 학습자 관점에서 설명
- `strict_coach`: 실수를 직설적으로 지적, 최선수 강조
- `commentator`: 게임 해설 방송 스타일
- `custom`: 사용자가 직접 시스템 프롬프트 작성

### 2.6 학습 편의 기능

- 책갈피(`bookmark`): 토글. 책갈피 노드 목록 패널
- 텍스트 메모(`comment`): 노드별 자유 텍스트
- localStorage에 게임 상태 저장/불러오기 (리뷰 이어서 하기)
- 설정 패널: 기본 엔진 설정, 기본 해설 톤, API 키 관리

---

## 3. 데이터 구조

### 3.1 게임 트리 노드 스키마

```js
// GameNode
{
    id: string,                   // UUID v4. 고유 식별자
    fen: string,                  // 이 수가 놓인 후의 FEN 문자열
    move: {                       // 루트 노드는 null
        san: string,              // 'Nf3' — 화면 표시용 표준 대수 표기
        uci: string,              // 'g1f3' — 엔진 입출력용 UCI 형식
        from: string,             // 'g1' — 편의 필드 (uci에서 derive 가능하나 유지)
        to: string,               // 'f3'
        promotion: string|null,   // 'q'|'r'|'b'|'n' — 프로모션 시
    } | null,

    eval: {                       // Stockfish 분석 결과. 미분석이면 null
        depth: number,            // 실제 탐색 깊이
        score: {
            type: 'cp' | 'mate',  // centipawn 또는 강제 체크메이트
            value: number,        // cp: 백 기준 centipawn. mate: 남은 수
        },
        pv: string[],             // UCI 형식 최선 라인 (최대 10수 정도)
        multipv: Array<{          // MultiPV 후보수 목록
            rank: number,
            move: string,         // UCI
            san: string,          // SAN (chess.js로 변환)
            score: { type, value },
            pv: string[],
        }>,
    } | null,

    nags: string[],               // ['?!', '??'] — PGN NAG 기호
    comment: string,              // 사용자 텍스트 메모
    llmComments: Array<{          // LLM 해설 목록
        id: string,               // UUID
        text: string,             // 해설 본문
        tone: string,             // 프리셋 키 ('friendly_coach' 등)
        model: string,            // 'claude-opus-4-6' 등
        createdAt: string,        // ISO 8601
    }>,
    shapes: Array<                // 화살표/하이라이트
        | { type: 'arrow', from: string, to: string, color: string }
        | { type: 'circle', square: string, color: string }
    >,
    bookmark: boolean,

    createdAt: string,            // ISO 8601 — 노드 생성 시각
    modifiedAt: string,           // ISO 8601 — 마지막 수정 시각

    parentId: string | null,      // 루트 노드는 null
    childrenIds: string[],        // childrenIds[0] = 메인라인, 나머지 = variations
}
```

### 3.2 게임 상태 (store)

```js
// GameState
{
    nodes: Map<string, GameNode>,  // id → node
    rootId: string,                // 루트 노드 id
    currentNodeId: string,         // 현재 포커스된 노드 id
    headers: {                     // PGN 헤더 정보
        White: string,
        Black: string,
        Date: string,
        Result: string,
        Event: string,
        // ...기타 PGN 태그
    },
}
```

### 3.3 앱 전역 설정 (localStorage)

```js
// AppSettings
{
    apiKey: string,               // Anthropic API 키
    defaultDepth: number,         // 기본 엔진 깊이 (기본: 18)
    defaultMultiPV: number,       // 기본 MultiPV (기본: 3)
    defaultTone: string,          // 기본 해설 톤 프리셋
    customTones: Array<{          // 사용자 정의 톤
        key: string,
        name: string,
        systemPrompt: string,
    }>,
}
```

---

## 4. 모듈 경계

### `src/tree/`

- `GameTree` 클래스 또는 함수 모음
- 노드 생성(`createNode`), 자식 추가(`addChild`), 노드 삭제(`deleteSubtree`)
- 순회: `getPath(nodeId)` → 루트→현재 노드 경로, `getMainline()` → 메인라인 배열
- PGN 파싱: chess.js의 pgn 파서 활용, 결과를 트리로 변환
- PGN 직렬화: 트리 → 표준 PGN 문자열 (variation, NAG, comment, shapes 포함)
- 의존: chess.js만. 다른 내부 모듈 참조 없음

### `src/engine/`

- `EngineWorker` 클래스
- Web Worker에 Stockfish WASM 로드
- `analyze(fen, depth, multiPV)` → Promise<EvalResult>
- FEN 기반 캐시 (Map)
- 진행 중 분석이 있으면 중단 후 새 요청 처리
- 의존: 없음 (독립 모듈)

### `src/llm/`

- `LLMClient` 클래스
- Anthropic Messages API 호출 (fetch 직접 사용)
- `buildPrompt(tree, currentNodeId, question, tone)` → string
  - 트리를 PGN 변형 텍스트로 직렬화 (아래 §5 참조)
- 스트리밍 응답 처리 (Server-Sent Events)
- 의존: `src/tree/` (직렬화용)

### `src/board/`

- cm-chessboard 래퍼
- FEN 설정, 기물 이동 이벤트 핸들링
- shapes 렌더링 (화살표/하이라이트)
- 드래그앤드롭 → 합법 수 검사(chess.js) → 이동 이벤트 emit
- 의존: chess.js (합법 수 검사), cm-chessboard

### `src/store/`

- 전역 게임 상태 관리
- `GameState` 객체 보관
- 상태 변경 함수들: `setCurrentNode`, `addVariation`, `updateEval` 등
- 상태 변경 시 구독 콜백 호출 (간단한 pub/sub)
- localStorage 직렬화/역직렬화
- 의존: `src/tree/`

### `src/ui/`

- DOM 컴포넌트들. `store` 구독 후 상태 변경 시 리렌더
- `MoveList`: 수 목록 + variation 표시
- `EvalBar`: 평가 바
- `CandidateMoves`: MultiPV 후보수 목록
- `TreePanel`: 분기 트리 시각화
- `LLMPanel`: 해설 요청 + 저장된 해설 표시
- `SettingsPanel`: 엔진 설정, API 키, 해설 톤

---

## 5. LLM 프롬프트 형식

### 직렬화 규칙

- 현재 노드 기준으로 **루트에서 현재까지의 경로**를 메인 PGN으로 표시
- 각 수에 평가치 주석 `{[+0.18]}` 또는 `{[M3]}` (mate in 3)
- 형제 variation은 PGN 표준 괄호 `()` 로 표시. 한 단계만 (너무 깊어지면 생략)
- 현재 노드 위치 명시
- NAG가 있으면 수 뒤에 표시

### 프롬프트 구조

```
[시스템 프롬프트 — 해설 톤 프리셋]

다음은 현재 리뷰 중인 체스 게임입니다.

[게임 메타 정보]
White: Magnus Carlsen
Black: Hikaru Nakamura
Event: ...

[수순]
1. e4 {[+0.15]} e5 {[+0.20]}
2. Nf3 {[+0.18]} ( 2. d4 {[+0.30]} d5 {[+0.25]} ) 2... Nc6 {[+0.22]}
3. Bb5 {[+0.25]} a6 {[+0.20]}

[현재 포지션: 3...a6 이후]
[FEN: r1bqkbnr/1ppp1ppp/p1n5/1B2p3/4P3/5N2/PPPP1PPP/RNBQK2R w KQkq - 0 4]

[사용자 질문]
여기서 Bxc6이 왜 중요한 선택지인지 설명해주세요.
```

### 컨텍스트 범위

- 기본: 현재 노드까지의 전체 경로 + 형제 분기 1단계
- 게임이 매우 길 경우(40수 이상): 현재 노드 기준 전후 10수만 포함 (토큰 제한 고려)
- 컨텍스트 범위는 추후 설정으로 조절 가능하게

---

## 6. 비기능 요구사항

- **서버 없음**: 모든 연산은 브라우저에서. API 키는 localStorage에만
- **정적 호스팅**: GitHub Pages에서 동작. 빌드 도구 없이 ES modules + CDN으로 로드 가능하게 설계
- **오프라인**: Stockfish 분석은 오프라인에서도 동작 (WASM 로컬 로드). LLM만 네트워크 필요
- **성능**: 수 이동 → 화면 갱신 < 100ms (엔진 분석 제외). 엔진은 비동기

---

## 7. 미결 사항

- 빌드 도구 도입 여부: CDN + 순수 ES modules로 갈지, Vite 같은 번들러 쓸지. 현재는 빌드 없이 진행, 필요 시 마일스톤 3~4 즈음 재검토
- 서브보드 기능(LLM 응답의 수순을 보드로 시각화): 마일스톤 4에서 재검토
- `eval.engine` 필드(엔진 버전 기록): 구현 시점에 판단
