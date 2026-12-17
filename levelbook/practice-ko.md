---
title: 레벨 야장 계산 연습 문제 3개와 풀이 - 기고식·승강식·폐합 오차
permalink: /levelbook/ko/practice/
lang: ko
app: levelbook
last_modified_at: 2026-12-17
alternates: { en: /levelbook/practice/, ko: /levelbook/ko/practice/ }
description: 기고식 야장 채우기, 승강식 야장 채우기, 폐합 오차 나누기 연습 문제 3개와 풀이예요. 빈칸을 직접 채운 뒤 검산까지 맞춰 볼 수 있어요.
image: /assets/img/levelbook/icon.png
---

# 레벨 야장 계산 연습 문제

레벨 야장은 **후시(BS)를 더해 기계고를 구하고, 전시(FS)를 빼서 지반고를 구하는 것**만 익히면 대부분 풀 수 있어요. 검산은 "후시 합 − 전시 합 = 마지막 지반고 − 처음 지반고" 하나로 끝나요. 아래 문제 3개를 먼저 직접 풀어 보고, 풀이와 맞춰 보세요. 단위는 모두 m예요.

<p class="formula">기계고(IH) = 지반고 + 후시(BS)<br>지반고(GH) = 기계고 − 전시(FS)</p>

## 문제 1. 기고식 야장 채우기

BM.1의 지반고는 20.000m예요. 빈칸(기계고·지반고)을 채우세요.

<div class="table-scroll">
<table class="fieldbook">
<thead><tr><th>측점</th><th>BS</th><th>TP</th><th>IP</th><th>IH</th><th>GH</th></tr></thead>
<tbody>
<tr><td>BM.1</td><td>1.425</td><td></td><td></td><td>?</td><td>20.000</td></tr>
<tr><td>No.1</td><td></td><td></td><td>1.210</td><td></td><td>?</td></tr>
<tr><td>TP.1</td><td>1.562</td><td>0.873</td><td></td><td>?</td><td>?</td></tr>
<tr><td>No.2</td><td></td><td></td><td>2.105</td><td></td><td>?</td></tr>
<tr><td>No.3</td><td></td><td></td><td>0.948</td><td></td><td>?</td></tr>
<tr><td>TP.2</td><td>0.986</td><td>2.014</td><td></td><td>?</td><td>?</td></tr>
<tr><td>BM.2</td><td></td><td>1.347</td><td></td><td></td><td>?</td></tr>
</tbody>
</table>
</div>

<details class="answer" markdown="1">
<summary>풀이 보기</summary>

| 측점 | IH | GH | 계산 |
|---|---|---|---|
| BM.1 | 21.425 | 20.000 | 20.000 + 1.425 |
| No.1 | | 20.215 | 21.425 − 1.210 |
| TP.1 | 22.114 | 20.552 | 21.425 − 0.873, 그 뒤 + 1.562 |
| No.2 | | 20.009 | 22.114 − 2.105 |
| No.3 | | 21.166 | 22.114 − 0.948 |
| TP.2 | 21.086 | 20.100 | 22.114 − 2.014, 그 뒤 + 0.986 |
| BM.2 | | 19.739 | 21.086 − 1.347 |

- **검산:** 후시 합 3.973 − 이기점 전시 합 4.234 = −0.261, 마지막 지반고 19.739 − 처음 20.000 = −0.261. 같으니 맞아요.
- 중간점(IP)은 검산 합계에 넣지 않아요. 흔히 틀리는 곳이에요.

</details>

설명: [기고식 야장 기입법]({{ '/levelbook/ko/height-of-instrument/' | relative_url }})

## 문제 2. 승강식 야장 채우기

A의 지반고는 35.000m예요. 같은 기계 위치에서 앞 읽은 값 − 다음 읽은 값이 +면 승, −면 강이에요.

<div class="table-scroll">
<table class="fieldbook">
<thead><tr><th>측점</th><th>BS</th><th>IP</th><th>TP</th><th>승</th><th>강</th><th>GH</th></tr></thead>
<tbody>
<tr><td>A</td><td>1.832</td><td></td><td></td><td></td><td></td><td>35.000</td></tr>
<tr><td>1</td><td></td><td>1.104</td><td></td><td>?</td><td>?</td><td>?</td></tr>
<tr><td>2</td><td></td><td>2.317</td><td></td><td>?</td><td>?</td><td>?</td></tr>
<tr><td>TP</td><td>0.744</td><td></td><td>1.950</td><td>?</td><td>?</td><td>?</td></tr>
<tr><td>3</td><td></td><td>1.523</td><td></td><td>?</td><td>?</td><td>?</td></tr>
<tr><td>B</td><td></td><td></td><td>0.618</td><td>?</td><td>?</td><td>?</td></tr>
</tbody>
</table>
</div>

<details class="answer" markdown="1">
<summary>풀이 보기</summary>

| 측점 | 승 | 강 | GH |
|---|---|---|---|
| 1 | 0.728 | | 35.728 |
| 2 | | 1.213 | 34.515 |
| TP | 0.367 | | 34.882 |
| 3 | | 0.779 | 34.103 |
| B | 0.905 | | 35.008 |

- TP에서 레벨을 옮기면, 다음 비교는 TP의 **후시 0.744**에서 시작해요 (3: 0.744 − 1.523 = −0.779).
- **검산 세 가지가 모두 0.008:** 승 합 2.000 − 강 합 1.992, 후시 합 2.576 − 전시 합 2.568, B 35.008 − A 35.000.

</details>

설명: [승강식 야장 기입법]({{ '/levelbook/ko/rise-and-fall/' | relative_url }})

## 문제 3. 폐합 오차 나누기

BM에서 출발해 P1·P2·P3를 지나 같은 BM으로 돌아왔어요. 구간 거리는 BM→P1 300m, P1→P2 450m, P2→P3 250m, P3→BM 500m이고, 돌아온 BM이 처음보다 **0.012m(12mm) 높게** 계산됐어요. 거리에 비례해 보정량을 구하세요.

<details class="answer" markdown="1">
<summary>풀이 보기</summary>

전체 거리 1,500m, 오차 +12mm예요. 보정은 오차의 반대 부호로, 1m당 −0.008mm씩이에요.

| 점 | 누적 거리 | 누적 보정량 |
|---|---|---|
| P1 | 300m | −2.4mm |
| P2 | 750m | −6.0mm |
| P3 | 1,000m | −8.0mm |
| BM | 1,500m | −12.0mm |

허용 오차를 예로 10mm√S(S는 km)로 두면 10 × √1.5 ≈ 12.2mm라 12mm는 허용 범위 안이에요. 실제 허용 오차는 작업 규정마다 달라요.

</details>

설명: [폐합 오차와 거리 비례 조정]({{ '/levelbook/ko/closure-error/' | relative_url }})

## 자주 틀리는 곳

- **중간점 전시를 검산 합계에 넣는 것** (기고식).
- **레벨을 옮긴 뒤에도 앞 위치의 전시와 비교하는 것** (승강식). 옮긴 뒤에는 새 후시부터 비교해요.
- **보정량 부호를 오차와 같게 주는 것.** 보정은 늘 오차의 반대 부호예요.

{% include app-cta.html app="levelbook" text="문제 1을 **야장 수첩**에 그대로 넣으면 기계고·지반고와 검산이 바로 나와 풀이를 맞춰 볼 수 있어요." %}

<p><a href="{{ '/levelbook/ko/calculator/' | relative_url }}"><b>웹에서 바로 쓰는 기고식 야장 계산기 →</b></a></p>

## 자주 묻는 질문

### 측량기능사 실기 문제는 어디서 보나요?

큐넷(Q-net) 공개문제 자료실에 측량기능사 실기 공개문제가 올라와 있어요. 실제 문제 형태와 수험자 유의사항은 [큐넷](https://www.q-net.or.kr/)에서 확인하세요.

### 기고식과 승강식 중 무엇으로 풀어야 하나요?

답은 같아요. 중간점이 많으면 기고식이 짧고, 검산을 한 번 더 하고 싶으면 승강식이 좋아요. 두 방법 비교는 [야장 기입법 종류]({{ '/levelbook/ko/field-book-methods/' | relative_url }}) 글에 있어요.

### 소수는 몇 자리까지 쓰나요?

이 글은 표척을 mm 단위(소수 셋째 자리)로 읽은 값으로 계산했어요. 현장 규정이 따로 있으면 그에 따라요.

<p class="muted"><a href="{{ '/levelbook/ko/height-of-instrument/' | relative_url }}">기고식 야장 기입법</a> · <a href="{{ '/levelbook/ko/rise-and-fall/' | relative_url }}">승강식 야장 기입법</a> · <a href="{{ '/levelbook/ko/closure-error/' | relative_url }}">폐합 오차</a> · <a href="{{ '/levelbook/ko/' | relative_url }}">야장 수첩 앱 소개</a></p>
