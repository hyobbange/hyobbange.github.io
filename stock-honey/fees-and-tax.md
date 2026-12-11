---
title: Real Stock Profit After Fees and Tax - How to Calculate It
permalink: /stock-honey/fees-and-tax/
lang: en
app: stock-honey
last_modified_at: 2026-12-11
alternates: { en: /stock-honey/fees-and-tax/, ko: /stock-honey/ko/fees-and-tax/ }
description: What you actually keep from a stock sale is the sale amount minus fees and transaction tax, minus what you paid. The formula, a worked example with Korean securities transaction tax rates, and the break-even sell price after costs.
image: /assets/img/stock-honey/icon.png
---

# Real Stock Profit After Fees and Tax

What you actually keep from a sale is **the sale amount minus the selling fee and any transaction tax, minus the purchase amount and the buying fee**. Brokerage fees usually apply when you buy and when you sell. A transaction tax, where your market has one, is often charged only on the sale.

<p class="formula">Real net profit = sale amount − selling fee − transaction tax − (purchase amount + buying fee)<br>Transaction tax = sale amount × tax rate</p>

Fee and tax rates depend on your broker and your market. This page uses Korean rates as the example.

## Example rates: Korea, 2026

In Korea a securities transaction tax is charged on the sale amount.

| Market | Transaction tax | Special rural development tax | Total |
|---|---|---|---|
| KOSPI | 0.05% | 0.15% | 0.20% |
| KOSDAQ | 0.20% | — | 0.20% |

Rates for 2026 ([Ministry of Economy and Finance press release, in Korean](https://www.korea.kr/briefing/pressReleaseView.do?newsId=156732268)). Check the rate that applies to you with your tax authority and your broker's trade confirmations.

## Example: buy 100 shares at 10,000, sell at 11,000

The fee is assumed to be 0.015% on each side (brokers differ). The transaction tax is 0.20%. Amounts are in won.

| Item | Calculation | Amount |
|---|---|---|
| Purchase amount | 10,000 × 100 | 1,000,000 |
| Buying fee | 1,000,000 × 0.015% | 150 |
| Sale amount | 11,000 × 100 | 1,100,000 |
| Selling fee | 1,100,000 × 0.015% | 165 |
| Transaction tax | 1,100,000 × 0.20% | 2,200 |
| **Real net profit** | 1,100,000 − 165 − 2,200 − 1,000,150 | **97,485** |

Before fees and tax the profit is 100,000 (10%). After them it is 97,485 (about 9.75%).

## Break-even sell price

To come out even after fees and tax, the sell price in this example has to be **about 10,023** or higher, roughly 0.23% above the buy price.

<p class="formula">Break-even sale amount = (purchase amount + buying fee) ÷ (1 − selling fee rate − tax rate)</p>

1,000,150 ÷ (1 − 0.00015 − 0.002) ≈ 1,002,306, or about 10,023 per share for 100 shares.

## What about capital gains tax?

Whether gains are taxed depends on your country, the market and your situation. This page leaves capital gains tax out. Check your local tax authority's guidance.

## Using Stock Honey Calculator

The **Profit** tab in Stock Honey shows net profit and return before fees and tax. Subtract fees and tax from that result with the formula above to get the real profit.

<p><a href="{{ '/stock-honey/calculator/' | relative_url }}"><b>Try the averaging down and profit calculator →</b></a></p>

{% include app-cta.html app="stock-honey" text="Average price, averaging down list and profit calculators in one app: **Stock Honey Calculator**" %}

## FAQ

### Is transaction tax charged when buying too?

Not in the Korean example. It is charged only on the sale amount. Brokerage fees apply on both sides.

### Do I pay transaction tax even when selling at a loss?

Yes, in Korea. The tax is on the sale amount, not on the profit, so you pay it even on a loss.

### What fee rate should I use?

It depends on your broker and how you trade. Check your broker's fee schedule or trade confirmations.

<p class="muted"><a href="{{ '/stock-honey/target-sell-price/' | relative_url }}">Target sell price from a target return</a> · <a href="{{ '/stock-honey/average-cost-methods/' | relative_url }}">Why brokers show different average prices</a> · <a href="{{ '/stock-honey/' | relative_url }}">About Stock Honey Calculator</a> · This page explains the math only and is not investment or tax advice.</p>
