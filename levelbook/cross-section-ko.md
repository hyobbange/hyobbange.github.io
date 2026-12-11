---
title: 횡단측량 야장 쓰는 법 - 중심선 좌우 측점을 기고식으로 정리하기
permalink: /levelbook/ko/cross-section/
lang: ko
app: levelbook
last_modified_at: 2026-12-11
alternates: { en: /levelbook/cross-section/, ko: /levelbook/ko/cross-section/ }
description: 횡단측량은 측점마다 중심선과 직각 방향으로 좌우의 지반고를 재는 측량이에요. No.2에서 좌우 5m·10m를 잰 기고식 야장 예제로 지반고와 횡단면을 구하는 방법을 설명해요.
image: /assets/img/levelbook/icon.png
---

# 횡단측량 야장 쓰는 법

횡단측량은 **종단측량의 각 측점에서 중심선과 직각 방향으로 좌우의 지반고를 재는 측량**이에요. 측점마다 중심선에서 몇 m 떨어진 점인지와 그 점의 지반고를 기록하면, 그 자리의 땅 단면(횡단면)을 그릴 수 있어요. 레벨 한 번 세운 자리에서 여러 점을 읽으니, 기고식 야장에 중간점(IP)으로 적으면 편해요.

<p class="formula">기계고(IH) = 측점 지반고 + 후시(BS)<br>각 점의 지반고 = 기계고 − 읽은 값(IP)</p>

## 예제: No.2에서 좌우로 재기

[종단측량 글]({{ '/levelbook/ko/profile-leveling/' | relative_url }})에서 구한 No.2의 지반고는 50.790m예요. 레벨을 세우고 No.2를 후시로 본 뒤, 중심선에서 왼쪽·오른쪽으로 5m, 10m 떨어진 점을 읽었어요. 좌우 점은 '좌5·우10'처럼 중심선에서의 거리(m)로 적었어요. 표기는 현장마다 다를 수 있어요.

<div class="table-scroll">
<table class="fieldbook">
<thead><tr><th>측점</th><th>중심선에서</th><th>BS</th><th>IP</th><th>IH</th><th>GH</th></tr></thead>
<tbody>
<tr><td>No.2 (중심)</td><td>0</td><td>1.380</td><td></td><td>52.170</td><td>50.790</td></tr>
<tr><td>좌10</td><td>왼쪽 10m</td><td></td><td>1.920</td><td></td><td>50.250</td></tr>
<tr><td>좌5</td><td>왼쪽 5m</td><td></td><td>1.610</td><td></td><td>50.560</td></tr>
<tr><td>우5</td><td>오른쪽 5m</td><td></td><td>1.150</td><td></td><td>51.020</td></tr>
<tr><td>우10</td><td>오른쪽 10m</td><td></td><td>0.870</td><td></td><td>51.300</td></tr>
</tbody>
</table>
</div>

- 기계고 IH = 50.790 + 1.380 = 52.170
- 각 점의 지반고 = 52.170 − 읽은 값 (예: 좌10은 52.170 − 1.920 = 50.250)

## 단면으로 보면

| 위치 | 좌10 | 좌5 | 중심 | 우5 | 우10 |
|---|---|---|---|---|---|
| 지반고 | 50.250 | 50.560 | 50.790 | 51.020 | 51.300 |

왼쪽으로 갈수록 낮고 오른쪽으로 갈수록 높아요. 이 높이를 거리에 맞춰 이으면 No.2의 횡단면이 돼요. 계획 단면과 겹쳐 보면 깎을 곳과 채울 곳을 알 수 있어요.

## 쓸 때 알아 둘 점

- **좌우는 진행 방향 기준이에요.** 노선이 나아가는 방향을 바라보고 왼쪽·오른쪽을 정해요.
- **땅 모양이 바뀌는 곳을 잡아요.** 일정한 간격만이 아니라 경사가 꺾이는 곳, 도랑·둑 같은 곳도 측점으로 넣어요.
- **중간점은 검산에 들어가지 않아요.** 이기점이 없으면 이 야장 안에서는 기계고 하나로 모든 점을 구해요.
- **측점을 옮기면 새로 시작해요.** 다음 측점(No.3 등)의 횡단은 그 측점의 지반고에서 다시 시작해요.

{% include app-cta.html app="levelbook" text="중간점이 많은 횡단측량 야장도 **야장 수첩**이 기계고·지반고를 계산해요." %}

<p><a href="{{ '/levelbook/ko/calculator/' | relative_url }}"><b>웹에서 바로 쓰는 기고식 야장 계산기 →</b></a></p>

## 자주 묻는 질문

### 종단측량과 횡단측량을 같은 야장에 적어도 되나요?

적을 수 있지만 측점마다 횡단 야장을 따로 두면 정리하기 쉬워요.

### 좌우 거리는 무엇으로 재나요?

보통 줄자로 중심선에서의 거리를 재요. 레벨은 높이만 재요.

### 레벨을 옮겨야 하면요?

이기점을 하나 잡아 옮기면 돼요. 이때는 이기점 전시가 생기고 검산도 해요.

<p class="muted"><a href="{{ '/levelbook/ko/profile-leveling/' | relative_url }}">종단측량 야장과 절토·성토</a> · <a href="{{ '/levelbook/ko/height-of-instrument/' | relative_url }}">기고식 야장 기입법</a> · <a href="{{ '/levelbook/ko/' | relative_url }}">야장 수첩 앱 소개</a></p>
