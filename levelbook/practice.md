---
title: Leveling Field Book Practice Problems with Answers - HI, Rise and Fall, Misclosure
permalink: /levelbook/practice/
lang: en
app: levelbook
last_modified_at: 2026-12-17
alternates: { en: /levelbook/practice/, ko: /levelbook/ko/practice/ }
description: Three leveling practice problems with worked answers - fill in a height of instrument field book, fill in a rise and fall field book, and distribute a loop misclosure. Check your arithmetic as you go.
image: /assets/img/levelbook/icon.png
---

# Leveling Field Book Practice Problems

Most leveling field book problems come down to **adding the backsight (BS) to get the height of instrument, and subtracting the foresight (FS) to get the ground height**. One check confirms the arithmetic: sum of backsights − sum of foresights = last ground height − first ground height. Try the three problems below first, then compare with the answers. All values are in meters.

<p class="formula">Height of instrument (HI) = ground height + backsight (BS)<br>Ground height (GH) = HI − foresight (FS)</p>

## Problem 1. Height of instrument field book

BM.1 is at 20.000 m. Fill in the blanks (HI and GH).

<div class="table-scroll">
<table class="fieldbook">
<thead><tr><th>Point</th><th>BS</th><th>TP</th><th>IP</th><th>HI</th><th>GH</th></tr></thead>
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
<summary>Show answer</summary>

| Point | HI | GH | Working |
|---|---|---|---|
| BM.1 | 21.425 | 20.000 | 20.000 + 1.425 |
| No.1 | | 20.215 | 21.425 − 1.210 |
| TP.1 | 22.114 | 20.552 | 21.425 − 0.873, then + 1.562 |
| No.2 | | 20.009 | 22.114 − 2.105 |
| No.3 | | 21.166 | 22.114 − 0.948 |
| TP.2 | 21.086 | 20.100 | 22.114 − 2.014, then + 0.986 |
| BM.2 | | 19.739 | 21.086 − 1.347 |

- **Check:** sum of BS 3.973 − sum of turning point FS 4.234 = −0.261, and last GH 19.739 − first 20.000 = −0.261. They match.
- Intermediate point (IP) readings are left out of the check sums. This is the most common slip.

</details>

How it works: [Height of instrument method]({{ '/levelbook/height-of-instrument/' | relative_url }})

## Problem 2. Rise and fall field book

A is at 35.000 m. From the same setup, previous reading − next reading is a rise if positive and a fall if negative.

<div class="table-scroll">
<table class="fieldbook">
<thead><tr><th>Point</th><th>BS</th><th>IP</th><th>TP</th><th>Rise</th><th>Fall</th><th>GH</th></tr></thead>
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
<summary>Show answer</summary>

| Point | Rise | Fall | GH |
|---|---|---|---|
| 1 | 0.728 | | 35.728 |
| 2 | | 1.213 | 34.515 |
| TP | 0.367 | | 34.882 |
| 3 | | 0.779 | 34.103 |
| B | 0.905 | | 35.008 |

- After the level moves at TP, the next comparison starts from TP's **backsight 0.744** (point 3: 0.744 − 1.523 = −0.779).
- **All three checks give 0.008:** sum of rises 2.000 − sum of falls 1.992, sum of BS 2.576 − sum of FS 2.568, and B 35.008 − A 35.000.

</details>

How it works: [Rise and fall method]({{ '/levelbook/rise-and-fall/' | relative_url }})

## Problem 3. Distributing a misclosure

A loop starts at a BM, passes P1, P2 and P3, and returns to the same BM. Section lengths are BM→P1 300 m, P1→P2 450 m, P2→P3 250 m and P3→BM 500 m. The BM comes out **0.012 m (12 mm) higher** than where it started. Find the corrections in proportion to distance.

<details class="answer" markdown="1">
<summary>Show answer</summary>

Total length 1,500 m, misclosure +12 mm. The correction has the opposite sign: −0.008 mm per meter.

| Point | Cumulative distance | Cumulative correction |
|---|---|---|
| P1 | 300 m | −2.4 mm |
| P2 | 750 m | −6.0 mm |
| P3 | 1,000 m | −8.0 mm |
| BM | 1,500 m | −12.0 mm |

If the allowable misclosure were, say, 10 mm√S (S in km), the limit would be 10 × √1.5 ≈ 12.2 mm, so 12 mm passes. The real limit depends on the specification you work to.

</details>

How it works: [Leveling misclosure and adjustment]({{ '/levelbook/closure-error/' | relative_url }})

## Common mistakes

- **Adding intermediate point readings to the check sums** (height of instrument).
- **Comparing with the old setup's reading after the level has moved** (rise and fall). After a move, start from the new backsight.
- **Giving the correction the same sign as the misclosure.** The correction always has the opposite sign.

{% include app-cta.html app="levelbook" text="Enter Problem 1 into **Surveying Leveling Field Notes** and the HI, ground heights and check appear as you type." %}

<p><a href="{{ '/levelbook/calculator/' | relative_url }}"><b>Try the leveling calculator on the web →</b></a></p>

## FAQ

### Should I use height of instrument or rise and fall?

Both give the same answer. Height of instrument is shorter when there are many intermediate points, and rise and fall gives one more check. See [Leveling field book methods]({{ '/levelbook/field-book-methods/' | relative_url }}) for a comparison.

### How many decimal places should I keep?

These problems use staff readings to the millimeter (three decimal places in meters). Follow your site's specification if it says otherwise.

### Where do the corrections go in the field book?

Add each point's cumulative correction to its calculated height to get the adjusted height. The BM then comes back to its known value.

<p class="muted"><a href="{{ '/levelbook/height-of-instrument/' | relative_url }}">Height of instrument method</a> · <a href="{{ '/levelbook/rise-and-fall/' | relative_url }}">Rise and fall method</a> · <a href="{{ '/levelbook/closure-error/' | relative_url }}">Misclosure</a> · <a href="{{ '/levelbook/' | relative_url }}">About Surveying Leveling Field Notes</a></p>
