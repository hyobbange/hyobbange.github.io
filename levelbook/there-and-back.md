---
title: There-and-Back Leveling - How to Book It and Check the Difference
permalink: /levelbook/there-and-back/
lang: en
app: levelbook
last_modified_at: 2026-12-02
alternates: { en: /levelbook/there-and-back/, ko: /levelbook/ko/there-and-back/ }
description: In there-and-back leveling you level between the same two points twice, out and back. A worked field book example of the difference between the two runs, and how to take the mean height when it is within the limit.
image: /assets/img/levelbook/icon.png
---

# There-and-Back Leveling

There-and-back leveling means **leveling between the same two points twice: out and then back**. The height difference measured going out and the one measured coming back should be the same size with opposite signs. Their sum is the **there-and-back difference**. If it is within the allowable limit, take the mean of the two runs.

<p class="formula">Difference = height difference out + height difference back (the closer to 0, the better)<br>Mean height difference = (out − back) ÷ 2</p>

## Example: from A to B and back

Start at benchmark A (50.000 m), go to B through one turning point, and come back to A through a different turning point. Book the outward and return runs separately.

### Out (A → B)

| Point | BS | FS | IH | GH |
|---|---|---|---|---|
| A | 1.523 | | 51.523 | 50.000 |
| TP1 | 1.342 | 0.876 | 51.989 | 50.647 |
| B | | 1.105 | | 50.884 |

- Height difference = ΣBS − ΣFS = 2.865 − 1.981 = **+0.884**

### Back (B → A)

Start the return run with B at its outward value, 50.884.

| Point | BS | FS | IH | GH |
|---|---|---|---|---|
| B | 0.998 | | 51.882 | 50.884 |
| TP2 | 1.207 | 1.410 | 51.679 | 50.472 |
| A | | 1.683 | | 49.996 |

- Height difference = ΣBS − ΣFS = 2.205 − 3.093 = **−0.888**

### Difference and mean

1. Difference = (+0.884) + (−0.888) = **−0.004 m (4 mm)**
2. Check it against the limit (see "Allowable difference" below).
3. Mean height difference = (0.884 + 0.888) ÷ 2 = **0.886**
4. Height of B = 50.000 + 0.886 = **50.886 m**

The return run ends at A = 49.996, 4 mm from the starting 50.000. That is the same difference.

## Allowable difference

The allowable there-and-back difference is usually set **in proportion to the square root of the one-way distance in kilometers**.

<p class="formula">Allowable difference = K √S (S: one-way distance in km)</p>

K depends on the order of the survey and the standard that applies. On a project, use the value in the client's specification. For example, with a one-way distance of 0.5 km and K = 10 mm, the limit is about 7.1 mm, so 4 mm is within it. (This K is only an example for the calculation.)

If the difference is over the limit, do not take the mean; re-level.

## Why level there and back

- A single run gives you no way to catch a reading or booking mistake. Two runs let you compare.
- Use **different turning points** on the way back. Reusing the same ones can repeat a mistake made at that point in both runs.

## Common mistakes

- **Forgetting the sign of the return run.** The return difference is normally negative (if you went up, you come back down). Subtracting it as is gives nearly double instead of the difference.
- **Taking the mean when the difference is over the limit.** The mean only hides the mistake.
- **Stopping at the field book check.** The ΣBS − ΣFS check only catches arithmetic. The there-and-back difference shows the actual measurement error.

{% include app-cta.html app="levelbook" text="Keep the outward and return runs as two field books in **Surveying Leveling Field Notes**. The app works out instrument and ground heights and the check." %}

<p><a href="{{ '/levelbook/calculator/' | relative_url }}"><b>Try the height of instrument calculator on the web →</b></a></p>

## FAQ

### Is the there-and-back difference the same as misclosure?

The idea is the same: a difference that shows up when you return to the start. There-and-back leveling is a closed run along the same route. For a loop through several points, see [leveling misclosure and how to adjust it]({{ '/levelbook/closure-error/' | relative_url }}).

### Can I use the same turning points on the way back?

You can, but different turning points catch mistakes better.

### How do I record the mean height?

Leave both field books as measured and note the mean height separately.

<p class="muted"><a href="{{ '/levelbook/closure-error/' | relative_url }}">Misclosure and adjustment</a> · <a href="{{ '/levelbook/height-of-instrument/' | relative_url }}">Height of instrument method</a> · <a href="{{ '/levelbook/' | relative_url }}">About Surveying Leveling Field Notes</a></p>
