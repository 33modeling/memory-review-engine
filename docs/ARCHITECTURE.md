# memory-review-engine 소프트웨어 설계

암기 랩 공통 FSRS-6 간격 반복 복습 엔진(의존성 없음)과 localStorage 어댑터·한국어 데모


### 실행과 구성

`demo/app.js`, `demo/index.html`, `src/index.js`, `package.json`, `scripts/build.mjs`, `src/fsrs.js`, `src/store.js`, `docs/rea/scripts/run-rea.sh`

### 모듈 연결

| 호출 또는 재노출 모듈 | 참조하는 로컬 모듈 |
|---|---|
| `src/index.js` | `src/fsrs.js`, `src/store.js` |
| `src/store.js` | `src/fsrs.js` |

### 코드에서 찾을 수 있는 동작

| 구현 위치 | 함수 또는 타입 |
|---|---|
| `demo/app.js` | `now`, `span`, `pct`, `when`, `next` |
| `src/fsrs.js` | `forgettingFactor`, `forgettingCurve`, `intervalFromStability`, `nextDifficulty`, `nextRecallStability` |
| `src/store.js` | `memoryStorage`, `pickStorage`, `createReviewStore`, `load`, `save` |
| `docs/rea/scripts/summarize.py` | `j`, `sha`, `scrub` |

### 브라우저 상태

- `demo/app.js`에서 `getItem`, `removeItem`, `setItem` 연산을 사용합니다.

### 변경 검증

프로젝트가 제공하는 명령은 `npm run build`, `npm test`입니다.
관련 검사는 `test/dist.test.js`, `test/fsrs.test.js`, `test/store.test.js`에서 확인할 수 있습니다.

### 요청과 상태 변경

- `demo/app.js` — 처리하는 이벤트는 `click`입니다. 상태 접근에는 `localStorage.getItem`, `localStorage.setItem`, `localStorage.removeItem`을 사용합니다.

### 구성요소 간 처리 흐름

- `src/fsrs.js:90` · `stepMemory` → {`round8`, `initStability`, `initDifficulty`, `forgettingCurve`}
- `src/fsrs.js:161` · `preview` → {`toMs`, `elapsedDays`, `forgettingCurve`, `stepMemory`}
- `src/store.js:11` · `pickStorage` → {`memoryStorage`} / 호출 경계 `s.setItem`, `s.removeItem` / 함수 안에 예외를 받는 처리 경로가 있습니다.
- `src/store.js:33` · 호출 경계 `store.getItem` / 함수 안에 예외를 받는 처리 경로가 있습니다.

### 테스트로 고정한 동작

- dist/memory-review.js 가 전역 MemoryReview 를 만든다 (`test/dist.test.js`)
- ts-fsrs 와 같은 평가 순서에서 다음 간격이 같다 (ivl_history) (`test/fsrs.test.js`)
- 첫 평가: 안정도·난이도·간격·상태 (`test/fsrs.test.js`)
- id 목록으로 카드를 만들고 평가를 저장·다시 읽는다 (`test/store.test.js`)

검토 기준 커밋은 `ee3df92b0264cb40c246df6d862c12f29dcef909`입니다.
