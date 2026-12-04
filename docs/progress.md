# 진행 상황

계획은 `claude-apps` 세션 "hfx.kr을 GitHub Pages로 이전"(2026-11-05)에서 정했다. [직접] = 사용자, [Claude] = Claude.

## 목표 (사용자 2026-11-05)
1. `hfx.kr`(과 모든 하위 경로)로 접속하면 이 사이트가 보인다.
2. 메일은 지금처럼 Daum으로 받는다 (MX 유지).
3. 개인정보처리방침·이용약관을 언어별로 관리하고, 바뀌면 이전 버전을 링크로 볼 수 있다. 기본 주소(`/privacy/`, `/terms/`)는 최신 영문판.
4. 첫 화면은 간단한 소개 + 서비스 중인 앱 목록.

## 완료
- 2026-11-05 · 1·2단계: 뼈대, 첫 화면, Oddball 소개(영·한), `app-ads.txt`, Pages 설정·확인(사용자)
- 2026-11-05 · 목표 3: 버전 구조(`_policies/`), 예정 버전(시행일 전 게시·당일 자동 전환)
  - 사용자가 정리한 원본 목록(2026-11-05)을 그대로 옮김 (문단·목록 모양만 사이트에 맞춤, 원문과 글자 대조함)

  | 문서 | 버전 | 원본 |
  |---|---|---|
  | 방침 영어 | 2025-07-03 (v1), **2026-10-27 (v2, 기준판)** | `sites.google.com/view/hfx-lab-pp-global-20250703`, `…/hfx-privacy-policy/english` |
  | 방침 한글 | 2024-03-28, 2025-04-13, 2026-10-27 (v1~v3) | `…/hfx-lab-pp-ko-20240328`, `…/hfx-lab-pp-ko-20250413`, `…/hfx-privacy-policy-ko` (= `…/hfx-privacy-policy/korean`) |
  | 방침 일어 | 2025-04-20 (v1) | `…/hfx-lab-pp-ja-20250420` |
  | 약관 영어 | 2026-08-26 (v1) | `…/hfx-lab-tu-global-20260826` |
  | 약관 한글 | 2026-06-30 (v1) | `…/hfx-lab-tu-ko-20260630` |

  - 새 버전 (시행 **2026-11-13**, 2026-11-05 게시 = 8일 전, Claude 작성 · 사용자 검토 필요):
    - 방침 한글 v4: 영문 v2에 맞춤. v3의 이용목적 뒤바뀜 바로잡음(Firebase → 앱 사용 통계 분석·광고 성과 측정, RevenueCat → 구매 여부 확인), 처리 항목·Apple Game Center·Google Play 게임·정보주체 권리·아동(만 14세) 추가
    - 방침 일어 v2: 영문 v2에 맞춤 (Firebase·구매 확인·게임 서비스·권리·아동·외국 이전). 일본어 원어민 검토 권장
    - 약관 영·한 v2: 제3조②가 없는 통지 조항(한글 "제27조 제1항", 영어 "Article 22")을 가리키던 것을 바로잡고 제23조(이용자에 대한 통지: 앱 안 공지·팝업·hfx.kr 게시) 추가
- 2026-11-05 · 3단계 1~4: 도메인 인증 TXT, 가비아 DNS(A 4개·www CNAME·MX 유지), Custom domain 저장(`CNAME` 파일은 GitHub가 main에 커밋). Claude 확인: DNS 정상, `https://hfx.kr/`·`/privacy/`·`/privacy/ko/`·`/terms/`·`/app-ads.txt`(161줄)가 새 사이트로 응답. 인증서 발급·Enforce HTTPS(사용자) 뒤 다시 확인: `hfx.kr` Let's Encrypt 인증서(2027-02-03 만료, GitHub가 자동 갱신), 모든 페이지 200·없는 주소 404, MX 그대로
- 2026-11-05 · `app-ads.txt`: 사용자가 준 현재 파일 161줄로 교체 (AdMob + 미디에이션 판매자)
- 2026-11-06 · App Store 버튼: Oddball(`id6818129344`)·키링 가챠(`id6824445587`) iOS 출시 확인, `_data/apps.yml`에 넣음 (첫 화면 카드·앱 소개 페이지)

- 2026-11-15 · 앱 페이지 3개: 로또 상자(`/lotto-box/`, 한국어), 주식허니 계산기(`/stock-honey/`, 영·한), 야장 수첩(`/levelbook/`, 영·한). 스토어 문구·스크린샷 바탕. 검색 기초: `jekyll-sitemap`(sitemap.xml·robots.txt), 언어판 연결(hreflang), 정식 주소(canonical), 아이폰 App Store 배너(apple-itunes-app)

## 다음 개인정보처리방침 개정 때 함께 반영할 것

방침을 새 버전으로 낼 때 이 목록을 먼저 보고 같이 넣는다. 넣은 항목은 체크하고 어느 버전에 넣었는지 적는다.

- [x] (2026-12-03판에 넣음) 아동의 개인정보 조항 문구를 분명하게 (사용자 2026-11-25). "알면서 수집하지 않습니다"가 모호함 → 나이를 묻지 않는다는 점과 알게 되면 삭제한다는 점을 넣는다. 한·영·일 모두.
  - 한: HFX Lab의 서비스는 만 14세 미만 아동을 대상으로 하지 않습니다. HFX Lab은 이용자의 나이를 묻거나 확인하지 않으며, 만 14세 미만 아동의 개인정보가 처리된 사실을 알게 되면 지체 없이 삭제합니다.
  - 영: Our services are not intended for children under the age of 13, or the minimum age required by applicable law. We do not ask for or verify users' ages, and if we learn that we have processed personal data of such a child, we will delete it without delay.
  - 일: 当社のサービスは、13歳未満（または適用法令が定める年齢未満）の子どもを対象としていません。当社はユーザーの年齢を尋ねたり確認したりせず、そのような子どもの個人情報を取り扱ったことが分かった場合は、速やかに削除します。

## 3단계: 도메인 연결 (목표 1·2) — 완료 (2026-11-05)
순서대로 한다. 1~2는 지금 해도 사이트에 영향 없음.

1. [직접] **도메인 소유 인증** — GitHub 오른쪽 위 프로필 › Settings › Pages › "Add a domain" › `hfx.kr` 입력. 나오는 TXT 레코드(이름 `_github-pages-challenge-hyobbange`, 값은 화면에 나오는 문자열)를 가비아 DNS에 추가하고 Verify. 남이 내 도메인을 GitHub에 걸지 못하게 막는다
2. [직접·결정] 티스토리를 `blog.hfx.kr`로 옮기려면: 가비아에 `blog` CNAME `host.tistory.io.` 추가 → 티스토리 관리 › 블로그 › 개인 도메인을 `blog.hfx.kr`로
3. [직접] **가비아 DNS 변경** (바꾸기 전 화면 캡처를 보여 주면 한 줄씩 확인). 가비아 › My가비아 › 도메인 › `hfx.kr` 관리 › DNS 관리 › 레코드 수정

   | 타입 | 호스트 | 값 | 할 일 |
   |---|---|---|---|
   | CNAME | `@` | `host.tistory.io` | **삭제** |
   | A | `@` | `185.199.108.153` | 추가 |
   | A | `@` | `185.199.109.153` | 추가 |
   | A | `@` | `185.199.110.153` | 추가 |
   | A | `@` | `185.199.111.153` | 추가 |
   | CNAME | `www` | `host.tistory.io` → `hyobbange.github.io.` | 값 변경 |
   | MX | `@` | `aspmx.daum.net` (10), `alt.aspmx.daum.net` (20) | **그대로 (목표 2)** |
   | TXT | `_github-pages-challenge-hyobbange` | 1번에서 넣은 값 | 그대로 |

4. [직접] 레포 Settings › Pages › Custom domain에 `hfx.kr` 입력 › Save. GitHub가 `main`에 `CNAME` 파일을 커밋하고 DNS를 검사한다. 이때부터 `hyobbange.github.io/<경로>`는 `hfx.kr/<경로>`로 넘어간다 (목표 1)
5. [직접] 인증서가 나오면(몇 분~하루) 같은 화면에서 **Enforce HTTPS** 체크
6. [Claude] `hfx.kr`, `www.hfx.kr`, `/privacy/`, `/terms/`, `/app-ads.txt` 접속과 MX 유지 확인

DNS 변경이 퍼지는 동안(보통 몇 분~몇 시간) 일부 사람에게는 티스토리가 잠깐 더 보일 수 있다. 메일은 MX를 건드리지 않으므로 끊기지 않는다. 오히려 `@` CNAME이 없어져 MX와의 충돌(아래 진단 2)이 사라진다.

## 4단계: 링크 바꾸기 (`claude-apps` 레포에서, 3단계 뒤)
- [Claude] `shared/store/account.json`(지원·마케팅 URL), 앱별 방침·약관 링크(`monster-hunt/store/app-store/listing.json`, 키링 가챠, 앱 안 설정 화면)를 `https://hfx.kr/privacy/`·`/terms/`(언어판은 `/ko/`·`/ja/`)로 바꾸고 스토어 동기화 스크립트로 반영
- [직접] Play Console › 앱 콘텐츠의 개인정보처리방침 URL (API 없음)
- [직접] AdMob에서 app-ads.txt 다시 확인 (스토어 웹사이트가 바뀐 뒤 하루 정도)
- [직접] Google Sites 방침 맨 위에 "hfx.kr/privacy로 옮겼습니다" 링크. 사이트는 지우지 않음

## DNS 진단 (2026-11-05, 가비아)
| 이름 | 레코드 | 값 | 뜻 |
|---|---|---|---|
| `hfx.kr` | CNAME | `host.tistory.io` | 티스토리 블로그 |
| `www.hfx.kr` | CNAME | `host.tistory.io` | 위와 같음 |
| `hfx.kr` | MX | `10 aspmx.daum.net`, `20 alt.aspmx.daum.net` | Daum 메일 |
| `hfx.kr` | TXT(SPF), `_dmarc` | 없음 | 메일 발신 인증 없음 (선택 과제) |

1. 메일(MX)은 사이트와 따로라 그대로 두면 영향 없음.
2. 지금은 `hfx.kr` 자체에 CNAME이 있어 MX와 충돌(규칙 위반). A 레코드로 바꾸면 해소된다.

## 5단계: 검색 유입 (주식허니·로또 상자·야장 수첩, 2026-11-15 시작)
- [x] [직접] Google Search Console에 `hfx.kr` 등록 (도메인 속성, 가비아 TXT `google-site-verification`, 2026-11-15 확인)
- [ ] [직접] 머지 뒤 Search Console › Sitemaps에 `https://hfx.kr/sitemap.xml` 제출
- [x] [Claude] 주식허니: 웹 물타기·평단가 계산기 `/stock-honey/calculator/`·`/stock-honey/ko/calculator/` (2026-11-15). 계산식은 `hyobbange/stockhoney`의 cubit(avg·avg_list·profit)과 같게 `assets/js/stock-calc.js`로 옮김, 앱 스크린샷 숫자와 대조함. 공식·예시·FAQ를 함께 써서 첫 가이드 글 역할. 웹 전용: 평단가 간격을 비우면 자동(1·2·5 단위)
- [x] [Claude] 야장 수첩 가이드 1: 기고식 야장 기입법 계산 방법과 예제 `/levelbook/ko/height-of-instrument/`·`/levelbook/height-of-instrument/` (2026-11-15). 예제는 앱 스크린샷 야장과 같은 숫자
- [x] [Claude] 야장 수첩 웹 계산기 `/levelbook/ko/calculator/`·`/levelbook/calculator/` (2026-11-15). 앱 sheet_cubit 규칙(줄 상태별 입력 칸, 아래 줄 다시 계산, 줄 자동 추가, 검산)을 그대로 옮기고 정확한 소수 계산. 앱 스크린샷 예제와 같은 값·표시. 저장·CSV는 앱으로 넘김
- [x] [Claude] 로또 상자 가이드 1: 연금복권 720+ 번호 구조와 당첨 등수·확률 `/lotto-box/pension-720/` (2026-11-15, 사용자 검토 후 게시). 출처 동행복권 pt720·lt645 소개
- [x] [Claude] Oddball 가이드 1: 숨은그림찾기·다른그림찾기 잘하는 요령 7가지 (2026-11-15, 한국어 Docs 초안 검토 후 게시 + 영·일·스·포 번역). 게임 설명은 monster-hunt 코드·설정·arb로 확인. 일본어판 스크린샷은 영어판(일본어 스토어 스크린샷 없음)
- [ ] [Claude] 다음 가이드 후보: 승강식 야장 기입법 예제, 레벨 측량 오차·폐합 조정, 로또 상자(연금복권 720+ 구조·로또 번호 고르는 법), 주식허니(물타기 vs 불타기, 코인 평단가)
- [x] Search Console 매일 분석 (2026-11-15 설정): 데이터는 `claude-apps`의 `site-search-report.yml`(수동 실행 워크플로, 서비스 계정 읽기 권한)이 `site/search-data` 브랜치에 모은다. 예약 작업 "hfx.kr Search Console 매일 분석"이 2026-11-18부터 매일 08:47(한국 시간)에 실행 → 분석 → 글감이 있으면 초안 + 알림. 게시는 사용자 검토 후
- [x] 정기 초안 (2026-11-16 기준): 월·수·금 2편(짝 A 야장 수첩+주식허니 / 짝 B 로또 상자+Oddball 번갈아), 월요일에는 ロトの箱(일본 복권 번호 앱 `com.hfx.lotobox`, 일본어 페이지) 1편을 더해 3편. 주제 목록은 Claude Docs "hfx.kr 가이드 글감 목록"
- [x] ロトの箱 앱 소개(`/loto-box/`, 일본어)·`apps.yml` 항목 + 가이드 1: 일본 숫자 선택식 복권 6종 비교(`/loto-box/compare/`) 게시 (2026-11-16, 한국어 Docs 초안 검토 후 일본어로). 宝くじ公式サイト·みずほ銀行은 작업 환경에서 봇 차단(403)이라 공식 도메인 검색 + 직접 계산으로 확인
- [x] 첫 매일 분석(11-18): 수집 성공, 데이터 0행(사이트가 새로움). 짝 A 초안 2편 → 검토 후 게시(같은 날): 승강식 야장 기입법(영·한), 물타기와 불타기 차이(영·한). 관련 페이지(앱 소개·기고식 가이드·계산기)에서 서로 링크
- [x] 11-20 짝 B 초안 2편 → 검토 후 게시(같은 날): 로또 6/45 등수별 당첨 확률(한), 움직이는 군중 속 찾기(영·한, 스토어 미리보기 영상 짧은 장면). 앱이 7팩·210스테이지가 됐지만 이미 올린 Oddball 요령 글의 "6팩·180"은 고치지 않기로 함(사용자 결정)
- [x] 11-23(월) 초안 3편 → 검토 후 게시: 야장 기입법 종류(영·한), 증권사마다 평단가가 다른 이유(영·한), ロト6 당첨 확률(일). 11-21부터 GitHub MCP 대신 `gh api`로 수집 워크플로 실행
- [x] 11-25(수) 짝 B 초안 2편 → 검토 후 게시: 로또 당첨금 세금과 실수령액(한), 소용돌이 스테이지 공략(영·한·일·스·포)
- [x] 11-27(금) 짝 A 초안 2편 → 검토 후 게시: 레벨 측량 폐합 오차와 조정 방법(영·한), 코인 평단가 계산하는 법(영·한). 앱 소개·관련 가이드·계산기 FAQ에서 서로 링크. GitHub Actions 결제 문제로 11-27 수집이 실패해 이전 데이터로 진행(사용자: 다음 달 해결)
- [x] 11-30(월) 짝 B + ロトの箱 초안 3편 → 검토 후 게시(12-01): 연금복권 1등 실수령액(한), 다른그림찾기 앱 고르는 기준(영·한·일·스·포), ロト7 당첨 확률과 이월(일). 11-27~12-01 수집은 GitHub Actions 결제 문제로 계속 실패(작업 시작 전 실패)
- [x] 12-02(수) 짝 A 초안 2편 → 검토 후 게시(같은 날): 왕복 수준측량 야장 쓰는 법(영·한), 분할 매수 평단가 계산(영·한). 12-02 수집부터 결제 문제 풀려 다시 성공
- [x] 12-04(금) 짝 B + 퍼즐 클럽 초안 3편 → 검토 후 게시(같은 날): 로또 자동·반자동·수동 차이(한), 관찰력 퀴즈(영·한·일·스·포, 언어마다 다른 글자), 한글이 퍼즐 조각이 되는 방법(한) + 퍼즐 클럽 소개 페이지·`apps.yml` 항목(사용자가 12-03에 금요일 퍼즐 클럽 추가 요청)
- [x] 개인정보처리방침 2026-12-02판(영·한·일, 예정 버전): 키링 가챠 선물 코드 — 익명 ID·선물 기록(Firestore 서울, 30일 지나면 TTL 자동 삭제), 처리 위탁·국외 이전(한), 삭제 요청은 선물 코드로. 시행 7일 전 게시 기준으로 2026-11-25에 `main`에 올려야 함
- [x] 개인정보처리방침 2026-12-03판(영·한·일, 예정): 선물 기능 이름을 "친구에게 보내기"(영 Send to a Friend, 일 「友だちに贈る」 — 앱 번역이 나오면 맞출 것)로, 코드 이름은 "키링/인형 보내기 코드"(사용자 2026-11-26, 영 keyring/doll send code, 일 「キーホルダー/ぬいぐるみを送るコード」), 앱이 없는 기기의 받기 안내 페이지(Firebase Hosting) 접속 정보, 아동 조항. 예정 버전이 여러 개여도 시행일마다 바뀌도록 `_layouts/policy.html`을 고침. 시행 7일 전 기준으로 2026-11-26에 `main`에 올려야 함
- [x] 매일 분석 규칙 보강 (2026-11-18, Search Console 도움말 검토): 게재순위는 노출된 검색의 최상위 자리 평균 → 노출 많은 검색어 우선, 7일 vs 이전 7일 변화 알림, 언어판 주소 확인
- [ ] 첫 매일 분석(11-18) 결과 확인. 예약 작업에 GitHub·Claude Docs 커넥터가 없으면 claude.ai 예약 작업 화면에서 붙이기
