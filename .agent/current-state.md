# 현재 작업 상태

**마지막 갱신**: 2026-04-07

## 현재 마일스톤

마일스톤 0 — 스펙/환경 설정 완료. **마일스톤 1(PGN import + 재생) 미착수.**

## 완료한 항목

- README.md 작성
- CLAUDE.md 작성 (컨벤션, 루틴, 커밋 규칙)
- .agent/ 디렉토리 구조 생성
  - spec.md (요구사항, 노드 스키마, 모듈 경계, LLM 직렬화 형식)
  - roadmap.md (5단계 마일스톤)
  - current-state.md (이 파일)
  - decisions.md (주요 기술 결정 기록)
- 초기 커밋

## 다음 할 일

마일스톤 1 시작:
1. `index.html` 기본 레이아웃
2. cm-chessboard + chess.js 통합
3. PGN import (파일/텍스트)
4. ←/→ 키 재생

## 알려진 이슈 / 보류 결정

- 서브보드 기능(LLM 응답을 보드로 시각화): 마일스톤 4 설계 시점에 재검토
- `eval.engine` 필드(엔진 버전 기록): 구현 시점에 판단
