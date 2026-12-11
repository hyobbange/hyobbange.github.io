---
title: 종단측량 야장 쓰는 법 - 계획고와 절토·성토 높이 계산
permalink: /levelbook/ko/profile-leveling/
lang: ko
app: levelbook
last_modified_at: 2026-12-07
alternates: { en: /levelbook/profile-leveling/, ko: /levelbook/ko/profile-leveling/ }
description: 종단측량은 노선 중심선을 따라 일정 간격으로 지반고를 재는 측량이에요. 기고식 야장 예제로 지반고를 구하고, 계획고와 비교해 절토·성토 높이를 계산하는 방법을 설명해요.
image: /assets/img/levelbook/icon.png
---

# 종단측량 야장 쓰는 법

종단측량은 **도로·수로 같은 노선의 중심선을 따라 일정한 간격으로 지반고를 재는 측량**이에요. 잰 지반고를 계획고(설계 높이)와 비교하면 그 지점에서 땅을 깎아야 하는지(절토), 채워야 하는지(성토), 얼마나인지 알 수 있어요.

<p class="formula">계획고 = 시작점 계획고 + 경사 × 시작점부터의 거리<br>지반고 − 계획고 &gt; 0 이면 절토, &lt; 0 이면 성토</p>

## 측점 이름 읽는 법

종단측량은 보통 중심선을 따라 20m마다 측점을 두고 No.0, No.1, No.2…로 불러요. 사이에 땅 모양이 바뀌는 곳이 있으면 'No.2+10'처럼 '가까운 측점 + 그 측점부터의 거리(m)'로 추가해요. 간격과 표기는 현장마다 다를 수 있어요.

## 예제 야장

No.0의 지반고는 50.250m예요. 레벨을 한 번 세워 No.0~No.3을 읽고, No.3을 이기점으로 삼아 옮긴 뒤 No.4를 읽었어요. 중간에 지반고만 구하는 점은 중간점(IP)으로 적어요.

<div class="table-scroll">
<table class="fieldbook">
<thead><tr><th>측점</th><th>거리</th><th>BS</th><th>TP</th><th>IP</th><th>IH</th><th>GH</th></tr></thead>
<tbody>
<tr><td>No.0</td><td>0</td><td>1.520</td><td></td><td></td><td>51.770</td><td>50.250</td></tr>
<tr><td>No.1</td><td>20</td><td></td><td></td><td>1.230</td><td></td><td>50.540</td></tr>
<tr><td>No.2</td><td>40</td><td></td><td></td><td>0.980</td><td></td><td>50.790</td></tr>
<tr><td>No.2+10</td><td>50</td><td></td><td></td><td>1.650</td><td></td><td>50.120</td></tr>
<tr><td>No.3</td><td>60</td><td>1.105</td><td>1.410</td><td></td><td>51.465</td><td>50.360</td></tr>
<tr><td>No.4</td><td>80</td><td></td><td>0.835</td><td></td><td></td><td>50.630</td></tr>
</tbody>
</table>
</div>

- 검산: ΣBS − ΣTP = 2.625 − 2.245 = 0.380 = 50.630 − 50.250 ✓

## 계획고와 절토·성토 높이

No.0의 계획고를 50.000m, 오르막 경사를 +1.0%(1m에 0.010m)로 정했다고 해 볼게요.

| 측점 | 거리 | 지반고 | 계획고 | 지반고 − 계획고 | 구분 |
|---|---|---|---|---|---|
| No.0 | 0 | 50.250 | 50.000 | +0.250 | 절토 0.25m |
| No.1 | 20 | 50.540 | 50.200 | +0.340 | 절토 0.34m |
| No.2 | 40 | 50.790 | 50.400 | +0.390 | 절토 0.39m |
| No.2+10 | 50 | 50.120 | 50.500 | −0.380 | 성토 0.38m |
| No.3 | 60 | 50.360 | 50.600 | −0.240 | 성토 0.24m |
| No.4 | 80 | 50.630 | 50.800 | −0.170 | 성토 0.17m |

예를 들어 No.2의 계획고는 50.000 + 0.010 × 40 = 50.400이고, 지반고 50.790이 0.390 높으니 그만큼 깎아요.

## 자주 하는 실수

- **중간점을 이기점처럼 계산하기.** 중간점(IP)은 그 점의 지반고만 구하고, 기계고는 바뀌지 않아요. 검산에도 들어가지 않아요.
- **+거리를 빼먹기.** No.2+10은 No.2에서 10m 더 간 점이라 거리가 50m예요.
- **경사 부호.** 내리막이면 경사를 음수로 넣어요.
- **절토·성토 부호 거꾸로.** 지반고가 계획고보다 높으면 깎는 것(절토)이에요.

{% include app-cta.html app="levelbook" text="중간점이 많은 종단측량 야장도 **야장 수첩**이 기계고·지반고와 검산을 계산해요." %}

<p><a href="{{ '/levelbook/ko/calculator/' | relative_url }}"><b>웹에서 바로 쓰는 기고식 야장 계산기 →</b></a></p>

## 자주 묻는 질문

### 종단측량과 횡단측량은 무엇이 다른가요?

종단측량은 중심선을 따라 길이 방향으로, 횡단측량은 각 측점에서 중심선과 직각 방향으로 지반고를 재요.

### 계획고는 어디서 정하나요?

설계 도면에서 정해요. 이 글의 50.000m와 +1.0%는 계산 예시예요.

### 야장 검산에 중간점은 넣나요?

아니요. ΣBS − ΣTP(이기점 전시)만으로 검산해요.

<p class="muted"><a href="{{ '/levelbook/ko/cross-section/' | relative_url }}">횡단측량 야장</a> · <a href="{{ '/levelbook/ko/height-of-instrument/' | relative_url }}">기고식 야장 기입법</a> · <a href="{{ '/levelbook/ko/closure-error/' | relative_url }}">폐합 오차와 조정 방법</a> · <a href="{{ '/levelbook/ko/' | relative_url }}">야장 수첩 앱 소개</a></p>
