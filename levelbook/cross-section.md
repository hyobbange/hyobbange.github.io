---
title: Cross-Section Leveling Field Book - Left and Right of the Centerline
permalink: /levelbook/cross-section/
lang: en
app: levelbook
last_modified_at: 2026-12-11
alternates: { en: /levelbook/cross-section/, ko: /levelbook/ko/cross-section/ }
description: Cross-section leveling measures ground heights left and right of the centerline at each station. A height of instrument field book example at No.2, 5 m and 10 m each side, and the resulting cross-section.
image: /assets/img/levelbook/icon.png
---

# Cross-Section Leveling Field Book

Cross-section leveling **measures ground heights at right angles to the centerline, to the left and right of each profile station**. Booking how far each point is from the centerline and its ground height lets you draw the ground shape (cross-section) at that station. Many points are read from one setup, so the height of instrument method with intermediate points (IP) works well.

<p class="formula">Height of instrument (IH) = station ground height + backsight (BS)<br>Ground height of each point = IH − reading (IP)</p>

## Example: left and right of No.2

From the [profile leveling example]({{ '/levelbook/profile-leveling/' | relative_url }}), No.2 has a ground height of 50.790 m. We set up the level, took a backsight on No.2, then read points 5 m and 10 m left and right of the centerline. Side points are booked by their distance from the centerline, such as "L5" and "R10". Notation can differ from project to project.

<div class="table-scroll">
<table class="fieldbook">
<thead><tr><th>Point</th><th>From centerline</th><th>BS</th><th>IP</th><th>IH</th><th>GH</th></tr></thead>
<tbody>
<tr><td>No.2 (center)</td><td>0</td><td>1.380</td><td></td><td>52.170</td><td>50.790</td></tr>
<tr><td>L10</td><td>10 m left</td><td></td><td>1.920</td><td></td><td>50.250</td></tr>
<tr><td>L5</td><td>5 m left</td><td></td><td>1.610</td><td></td><td>50.560</td></tr>
<tr><td>R5</td><td>5 m right</td><td></td><td>1.150</td><td></td><td>51.020</td></tr>
<tr><td>R10</td><td>10 m right</td><td></td><td>0.870</td><td></td><td>51.300</td></tr>
</tbody>
</table>
</div>

- IH = 50.790 + 1.380 = 52.170
- Ground height of each point = 52.170 − reading (for L10: 52.170 − 1.920 = 50.250)

## As a cross-section

| Position | L10 | L5 | Center | R5 | R10 |
|---|---|---|---|---|---|
| Ground height | 50.250 | 50.560 | 50.790 | 51.020 | 51.300 |

The ground falls to the left and rises to the right. Plotting these heights against distance gives the cross-section at No.2. Overlay the design section to see where to cut and where to fill.

## Things to keep in mind

- **Left and right follow the direction of travel.** Face the way the route runs forward, then decide left and right.
- **Catch changes in the ground.** Besides regular spacing, add points where the slope breaks, and at ditches or banks.
- **Intermediate points are not part of the check.** Without a turning point, every point in this book comes from one instrument height.
- **Each station starts fresh.** The cross-section at the next station (No.3 and so on) starts again from that station's ground height.

{% include app-cta.html app="levelbook" text="Cross-sections with many intermediate points, worked out automatically with **Surveying Leveling Field Notes**." %}

<p><a href="{{ '/levelbook/calculator/' | relative_url }}"><b>Try the leveling calculator on the web →</b></a></p>

## FAQ

### Can profile and cross-section readings go in the same field book?

They can, but a separate cross-section page for each station is easier to sort out.

### How are the side distances measured?

Usually with a tape from the centerline. The level only measures heights.

### What if I need to move the level?

Pick a turning point and move. That adds a turning point foresight, and you run the check as usual.

<p class="muted"><a href="{{ '/levelbook/profile-leveling/' | relative_url }}">Profile leveling and cut and fill</a> · <a href="{{ '/levelbook/height-of-instrument/' | relative_url }}">Height of instrument method</a> · <a href="{{ '/levelbook/' | relative_url }}">About Surveying Leveling Field Notes</a></p>
