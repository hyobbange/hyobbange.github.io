---
title: Target Sell Price From a Target Return - Average Price × (1 + Return)
permalink: /stock-honey/target-sell-price/
lang: en
app: stock-honey
last_modified_at: 2026-12-07
alternates: { en: /stock-honey/target-sell-price/, ko: /stock-honey/ko/target-sell-price/ }
description: To find the sell price for a target return, multiply your average price by (1 + target return). Examples at 5%, 10% and 20%, a sell price for a target profit amount, and the gain needed to break even after a loss.
image: /assets/img/stock-honey/icon.png
---

# Target Sell Price From a Target Return

To find the sell price for a target return, **multiply your average price by (1 + target return)**. With an average price of 52,300 and a 10% target, that is 52,300 × 1.10 = 57,530.

<p class="formula">Sell price = average price × (1 + target return ÷ 100)<br>Return (%) = (sell price − average price) ÷ average price × 100<br>Net profit = (sell price − average price) × shares</p>

Amounts are in the same currency as the share price. Fees and taxes are left out.

## Example: average price 52,300, 30 shares

| Target return | Sell price | Profit per share | Net profit (30 shares) |
|---|---|---|---|
| 5% | 54,915 | 2,615 | 78,450 |
| 10% | 57,530 | 5,230 | 156,900 |
| 20% | 62,760 | 10,460 | 313,800 |
| −10% (stop loss) | 47,070 | −5,230 | −156,900 |

## Sell price for a target profit amount

If your goal is an amount, such as "sell once I make 100,000":

<p class="formula">Sell price = average price + target net profit ÷ shares</p>

52,300 + 100,000 ÷ 30 = 55,633.3… Real orders have to match the market's price steps (tick size), so round up to the next valid price to reach the target.

## Gain needed to break even after a loss

A loss and the gain needed to recover it are not the same size. From a lower price, it takes a bigger percentage to get back.

| Loss | Gain needed to break even |
|---|---|
| −10% | +11.1% |
| −20% | +25% |
| −30% | +42.9% |
| −50% | +100% |

<p class="formula">Gain needed = 1 ÷ (1 − loss) − 1</p>

## Things to watch

- **Fees and taxes are not included.** Check the real amount in your broker's trade history.
- **Use the average price your broker shows.** After a partial sale it can differ by method ([why your average price differs]({{ '/stock-honey/average-cost-methods/' | relative_url }})).
- **This page only covers the math.** When to sell is your own decision.

## Checking it in Stock Honey Calculator

1. Work out the sell price with the formula above.
2. In the **Profit** tab, enter your shares (average price and number) and the **sell price**.
3. Net profit and rate of return appear. Check they match your target.

<p><a href="{{ '/stock-honey/calculator/' | relative_url }}"><b>Try it with the average down and profit calculator →</b></a></p>

{% include app-cta.html app="stock-honey" text="Average price, averaging down list and profit calculators in one app: **Stock Honey Calculator**" %}

## FAQ

### For a 10% return, is the sell price the average price plus 10%?

Yes: average price × 1.10. After fees and taxes the real return is a little lower.

### After a 20% loss, does a 20% rise get me back to even?

No. 100 falls 20% to 80, and 80 rising 20% is 96. You need a 25% rise to get back to 100.

### What target return should I set?

This page only covers the math. The target is your own decision.

<p class="muted"><a href="{{ '/stock-honey/fees-and-tax/' | relative_url }}">Real profit after fees and tax</a> · <a href="{{ '/stock-honey/split-buying/' | relative_url }}">Average price when buying in parts</a> · <a href="{{ '/stock-honey/averaging-down-vs-up/' | relative_url }}">Averaging down vs averaging up</a> · <a href="{{ '/stock-honey/' | relative_url }}">About Stock Honey Calculator</a> · This page explains the math only and is not investment advice.</p>
