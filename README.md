# The Kibitzer

> "키비처(kibitzer)"는 체스 판 옆에서 훈수 두는 관전자를 뜻한다.

혼자 체스를 공부할 때 쓸 PGN 리뷰 + LLM 해설 도구. chess.com game review나 lichess 분석보드의 자작/축소판이다.

## 이 프로젝트의 정체성

**만들어 쓰는 학습 도구**다. 시판 제품의 대체가 목적이 아니고, 내가 원하는 방식대로 깎아 쓰는 DIY 만족감이 본체다.

- chess.com / lichess 분석 기능을 대체하려는 게 아님
- 범용 체스 플랫폼도 아님
- 오직 나의 게임을 내가 원하는 방식으로 복기하고, LLM에게 원하는 질문을 하기 위한 도구

## 핵심 기능

- PGN import → 보드 위에서 ←/→로 수 재생
- 각 수마다 Stockfish 평가치 + 상위 N수 표시
- 보드에서 다른 수를 두면 분기(variation) 생성, 트리 구조로 관리
- 분기 노드에서 LLM 해설 요청 (Anthropic API)
- 화살표/하이라이트로 시각적 메모, 텍스트 메모, 책갈피
- 해설 톤 커스텀 (시스템 프롬프트 프리셋)

## 비목표

- 온라인 대전, 퍼즐, 개인정보 저장 등 플랫폼 기능
- 모바일 최적화
- 다인 협업

## 기술 스택

| 항목 | 선택 |
|---|---|
| 언어/환경 | Vanilla JS, 정적 호스팅 (GitHub Pages) |
| 보드 렌더링 | [cm-chessboard](https://github.com/shaack/cm-chessboard) |
| 체스 로직 | [chess.js](https://github.com/jhlywa/chess.js) |
| 엔진 | [stockfish.js](https://github.com/lichess-org/stockfish.js) (WASM, Web Worker) |
| LLM | Anthropic API (키는 브라우저에 직접 입력, 서버 없음) |

## 실행

정적 파일이므로 로컬 서버로 바로 열면 된다.

```bash
npx serve .
# 또는
python -m http.server 8080
```

브라우저에서 `http://localhost:8080` 접속.

Anthropic API 키는 앱 설정 화면에서 입력한다. 키는 `localStorage`에만 저장되며 외부로 전송되지 않는다.
