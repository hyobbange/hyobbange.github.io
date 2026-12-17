---
title: Foreign Stock Average Price and Exchange Rates - Why Two Averages Differ
permalink: /stock-honey/us-stocks-exchange-rate/
lang: en
app: stock-honey
last_modified_at: 2026-12-17
alternates: { en: /stock-honey/us-stocks-exchange-rate/, ko: /stock-honey/ko/us-stocks-exchange-rate/ }
description: A stock bought in a foreign currency has two average prices - one in that currency and one in your home currency. Why they don't match "average × today's rate", with a two-purchase example and both returns worked out.
image: /assets/img/stock-honey/icon.png
---

# Foreign Stock Average Price and Exchange Rates

A stock you buy in a foreign currency **has two average prices: one in the stock's currency and one in your home currency.** The first depends only on the share price. The second also depends on the exchange rate at each purchase, so it doesn't equal "foreign average × today's rate". That's why a position can be up more in one currency than the other. The example below uses US dollars and Korean won (KRW), but the math is the same for any pair.

<p class="formula">Foreign-currency average = total foreign cost ÷ shares<br>Home-currency average = sum of (price × shares × rate at that time) ÷ shares</p>

## Example: two purchases

| Buy | Price | Shares | Rate (KRW per $) | Cost in KRW |
|---|---|---|---|---|
| 1st | $150 | 10 | 1,300 | 1,950,000 |
| 2nd | $130 | 10 | 1,450 | 1,885,000 |
| Total | | 20 | | 3,835,000 |

- **Dollar average:** ($1,500 + $1,300) ÷ 20 = **$140**
- **KRW average:** 3,835,000 ÷ 20 = **191,750 KRW**

Multiplying $140 by the simple average of the two rates (1,375) gives 192,500 KRW, which is not the real KRW average. Each rate counts in proportion to how much you bought at it.

## Two returns at once

Say the price is now $160 and the rate is 1,350 KRW per dollar.

| Basis | Average | Now | Return |
|---|---|---|---|
| Dollars | $140 | $160 | +14.29% |
| KRW | 191,750 | 216,000 ($160 × 1,350) | +12.65% |

The share price is up 14.29%, but the dollar is weaker than at the second purchase, so the KRW return is 12.65%. The gap is the **currency effect**. Even with no price change, a stronger foreign currency lifts the home-currency return and a weaker one lowers it.

## Doing it in Stock Honey Calculator

Stock Honey Calculator has no currency conversion, but you can get both averages like this:

1. **Foreign-currency average:** set the decimal places to 2 and enter the dollar prices ($150, $130) as they are.
2. **Home-currency average:** enter "price × rate at the time" (195,000 and 188,500) as the buy prices. You should get 191,750.
3. **Home-currency return:** in the **Profit** tab, enter the average 191,750 and the sell price 216,000.

<p><a href="{{ '/stock-honey/calculator/' | relative_url }}"><b>Try the averaging down, average price and profit calculator →</b></a></p>

{% include app-cta.html app="stock-honey" text="Prices to the cent, plus average price, averaging down and profit calculators: **Stock Honey Calculator**" %}

## FAQ

### My broker's home-currency average doesn't match my math.

Brokers may convert using the rate at purchase or today's rate. Check the broker's help or the note on the screen to see which rate it uses. Fees and currency conversion spreads also make a difference.

### I bought with dollars I already held. Which rate do I use?

The rate at which you bought those dollars is closest to your real home-currency cost. If you converted in several batches, use the rate averaged by amount converted.

### Does averaging down work the same way?

Yes. Use dollar prices for a dollar-based average and "price × rate" for a home-currency average. For averaging down itself, see [Averaging down vs averaging up]({{ '/stock-honey/averaging-down-vs-up/' | relative_url }}).

<p class="muted"><a href="{{ '/stock-honey/average-cost-methods/' | relative_url }}">Why brokers show different average prices</a> · <a href="{{ '/stock-honey/fees-and-tax/' | relative_url }}">Real profit after fees and taxes</a> · <a href="{{ '/stock-honey/' | relative_url }}">About Stock Honey Calculator</a> · This page explains the math only and is not investment advice.</p>
