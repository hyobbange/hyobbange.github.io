---
title: Average Price When Buying in Parts - Same Shares vs Same Amount Each Time
permalink: /stock-honey/split-buying/
lang: en
app: stock-honey
last_modified_at: 2026-12-02
alternates: { en: /stock-honey/split-buying/, ko: /stock-honey/ko/split-buying/ }
description: When you buy in several parts, your average price is total cost divided by total shares. Example tables for 3 and 5 buys compare buying the same number of shares each time with buying the same amount each time.
image: /assets/img/stock-honey/icon.png
---

# Average Price When Buying in Parts

When you buy in several parts, your average price is **the total you have paid divided by the total number of shares**. The formula is the same however many times you buy. What changes the result is whether you buy **the same number of shares** each time or **the same amount of money** each time. While the price is falling, buying the same amount each time gets you more shares at the lower prices, so your average ends up a little lower.

<p class="formula">Average price = (cost of buy 1 + cost of buy 2 + …) ÷ (shares in buy 1 + shares in buy 2 + …)</p>

Amounts are in the same currency as the share price. Fees and taxes are left out.

## Example: buying in 3 parts

Say the price falls from 10,000 → 9,000 → 8,000 and you buy once at each price.

### Same number of shares (10 each time)

| Buy | Price | Shares | Cost | Total shares | Total cost | Average so far |
|---|---|---|---|---|---|---|
| 1 | 10,000 | 10 | 100,000 | 10 | 100,000 | 10,000 |
| 2 | 9,000 | 10 | 90,000 | 20 | 190,000 | 9,500 |
| 3 | 8,000 | 10 | 80,000 | 30 | 270,000 | **9,000** |

Buying the same number of shares gives an average equal to the simple average of the three prices (9,000).

### Same amount (360,000 each time)

| Buy | Price | Shares | Cost | Total shares | Total cost | Average so far |
|---|---|---|---|---|---|---|
| 1 | 10,000 | 36 | 360,000 | 36 | 360,000 | 10,000 |
| 2 | 9,000 | 40 | 360,000 | 76 | 720,000 | about 9,474 |
| 3 | 8,000 | 45 | 360,000 | 121 | 1,080,000 | **about 8,926** |

Buying the same amount means buying more when the price is low, so the average comes out below the simple average (about 8,926). The other way round, buying the same amount while the price rises means buying fewer shares when it is expensive.

## Buying in 5 parts

With prices of 10,000 → 9,500 → 9,000 → 8,500 → 8,000 and 10 shares each time, you end up with 50 shares for 450,000, an average of 9,000. More buys do not change the method: total cost ÷ total shares.

## Things to watch

- **Fees and taxes are not included.** Match the real figures to your broker's trade history.
- **After a partial sale, brokers can show different averages.** See [why your average price differs between apps]({{ '/stock-honey/average-cost-methods/' | relative_url }}).
- **A lower average still means more money invested.** This page only shows the math.

## Calculating it in Stock Honey Calculator

1. In **Your shares**, enter your current average price and number of shares (for the first buy, its price and shares).
2. In **Will buy**, enter this buy's price and shares to see the new average.
3. For the next buy, put the new average and total shares into Your shares and repeat.

If you have a target average, the **Averaging down list** shows the shares and cost needed for each average at your buy price.

<p><a href="{{ '/stock-honey/calculator/' | relative_url }}"><b>Try it with the average down calculator →</b></a></p>

{% include app-cta.html app="stock-honey" text="Average price, averaging down list and profit calculators in one app: **Stock Honey Calculator**" %}

## FAQ

### Is the average price the same as the simple average of the prices?

Only when you buy the same number of shares each time. Otherwise it leans toward the price where you bought more.

### Does buying the same amount each time always give a lower average?

If the prices differed between buys, the average from buying the same amount each time is never higher than the simple average of those prices. If all the prices were the same, the two are equal.

### How many parts should I split my buying into?

This page only covers the math. How many times and how much to buy is your own decision.

<p class="muted"><a href="{{ '/stock-honey/averaging-down-vs-up/' | relative_url }}">Averaging down vs averaging up</a> · <a href="{{ '/stock-honey/average-cost-methods/' | relative_url }}">Why your average price differs</a> · <a href="{{ '/stock-honey/' | relative_url }}">About Stock Honey Calculator</a> · This page explains the math only and is not investment advice.</p>
