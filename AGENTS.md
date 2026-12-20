> **작업 순서** · 이 문서와 [프로젝트 안내](./README.md)를 먼저 읽는다. 수정할 파일까지 경로를 따라 하위 지침을 확인하고, 기존 변경 사항과 이번 작업의 검증 범위를 구분한다.

<!-- repo-navigation:begin -->
# 에이전트 작업 가이드 · memory-review-engine

암기 랩들이 함께 쓰는 간격 반복 복습 엔진입니다. FSRS-6 공식(안정도·난이도·떠올릴 확률, 평가 4단계, 목표 유지율)을 의존성 없이 구현했습니다.

- 작업 전 읽을 문서 · `README.md`, `docs/ARCHITECTURE.md`.

## 변경 지점 찾기

- 환경·빌드 설정 · `package.json`. 버전과 작업 디렉터리를 확인하고 기존 잠금 파일을 유지한다.
- 화면 구성 — `src/index.js`
- 산출물 생성 — `scripts/build.mjs`
- 상태·저장 — `src/store.js` · `save`, `sync`, `createReviewStore`, `load` · `localStorage`
- 진입 후보 — `demo/app.js` · `render`, `now`, `next`, `pct` · `localStorage`
- `src/fsrs.js` · `stepToMinutes`, `rawInitDifficulty`, `stepMemory`, `learningStepMinutes`
- 화면 구성 — `demo/index.html` · `reset`, `stats`, `study-title`, `clock`
- 화면 구성 — `demo/styles.css` · `top`, `sub`, `panel`, `row`

## 함께 추적할 참조

- `src/index.js`에서 참조하는 경로 · `src/fsrs.js`, `src/store.js`.
- `scripts/build.mjs`에서 참조하는 경로 · `package.json`, `src/fsrs.js`, `src/store.js`.
- `src/store.js`에서 참조하는 경로 · `src/fsrs.js`.
- `demo/index.html`에서 참조하는 경로 · `demo/styles.css`, `demo/app.js`.
- 이름이나 형식을 바꾸기 전에 참조 측의 기본값과 경로 해석을 확인한다. 직접 적힌 참조만으로 동적 로딩이나 모든 호출 관계가 드러나지는 않는다.
- 작성 당시 변경 이력에서 함께 살펴볼 파일 · `demo/app.js`, `demo/index.html`, `demo/styles.css`. 작업 시점에는 `git log -5 --oneline -- .`에서 범위를 다시 확인한다.

## 작업 순서와 회귀 기준

- `src/store.js` · `createReviewStore` 정의 부근의 `pickStorage`, `load` 호출을 대조한다. 입력 가공과 결과 반영 중 어느 단계에서 값이 달라지는지 나눠 본다.
- `demo/app.js` · `render` 정의 부근의 `now`, `pct`, `when`, `next` 호출을 대조한다. 입력 가공과 결과 반영 중 어느 단계에서 값이 달라지는지 나눠 본다.
- `src/fsrs.js` · `stepMemory` 정의 부근의 `forgettingCurve`, `nextShortTermStability`, `nextForgetStability`, `nextRecallStability` 호출을 대조한다. 입력 가공과 결과 반영 중 어느 단계에서 값이 달라지는지 나눠 본다.
- `demo/app.js` · `click` 이벤트 등록 지점을 찾는다. 동일 동작에서 핸들러가 두 번 불리거나 화면 전환 후 남는지 확인한다.
- 대표 입력 한 건으로 변경 전 결과를 남긴다. 정상 입력과 빈 값, 경계값을 비교한다. 성공 후 같은 동작을 다시 수행했을 때 이전 결과와 상태가 섞이지 않는지 확인한다.
- 모바일 세로 화면과 넓은 화면에서 긴 제목, 키보드 포커스, 뒤로 이동과 다시 열기를 확인한다. 표시만 바꾼 경우 저장 형식과 원본 값이 유지되는지 대조한다.
- `src/store.js` · 빈 저장소와 이전 버전 데이터로 각각 시작한다. 읽기 실패가 정상 데이터 덮어쓰기로 이어지지 않는지 확인한다.

## 검증과 인계

- `test/store.test.js`에서 `src/store.js`, `src/fsrs.js` 참조를 확인한다. 검토할 사례 · `id 목록으로 카드를 만들고 평가를 저장·다시 읽는다`, `목록에서 빠진 카드는 숨기되 기록은 남기고, 새 id 는 추가한다`.
- `test/dist.test.js`에서 `scripts/build.mjs` 참조를 확인한다. 검토할 사례 · `dist/memory-review.js 가 전역 MemoryReview 를 만든다`.
- `test/fsrs.test.js`에서 `src/fsrs.js` 참조를 확인한다. 검토할 사례 · `ts-fsrs 와 같은 평가 순서에서 다음 간격이 같다 (ivl_history)`, `최대 간격을 넘지 않는다`.
- 기존 의존성 환경에서 `package.json`의 실행 내용을 확인한다. 변경 범위에 맞춰 `npm test` → `npm run build` 순으로 선택한다.
- 검사 후보 · `test/store.test.js` — `fakeStorage`.
- 검사 후보 · `test/dist.test.js`.
- 검사 후보 · `test/fsrs.test.js` — `close`.
- 좁은 범위로 재현할 때는 테스트의 사전 조건과 외부 의존성을 먼저 읽고 `node --test test/store.test.js`, `node --test test/dist.test.js` 중 해당하는 명령을 선택한다.
- 작업 전후 `git status --short`로 기존 변경을 구분한다. `git diff --cached --check`와 `git diff --cached --stat`으로 커밋 범위를 확인한다. 실행한 검사와 미실행 사유를 구분하고 인증값과 개인 자료는 제외한다.
<!-- repo-navigation:end -->
