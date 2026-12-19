# CLAUDE.md (hyobbange.github.io)

HFX Lab 공개 사이트. GitHub Pages(Jekyll)로 `main` 브랜치 루트를 그대로 배포한다. 도메인 연결 뒤 주소는 `hfx.kr`.
앱 코드·스토어 설정은 비공개 레포 `hyobbange/claude-apps`에 있다. 이 레포는 **공개**다.

## 먼저 읽기
- `docs/progress.md`: 진행 상황, 남은 단계(DNS 연결·링크 교체), DNS 진단 기록.

## 구조
| 경로 | 주소 | 내용 |
|---|---|---|
| `index.md` + `_data/apps.yml` | `/` | 소개 + 서비스 중인 앱 목록 (앱 목록은 `apps.yml`만 고친다) |
| `_policies/<문서>/<언어>/<시행일>.md` | `/<문서>/<언어>/<시행일>/` | 개인정보처리방침(`privacy`)·이용약관(`terms`)의 버전별 원문. 한 번 게시한 버전은 고치지 않는다 |
| `privacy/index.md`, `privacy/ko.md`, `privacy/ja.md`, `terms/…` | `/privacy/`, `/privacy/ko/`, `/privacy/ja/`, `/terms/`, `/terms/ko/` | 최신판. 같은 문서·언어에서 오늘(한국 시간) 적용 중인 버전을 보여 준다. 기본 주소는 영어. 그 언어판이 없는 문서는 메뉴가 영어판으로 연결 |
| `_layouts/policy.html`, `_includes/policy-view.html`, `_data/i18n.yml` | | 시행일·언어 전환·이전/예정 버전 안내·변경 이력(적용 기간 자동 계산), 화면 문구 (en·ko·ja) |
| `oddball.md`, `oddball/ko.md` | `/oddball/`, `/oddball/ko/` | Oddball(이상한 녀석 찾기, `claude-apps/monster-hunt`) 소개 (영·한) |
| `oddball/tips*.md` | `/oddball/tips/`, `/oddball/{ko,ja,es,pt}/tips/` | 가이드: 숨은그림찾기·다른그림찾기 요령 7가지 (영·한·일·스·포, 앱 언어와 같게). 게임 용어는 앱 l10n arb와 같게 |
| `oddball/moving-crowd*.md`, `assets/img/oddball/moving-crowd.mp4` | `/oddball/moving-crowd/`, `/oddball/{ko,ja,es,pt}/moving-crowd/` | 가이드: 움직이는 군중 속에서 찾는 요령 (영·한·일·스·포, 요령 글과 같은 언어). 영상은 스토어 미리보기(ko)에서 2~5.6초를 소리 없이 잘라 낸 것 |
| `oddball/swirl*.md` | `/oddball/swirl/`, `/oddball/{ko,ja,es,pt}/swirl/` | 가이드: 소용돌이 스테이지 공략 (영·한·일·스·포). 앱 스테이지 설정(팩마다 6·12·18·24·30번)·생성 로직으로 확인. 게임 용어는 앱 arb와 같게 |
| `oddball/choosing-a-game*.md` | `/oddball/choosing-a-game/`, `/oddball/{ko,ja,es,pt}/choosing-a-game/` | 가이드: 다른그림찾기 앱 고르는 기준 5가지 (영·한·일·스·포. 다른 게임 이름은 쓰지 않음. 열린 팩은 인터넷 없이 플레이 — 사용자 확인) |
| `oddball/observation-quiz*.md` | `/oddball/observation-quiz/`, `/oddball/{ko,ja,es,pt}/observation-quiz/` | 퀴즈: 같은 글자 속 다른 하나 찾기 5문제 (영·한·일·스·포. 문제 글자는 언어마다 다름, 정답은 `details`로 접음, 스타일 `.quiz-grid`) |
| `oddball/play-with-kids*.md` | `/oddball/play-with-kids/`, `/oddball/{ko,ja,es,pt}/play-with-kids/` | 가이드: 아이와 함께 하는 숨은그림찾기, 힌트 쓰는 순서 (영·한·일·스·포. 교육 효과 주장 없음, 연령 등급 숫자는 쓰지 않음. 시간 제한으로 실패 없음 — 사용자 확인) |
| `keyring-gacha.md` | `/keyring-gacha/` | 키링 가챠(`claude-apps/keyring-gacha`) 소개. 앱·스토어가 한국어만이라 한국어 페이지 하나 |
| `puzzle-club.md`, `puzzle-club/hangul-pieces.md`, `puzzle-club/rotated-pieces.md`, `puzzle-club/chosung-quiz.md`, `assets/img/puzzle-club/` | `/puzzle-club/`, `/puzzle-club/hangul-pieces/`, `/puzzle-club/rotated-pieces/`, `/puzzle-club/chosung-quiz/` | 퍼즐 클럽(`com.hfx.dropk`, 소스 `hyobbange/puzzle_club`, Unity) 소개와 가이드: 한글이 퍼즐 조각이 되는 방법, 돌려야 맞는 조각(`puzzle-club/rotated-pieces.md`, 흔들리는 조각은 바른 방향 — 사용자 확인), 초성 퀴즈 10문제(`puzzle-club/chosung-quiz.md`, 단어·뜻은 앱 스테이지 데이터, 뜻풀이는 표준국어대사전 또는 고려대 한국어대사전 중 하나 — 사용자 확인, 단어 수는 '200여 개'로 — 사용자 지정). 한국어만. 스크린샷은 Play 스토어 이미지, '무한' 조각 그림은 앱 이미지 MUHAN_1~3을 색칠해 만든 것 |
| `lotto-box.md` | `/lotto-box/` | 로또 상자(`com.hfx.randombox`) 소개. 한국어만 |
| `lotto-box/pension-720.md` | `/lotto-box/pension-720/` | 가이드: 연금복권 720+ 번호 구조·당첨 등수 (동행복권 공식 자료, 2026-11-15 확인) |
| `lotto-box/lotto-645-odds.md` | `/lotto-box/lotto-645-odds/` | 가이드: 로또 6/45 등수별 당첨 확률과 조건 (동행복권 로또6/45 소개, 2026-11-20 확인) |
| `lotto-box/lotto-tax.md` | `/lotto-box/lotto-tax/` | 가이드: 로또 당첨금 세금과 실수령액 (동행복권 당첨자 가이드, 2026-11-25 확인. 3억 초과분 33%는 사용자 확인) |
| `lotto-box/pension-720-after-tax.md` | `/lotto-box/pension-720-after-tax/` | 가이드: 연금복권 1등 실수령액·20년 총액·세트 (동행복권 연금복권720+ 소개·당첨자 가이드, 2026-12-01 확인. 2등·보너스 22%는 사용자 확인) |
| `lotto-box/auto-semi-manual.md` | `/lotto-box/auto-semi-manual/` | 가이드: 로또 자동·반자동·수동 차이 (동행복권 로또6/45 소개, 2026-12-04 확인. 용어는 '로또 용지' — 사용자 지정) |
| `lotto-box/claim-prize.md` | `/lotto-box/claim-prize/` | 가이드: 로또 당첨금 받는 법, 등수별 지급처·준비물·기한 (동행복권 당첨자 가이드, 2026-12-09 확인. 인터넷 3등 구분·뒷면 서명은 사용자 확인, 페이코 전자 지급은 쓰지 않음) |
| `lotto-box/pension-720-set.md` | `/lotto-box/pension-720-set/` | 가이드: 연금복권 세트 vs 낱장, 같은 5천 원의 등위별 확률 비교 (동행복권 연금복권720+ 소개 `/pt720/intro`, 2026-12-14 확인. 세트·낱장 비교는 공식 확률로 직접 계산) |
| `lotto-box/check-numbers.md` | `/lotto-box/check-numbers/` | 가이드: 로또 당첨번호 확인하는 법, 추첨 시각·회차별 조회·QR (동행복권 당첨자 가이드·로또6/45 소개, 2026-12-19 확인. 고객센터 번호는 쓰지 않음. 앱에 당첨 비교 기능 없음 — 사용자 확인) |
| `loto-box.md` | `/loto-box/` | ロトの箱(`com.hfx.lotobox`, 소스 `hyobbange/loto_box`) 소개. 앱·스토어가 일본어만이라 일본어 페이지 하나 |
| `loto-box/compare.md` | `/loto-box/compare/` | 가이드: 일본 숫자 선택식 복권 6종 비교 (宝くじ公式サイト 기준, 2026-11-16 확인. 공식 사이트가 작업 환경에서 봇 차단이라 공식 도메인 검색 + 계산으로 확인) |
| `loto-box/loto6-odds.md` | `/loto-box/loto6-odds/` | 가이드: ロト6 당첨 확률과 조건 (宝くじ公式サイト 기준, 2026-11-23 확인, 공식 도메인 검색 + 계산) |
| `loto-box/loto7-odds.md` | `/loto-box/loto7-odds/` | 가이드: ロト7 당첨 확률·조건·キャリーオーバー, 2025-02 상금 개정 (宝くじ公式サイト 기준, 2026-11-30 확인, 공식 도메인 검색 + 계산) |
| `loto-box/numbers-types.md` | `/loto-box/numbers-types/` | 가이드: ナンバーズ 스트레이트·박스·세트·미니 (宝くじ公式サイト 기준, 2026-12-07 확인, 공식 도메인 검색 + 계산) |
| `loto-box/bingo5-odds.md` | `/loto-box/bingo5-odds/` | 가이드: ビンゴ5 遊び方·ライン数別 当せん確率, 7ラインがない理由 (宝くじ公式サイト 기준, 2026-12-14 확인, 공식 도메인 검색 + 계산. マス 배치는 사용자 확인. 단위는 일본어 관례대로 '口') |
| `stock-honey.md`, `stock-honey/ko.md` | `/stock-honey/`, `/stock-honey/ko/` | 주식허니 계산기(`com.hbb.stockhoney`, 소스 `hyobbange/stockhoney`) 소개 (영·한) |
| `stock-honey/calculator.md`, `stock-honey/calculator-ko.md`, `_includes/stock-calc.html`, `assets/js/stock-calc.js`, `_data/stock_calc.yml` | `/stock-honey/calculator/`, `/stock-honey/ko/calculator/` | 웹 물타기·평단가·수익 계산기. 계산식은 앱 cubit과 같게 유지 (앱이 바뀌면 함께 고친다) |
| `stock-honey/averaging-down-vs-up*.md` | `/stock-honey/averaging-down-vs-up/`, `/stock-honey/ko/averaging-down-vs-up/` | 가이드: 물타기와 불타기 차이 (같은 보유 주식으로 비교, 영·한. 계산만, 투자 조언 없음) |
| `stock-honey/average-cost-methods*.md` | `/stock-honey/average-cost-methods/`, `/stock-honey/ko/average-cost-methods/` | 가이드: 증권사마다 평단가가 다른 이유, 이동평균법·선입선출법 (영·한. 증권사 이름·세금 방식은 단정하지 않음) |
| `stock-honey/crypto-average-price*.md` | `/stock-honey/crypto-average-price/`, `/stock-honey/ko/crypto-average-price/` | 가이드: 코인 평단가 계산하는 법, 소수 수량·금액으로 산 경우 (영·한. 거래소 이름·수수료율은 쓰지 않음, 앱에 금액 입력 칸이 없어 수량을 먼저 구하는 방법으로) |
| `stock-honey/split-buying*.md` | `/stock-honey/split-buying/`, `/stock-honey/ko/split-buying/` | 가이드: 분할 매수 평단가, 같은 수량씩 vs 같은 금액씩 (영·한. 계산만, 투자 조언 없음) |
| `stock-honey/target-sell-price*.md` | `/stock-honey/target-sell-price/`, `/stock-honey/ko/target-sell-price/` | 가이드: 목표 수익률로 매도가 구하기, 손실 뒤 본전 수익률 (영·한. 앱 수익 탭은 매도가→수익률이라 확인용으로 안내) |
| `stock-honey/fees-and-tax*.md` | `/stock-honey/fees-and-tax/`, `/stock-honey/ko/fees-and-tax/` | 가이드: 수수료·세금 떼고 실제 수익, 본전 매도가 (영·한. 2026년 증권거래세율은 기재부 보도자료 + 사용자 확인, 영어판은 한국 세율을 예시로만. 수수료율 0.015%는 가정) |
| `stock-honey/us-stocks-exchange-rate*.md` | `/stock-honey/us-stocks-exchange-rate/`, `/stock-honey/ko/us-stocks-exchange-rate/` | 가이드: 미국(외화) 주식 달러·원화 평단가와 환율 효과 (영·한. 앱에 환율 기능 없음, '가격 × 환율'로 넣는 방법. 증권사 환율 기준은 단정하지 않음, 세금은 다루지 않음) |
| `_includes/app-cta.html` | | 글 중간·끝의 앱 다운로드 상자 (`app`, `text`) |
| `levelbook.md`, `levelbook/ko.md` | `/levelbook/`, `/levelbook/ko/` | 야장 수첩, 레벨북(`loof.utils.levelbook`, 소스 `hyobbange/levelbook`) 소개 (영·한) |
| `levelbook/height-of-instrument*.md` | `/levelbook/height-of-instrument/`, `/levelbook/ko/height-of-instrument/` | 가이드: 기고식 야장 기입법 예제 (영·한) |
| `levelbook/rise-and-fall*.md` | `/levelbook/rise-and-fall/`, `/levelbook/ko/rise-and-fall/` | 가이드: 승강식 야장 기입법 (기고식 가이드와 같은 예제, 영·한. 열 이름 한국어 승/강, 영어 Rise/Fall — 사용자 지정) |
| `levelbook/field-book-methods*.md` | `/levelbook/field-book-methods/`, `/levelbook/ko/field-book-methods/` | 가이드: 야장 기입법 종류 기고식·승강식·고차식 비교 (같은 예제, 영·한. 영어는 고차식을 backsight/foresight only로) |
| `levelbook/closure-error*.md` | `/levelbook/closure-error/`, `/levelbook/ko/closure-error/` | 가이드: 레벨 측량 폐합 오차와 거리 비례 조정 (영·한. 허용 오차 K는 규정마다 달라 계산 예시로만) |
| `levelbook/there-and-back*.md` | `/levelbook/there-and-back/`, `/levelbook/ko/there-and-back/` | 가이드: 왕복 수준측량 야장과 왕복차·평균 표고 (영·한. 허용 왕복차 K는 계산 예시로만) |
| `levelbook/profile-leveling*.md` | `/levelbook/profile-leveling/`, `/levelbook/ko/profile-leveling/` | 가이드: 종단측량 야장과 계획고·절성토 높이 (영·한. 측점 20m·No.2+10 표기는 현장마다 다를 수 있다고 명시) |
| `levelbook/cross-section*.md` | `/levelbook/cross-section/`, `/levelbook/ko/cross-section/` | 가이드: 횡단측량 야장과 횡단면 (종단측량 글의 No.2에서 이어지는 예제, 영·한. 좌5·우10 표기는 현장마다 다를 수 있다고 명시) |
| `levelbook/practice*.md` | `/levelbook/practice/`, `/levelbook/ko/practice/` | 연습 문제: 기고식·승강식·폐합 오차 3문제와 풀이 (영·한, 풀이는 `details.answer`로 접음. 한국어판 FAQ에 큐넷 측량기능사 공개문제 안내 — 공개문제 있음은 사용자 확인) |
| `levelbook/calculator*.md`, `_includes/levelbook-calc.html`, `assets/js/levelbook-calc.js` | `/levelbook/calculator/`, `/levelbook/ko/calculator/` | 웹 기고식 야장 계산기. 줄 상태·계산·검산은 앱 `lib/page/sheet/cubit/sheet_cubit.dart`와 같게, 소수는 정확 계산(BigInt). 앱이 바뀌면 함께 고친다 |
| `_includes/store-links.html` | | `apps.yml`의 스토어 주소로 버튼 (비어 있으면 숨김) |
| `404.md` | 없는 주소 | 안내 |
| `app-ads.txt` | `/app-ads.txt` | AdMob 판매자 인증 (게시자 `pub-3395308029736797`) |
| `CNAME` | | 커스텀 도메인. Settings → Pages에서 도메인을 넣으면 GitHub가 `main`에 직접 커밋한다. 지우지 않는다 |
| `_layouts/default.html`, `assets/style.css` | | 공통 틀·스타일 (밝은/어두운 모드, 언어별 메뉴) |
| `assets/img/favicon.svg`, `assets/img/favicon-32.png`, `favicon.ico`, `apple-touch-icon.png`, `assets/img/og-default.png` | | 사이트 아이콘(흰 바탕 + 검정 HFX 글자, 2026-11-05 사용자 선택)·iPhone 홈 화면 아이콘·링크 미리보기 기본 그림. 글자 모양은 사용자가 준 HFX.svg 경로 |
| `assets/img/<앱>/` | | 앱 아이콘·스크린샷 (스토어 원본을 줄인 것) |

## 약관·방침 바꾸는 법
- 새 버전 = 새 파일 `_policies/<문서>/<언어>/<새 시행일>.md` (front matter `doc`, `lang`, `version: "YYYY-MM-DD"`, `title`, 바뀐 점 `changes`). 이전 파일은 고치지 않는다. 본문 마지막 조항에 이전 버전 링크를 단다 (기존 문서들의 방식). 최신판·이력·적용 기간은 자동.
- 시행일을 미래로 두면 "예정" 버전이 된다: 최신판에 "새 버전이 ○일부터 적용돼요 · 미리 보기"가 뜨고, 시행일(한국 시간 0시)이 되면 페이지 스크립트가 새 버전으로 바꿔 보여 준다. 시행일이 지난 뒤 아무 커밋이나 푸시하면 HTML 자체도 새 버전 기준으로 다시 만들어진다 (스크립트가 꺼진 브라우저·검색 엔진용). 예정 버전이 여러 개여도 시행일마다 차례로 바뀐다.
- 이용약관 제3조: 시행 7일 전 게시, 불리하거나 중대한 변경은 30일 전 게시 + 제23조 방법으로 통지. 방침도 같은 기준으로 미리 올린다. 시행일은 사용자가 정한다.
- 언어 추가 = `_data/i18n.yml`에 언어 덩어리 + 버전 파일 + 최신판 페이지(`<문서>/<언어>.md`, permalink `/<문서>/<언어>/`).
- 방침을 고칠 때는 `docs/progress.md`의 "다음 개인정보처리방침 개정 때 함께 반영할 것" 목록을 먼저 보고 같이 넣는다.
- 언어별 문서는 서로 번역본이 아닐 수 있다 (한글 방침은 2024년부터 따로 관리됨). 기준은 영문판, 내용이 바뀌면 언어마다 버전을 따로 낸다.

## 규칙
- **공개 레포다.** 사이트에 실제로 보일 내용만 넣는다. 심사 연락처(전화번호), 광고·결제 계정 ID, 토큰, `claude-apps`의 내부 문서는 넣지 않는다.
- 배포는 "Deploy from a branch"(`main` / root)로 GitHub가 푸시마다 자동으로 한다. 워크플로 파일은 만들지 않는다. `claude-apps`의 "Actions는 요청할 때만" 규칙과 달리, 이 레포에서는 푸시 = 배포가 정상이다. 그래서 `main`에는 확인한 것만 올린다.
- 내부 링크·이미지는 `{{ '/경로' | relative_url }}`로 쓴다.
- 새 앱 페이지: `<앱>.md`(permalink `/<앱>/`) + `assets/img/<앱>/` + `_data/apps.yml`에 항목 추가(`page` 채우기). front matter에 `app: <apps.yml id>`(아이폰 App Store 배너)와, 언어판이 있으면 `alternates: { en: …, ko: … }`(검색 엔진용 언어판 연결)를 넣는다. 문구는 `claude-apps/<앱 폴더>/store/` 등록정보를 바탕으로 맞춘다.
- 작업 브랜치는 최신 `main`에서 만든다 (GitHub가 `main`에 넣은 `CNAME` 커밋을 빠뜨리지 않게).
- 가이드 글: 사용자가 Claude Docs 초안으로 검토한 뒤 올린다. 숫자는 공식 출처를 열어 확인하고 글에 출처 링크, front matter에 `last_modified_at`.
- 검색: `jekyll-sitemap`이 `/sitemap.xml`·`/robots.txt`를 만든다. 페이지마다 `title`·`description`을 검색 결과에 보일 문장으로 쓴다.
- 로컬 확인: `jekyll build`(github-pages gem) 후 `_site/`를 열어 본다. `_site/`는 커밋하지 않는다.
- 커밋 메시지는 `site: <내용>` 형식.
