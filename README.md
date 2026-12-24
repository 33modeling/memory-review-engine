# memory-review-engine

> **에이전트 작업 안내** · 수정 전 [AGENTS.md](./AGENTS.md)를 먼저 읽고 작업할 하위 폴더의 지침도 확인하세요. 자동으로 읽지 않는 도구에서는 첫 요청에 `저장소 루트의 AGENTS.md와 작업 경로의 하위 지침을 먼저 읽고 진행해.`를 덧붙이세요.

암기 랩들이 함께 쓰는 간격 반복 복습 엔진입니다. FSRS-6 공식(안정도·난이도·떠올릴 확률, 평가 4단계, 목표 유지율)을 의존성 없이 구현했습니다.

- `src/fsrs.js`: 카드 상태, 평가 뒤 다음 복습일, 오늘 복습할 카드, 예상 기억 유지율·7일 예보
- `src/store.js`: localStorage 저장(못 쓰면 메모리로 동작)
- `demo/`: 카드 6장 데모(복습 흐름·통계)
- 분석 기록: `docs/rea/ts-fsrs-analysis.md` (ts-fsrs, MIT. 코드는 옮기지 않고 공식으로 새로 작성)

<!-- code-structure:begin -->
## 코드 구조

[**데이터 흐름 · 변경 영향 · 테스트 · 유지보수 보기 →**](./docs/code-atlas.md)

![memory-review-engine · 코드 구조](./docs/code-structure.svg)

[원본 SVG](./docs/code-structure.svg) · [분석 기준 `b112393b1b`](https://github.com/33modeling/memory-review-engine/tree/b112393b1bcc61421ef21b2eee71119602784358)

<details>
<summary>그림에 표시한 경로와 근거</summary>

- [`src/index.js`](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/src/index.js)
  - [L1](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/src/index.js#L1) 가져옴 → [`src/fsrs.js`](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/src/fsrs.js)
  - [L2](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/src/index.js#L2) 가져옴 → [`src/store.js`](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/src/store.js)
- [`demo/index.html`](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/demo/index.html)
  - [L9](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/demo/index.html#L9) 스타일 적용 → [`demo/styles.css`](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/demo/styles.css)
  - [L67](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/demo/index.html#L67) 불러옴 → [`demo/app.js`](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/demo/app.js)
- [`src/store.js`](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/src/store.js)
  - [L2](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/src/store.js#L2) 가져옴 → [`src/fsrs.js`](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/src/fsrs.js)
- [`src/store.js:26`](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/src/store.js#L26) · [`createReviewStore`](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/src/store.js#L26)
  - [L28](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/src/store.js#L28) 호출식 → [`pickStorage`](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/src/store.js#L11)
  - [L30](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/src/store.js#L30) 호출식 → [`load`](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/src/store.js#L33)
  - [L93](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/src/store.js#L93) 호출식 → [`sync`](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/src/store.js#L48)

같이 읽을 테스트

- [`test/store.test.js:3`](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/test/store.test.js#L3) → [`src/store.js`](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/src/store.js)
- [`test/fsrs.test.js:7`](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/test/fsrs.test.js#L7) → [`src/fsrs.js`](https://github.com/33modeling/memory-review-engine/blob/b112393b1bcc61421ef21b2eee71119602784358/src/fsrs.js)

[docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) · [AGENTS.md](./AGENTS.md)

표시한 버전에서 확인한 경로만 발췌했습니다. 실행 순서와 조건별 분기는 해당 줄에서 확인하세요.

</details>
<!-- code-structure:end -->

## 기존 랩에 붙이기

`dist/memory-review.js` 를 랩에 복사하고, 스크립트 한 줄과 카드 id 목록을 넘깁니다.

```html
<script src="memory-review.js"></script>
<script>
  const review = MemoryReview.attach('opic-words', cards.map((c) => c.id)); // 랩 이름, 카드 id 목록
  const today = review.due();              // 오늘 볼 카드 [{ id, state, due, ... }]
  review.grade(today[0].id, 'Good');       // 'Again' | 'Hard' | 'Good' | 'Easy' (또는 1~4)
  review.preview(id)[3].due;               // 평가별 다음 복습 시각(단추에 '10분', '2일' 표시용)
  review.stats();                          // { dueToday, new, review, averageRetention, retentionIn7Days, forecast }
</script>
```

- 기록은 `localStorage` 의 `memory-review:<랩 이름>` 한 곳에 둡니다. 랩마다 이름을 다르게 주세요.
- 카드 id 목록이 바뀌면 새 id 는 새 카드가 되고, 빠진 id 는 기록을 지우지 않고 숨깁니다.
- 번들러를 쓰는 랩은 `import { attach } from 'memory-review-engine/src/index.js'` 로도 됩니다.
- 설정: `attach(deck, ids, { schedulerOptions: { requestRetention: 0.9, learningSteps: ['1m', '10m'], maximumInterval: 36500 } })`

## 명령

```bash
npm test         # node --test (공개 기대값 비교 포함)
npm run build    # dist/memory-review.js(전역), dist/memory-review.mjs, 데모
npm run dev      # 빌드 후 http://localhost:4321 에서 데모
```

MIT
