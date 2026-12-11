---
title: Profile Leveling Field Book - Design Grade and Cut and Fill Heights
permalink: /levelbook/profile-leveling/
lang: en
app: levelbook
last_modified_at: 2026-12-07
alternates: { en: /levelbook/profile-leveling/, ko: /levelbook/ko/profile-leveling/ }
description: Profile leveling measures ground heights at regular intervals along a road or channel centerline. A height of instrument field book example, then comparing with the design grade to get cut and fill at each station.
image: /assets/img/levelbook/icon.png
---

# Profile Leveling Field Book

Profile leveling **measures ground heights at regular intervals along the centerline of a road, channel or similar route**. Comparing them with the design (formation) level tells you whether to cut or fill at each point, and by how much.

<p class="formula">Design level = design level at the start + grade × distance from the start<br>Ground height − design level &gt; 0: cut, &lt; 0: fill</p>

## Reading station names

Stations are usually set every 20 m along the centerline and named No.0, No.1, No.2 and so on. A point where the ground changes in between is added as "No.2+10", meaning 10 m past No.2. Spacing and notation can differ from project to project.

## Example field book

No.0 has a ground height of 50.250 m. From one setup we read No.0 to No.3, then used No.3 as a turning point, moved the level and read No.4. Points read only to find their height are booked as intermediate points (IP).

<div class="table-scroll">
<table class="fieldbook">
<thead><tr><th>Station</th><th>Distance</th><th>BS</th><th>TP</th><th>IP</th><th>IH</th><th>GH</th></tr></thead>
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

- Check: ΣBS − ΣTP = 2.625 − 2.245 = 0.380 = 50.630 − 50.250 ✓

## Design level and cut or fill

Say the design level at No.0 is 50.000 m with a rising grade of +1.0% (0.010 m per m).

| Station | Distance | Ground height | Design level | Ground − design | Result |
|---|---|---|---|---|---|
| No.0 | 0 | 50.250 | 50.000 | +0.250 | Cut 0.25 m |
| No.1 | 20 | 50.540 | 50.200 | +0.340 | Cut 0.34 m |
| No.2 | 40 | 50.790 | 50.400 | +0.390 | Cut 0.39 m |
| No.2+10 | 50 | 50.120 | 50.500 | −0.380 | Fill 0.38 m |
| No.3 | 60 | 50.360 | 50.600 | −0.240 | Fill 0.24 m |
| No.4 | 80 | 50.630 | 50.800 | −0.170 | Fill 0.17 m |

For example, the design level at No.2 is 50.000 + 0.010 × 40 = 50.400. The ground is 50.790, 0.390 higher, so that much is cut.

## Common mistakes

- **Treating an intermediate point like a turning point.** An IP only gives that point's height; the instrument height does not change, and it is not part of the check.
- **Dropping the plus distance.** No.2+10 is 10 m past No.2, so its distance is 50 m.
- **Grade sign.** Enter a falling grade as negative.
- **Mixing up cut and fill.** Ground higher than the design level means cut.

{% include app-cta.html app="levelbook" text="Even profile field books full of intermediate points: **Surveying Leveling Field Notes** works out instrument and ground heights and the check." %}

<p><a href="{{ '/levelbook/calculator/' | relative_url }}"><b>Try the height of instrument calculator on the web →</b></a></p>

## FAQ

### What is the difference between profile and cross-section leveling?

Profile leveling runs along the centerline. Cross-section leveling measures at right angles to the centerline at each station.

### Where does the design level come from?

From the design drawings. The 50.000 m and +1.0% here are only an example.

### Do intermediate points go into the check?

No. The check uses ΣBS − ΣTP (turning point foresights) only.

<p class="muted"><a href="{{ '/levelbook/cross-section/' | relative_url }}">Cross-section leveling</a> · <a href="{{ '/levelbook/height-of-instrument/' | relative_url }}">Height of instrument method</a> · <a href="{{ '/levelbook/closure-error/' | relative_url }}">Misclosure and adjustment</a> · <a href="{{ '/levelbook/' | relative_url }}">About Surveying Leveling Field Notes</a></p>
