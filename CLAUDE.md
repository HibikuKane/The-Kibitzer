# CLAUDE.md — The Kibitzer 작업 가이드

## 프로젝트 개요와 가치관

"내가 깎아 쓰는 체스 학습 도구." 시판 제품 대체가 아니라 DIY 만족감이 본체다.
결정을 내릴 때 "범용 사용자에게 유용한가?"가 아니라 "이 도구의 주인에게 유용한가?"를 기준으로 삼는다.
불필요한 일반화, 불필요한 확장성, 불필요한 설정 옵션은 만들지 않는다.

## 아키텍처 개요

```
src/
  board/    # cm-chessboard 래퍼. 보드 렌더링, 드래그앤드롭, 화살표/하이라이트
  engine/   # Stockfish Web Worker 관리. 분석 요청/응답, 큐 처리
  tree/     # 게임 트리 자료구조. 노드 CRUD, 순회, PGN 직렬화/역직렬화
  llm/      # Anthropic API 클라이언트. 프롬프트 빌드, 트리 직렬화, 응답 파싱
  ui/       # 수 목록, 평가 바, 분기 트리 패널, 컨트롤 바 등 UI 컴포넌트
  store/    # 앱 전역 상태. 현재 게임, 현재 노드, 설정
index.html
main.js     # 진입점. 모듈 조합, 이벤트 연결
```

모듈 간 의존 방향: `ui` → `store` → `tree/engine/llm`. `board`는 `store`에서 FEN을 받아 렌더링만 한다.
모듈끼리 직접 참조하지 않는다. 상태는 `store`를 통해서만 공유한다.

## 코딩 컨벤션

- **들여쓰기**: 4 spaces (탭 없음)
- **따옴표**: single quote
- **세미콜론**: 항상 붙임
- **export**: named export만. `export default` 없음
- **파일명**: kebab-case (`game-tree.js`, `engine-worker.js`)
- **함수명/변수명**: camelCase
- **상수**: UPPER_SNAKE_CASE
- 주석은 로직이 자명하지 않을 때만. 자명한 코드에 설명 주석 붙이지 않음
- 타입 annotation 없음 (plain JS)

## 작업 시작 루틴

세션을 시작하면 반드시 `.agent/current-state.md`를 먼저 읽는다.
현재 마일스톤, 마지막으로 완료한 작업, 다음 할 일을 파악한 뒤 작업을 시작한다.

## 작업 종료/체크포인트 루틴

다음 중 하나라도 해당하면 `.agent/current-state.md`를 갱신하고 커밋한다:
- 마일스톤 하나를 완료했을 때
- 주요 모듈(tree, engine, llm 등) 하나를 완성했을 때
- 세션을 종료할 때 (미완성 상태라도 현재 상태를 기록)

`current-state.md` 갱신 내용: 완료한 항목, 현재 진행 중인 항목, 다음 할 일, 알려진 이슈.

## Git 커밋 규칙

**형식**: `type(scope): 설명`

```
feat(tree): 게임 트리 노드 CRUD 구현
feat(engine): Stockfish Web Worker 통합
feat(board): cm-chessboard 래퍼 + 드래그앤드롭
fix(tree): PGN import 시 변형 파싱 오류 수정
docs(spec): 노드 스키마 확정
chore: 초기 프로젝트 구조 설정
```

- **type**: `feat` / `fix` / `refactor` / `docs` / `chore`
- **scope**: `board` / `engine` / `tree` / `llm` / `ui` / `store` / `spec`
- 한 커밋에 한 가지 의미 단위. 모듈 여러 개를 한 커밋에 묶지 않음
- 커밋 메시지는 한국어 또는 영어 모두 무방

## 의사결정 기록

주요 기술 결정(라이브러리 선택, 자료구조 설계, 프롬프트 전략 변경 등)은 `.agent/decisions.md`에 기록한다.
"왜 이렇게 했는가"를 나중에도 알 수 있어야 한다.

## 상세 스펙 및 로드맵 위치

- 상세 스펙: `.agent/spec.md`
- 마일스톤 로드맵: `.agent/roadmap.md`
- 현재 작업 상태: `.agent/current-state.md`
- 기술 결정 기록: `.agent/decisions.md`
