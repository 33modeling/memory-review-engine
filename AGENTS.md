<!-- repo-navigation:begin -->
# memory-review-engine 작업 지침

암기 랩들이 함께 쓰는 간격 반복 복습 엔진입니다. FSRS-6 공식(안정도·난이도·떠올릴 확률, 평가 4단계, 목표 유지율)을 의존성 없이 구현했습니다.

먼저 `README.md`를 읽는다. 더 필요하면 `docs/ARCHITECTURE.md`(설계와 모듈 연결), `docs/code-atlas.md`(데이터 흐름과 바꿀 때 영향받는 곳)를 본다. 고칠 파일이 있는 폴더에 `AGENTS.md`가 따로 있으면 그 규칙을 먼저 따른다.

## 명령

저장소 맨 위 폴더에서 실행한다.

```bash
npm test       # node --test test/*.test.js
npm run build  # node scripts/build.mjs
```

서버를 띄우는 명령(`npm run dev`)은 사용자가 시켰을 때만 쓴다.

## 고치는 곳

- `src/index.js`: 화면과 스타일
- `scripts/build.mjs`: 결과 파일을 만드는 스크립트
- `src/store.js`: 상태·저장
- `demo/app.js`: 시작 파일
- `demo/index.html`: 화면과 스타일
- `demo/styles.css`: 화면과 스타일
- `src/fsrs.js`: 주요 함수 `stepMemory`, `forgettingCurve`, `nextShortTermStability`
- `test/`: 검사. 동작을 바꾸면 그 동작을 확인하는 검사도 함께 고친다.
- `dist/`는 `npm run build`가 만들고 저장소에도 들어 있다. 직접 고치지 말고 다시 만들어 원본과 함께 커밋한다.

## 일하는 규칙

- 질문에는 답만 한다. 고치라는 말이 있을 때 고치고, 시킨 범위만 바꾼다.
- 시작할 때 `git status --short`를 본다. 내가 바꾸지 않은 변경은 그대로 두고, 내 파일만 골라 커밋한다.
- 파일 이름, 명령, 숫자는 기억이 아니라 파일을 열어 확인하고 쓴다. 확인하지 못한 것은 확인하지 못했다고 적는다.
- 비밀번호, 토큰, 개인 자료는 커밋과 출력에 넣지 않는다. 커밋 문구와 파일에 AI 도구 이름이나 서명을 넣지 않는다.

## 끝내는 기준

1. 바꾼 뒤 `npm test`, `npm run build` 중 바꾼 부분에 해당하는 것을 실행했고 모두 통과했다. 실패하면 출력 그대로 보고하고 원인을 고친다.
2. 화면을 바꿨으면 폭 390px과 1280px에서 글자 넘침, 가로 스크롤, 콘솔 오류가 없는지 봤다.
3. 커밋하고 push한 뒤 `git ls-remote origin HEAD`가 내 커밋과 같은지 확인했다.
4. 보고에 바뀐 점, 실행한 명령과 결과, 하지 못한 확인을 적었다.
<!-- repo-navigation:end -->

<!-- guide-maintenance:begin -->
## 작업 지침을 갱신할 때

- 화면과 동작을 연결하는 지점을 확인한다. 대표 항목을 열고 원래 목록으로 돌아왔을 때 선택 상태와 뒤로 가기가 의도한 대로 동작하는지 검사한다. (`demo/index.html`, `src/index.js`, `test/dist.test.js`)
- `package.json`을 바꾸면 `npm test`의 실행 조건과 통과 기준을 확인한다. 원본과 생성물의 위치, 검증 명령, 배포 절차가 달라지면 이 문서도 고친다.
- 디자인 시안을 적용할 때는 해당 `DESIGN.md`를 참고하고 시안 이름, 적용 화면, 휴대폰과 태블릿에서 확인할 동작을 여기에 적는다.
- 새 저장소를 만들면 그 코드와 설정을 조사해 첫 커밋에 루트 `AGENTS.md`를 포함한다. 목적, 편집 원본과 생성물, 검증한 명령과 통과 기준, 해당하는 배포 절차를 적고 첫 푸시 후 원격 파일을 확인한다.
<!-- guide-maintenance:end -->

<!-- local-model:begin -->
## 로컬 모델에 맡겨 볼 일

새 PC에서 Muse Glimmer 30B나 Qwen4-35B-A3B 같은 로컬 모델로 작업할 때 이 목록에서 고른다. 두 모델은 글과 이미지를 읽고 글만 쓴다. 이 저장소에서 돌려 본 기록은 아직 없으니(2026-12-29) 한 번에 한 가지만 맡기고, 위 규칙과 검사로 결과를 확인한다.

- `src/fsrs.js`의 `learningStepMinutes`에서 단계가 하나이거나 없을 때 평가별 다음 시각을 `test/fsrs.test.js`에 시험으로 추가
- `src/store.js`의 저장 내용이 깨졌거나 카드 목록이 바뀐 경우의 처리 버그 찾기와 `test/store.test.js` 보강
- `README.md`의 `attach` 설정 이름을 `src/fsrs.js`의 `DEFAULT_OPTIONS`와 대조해 빠지거나 다른 설명 고치기
- 데모 화면 캡처를 읽고 다음 복습 시각과 7일 예보가 겹치거나 잘린 곳을 찾아 `demo/styles.css` 수정

로컬 모델만으로 안 되는 일:

- 실제 브라우저에서 저장 차단·여러 탭 동작 확인
- FSRS-6 공식과 기대값의 원문 확인
- 오래 쓴 복습 기록으로 하는 기억 효과 측정
<!-- local-model:end -->
