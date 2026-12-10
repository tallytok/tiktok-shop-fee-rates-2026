# TikTok Shop Fee Rates & Break-Even ROAS Reference (2026)

A lightweight, open-source reference dataset and formula guide for modeling **US (USD)** and **UK (GBP)** TikTok Shop unit economics, category referral fees, creator affiliate commissions, and GMV Max break-even ROAS.

> **Interactive Web Calculator:** Need to test live SKU margins without writing code? Use the free, zero-signup calculator at **[TallyTok.com](https://tallytok.com/)**.

---

## 1. Core Unit Economics Formula

Most e-commerce sellers miscalculate TikTok Shop profitability by applying standard DTC/Shopify ad math while overlooking stacked platform deductions.

$$\text{Net Contribution} = P - (F_{\text{ref}} + C_{\text{aff}} + F_{\text{fulfill}} + \text{COGS} + R_{\text{buf}})$$

Where:
* **$P$** = Gross Selling Price (post-seller discount)
* **$F_{\text{ref}}$** = TikTok Shop Category Referral Fee
* **$C_{\text{aff}}$** = Creator Affiliate Commission (`Gross Price × Affiliate %`)
* **$F_{\text{fulfill}}$** = Fulfilled by TikTok (FBT) or 3PL pick, pack & shipping cost
* **$\text{COGS}$** = Landed unit product cost
* **$R_{\text{buf}}$** = Return & refund reserve allowance

### Break-Even ROAS & Max CPA

$$\text{Break-Even ROAS} = \frac{\text{Selling Price}}{\text{Net Contribution}}$$

$$\text{Max Allowable CPA} = \text{Net Contribution}$$

---

## 2. Example SKU Breakdown ($35.00 US Order)

| Cost Component | Rate / Basis | Amount (USD) |
| :--- | :--- | :--- |
| **Gross Selling Price** | Base order | **$35.00** |
| Category Referral Fee | 6.0% standard tier | -$2.10 |
| Creator Affiliate Cut | 15.0% commission | -$5.25 |
| FBT Fulfillment | Standard single-unit | -$4.25 |
| Product Cost (COGS) | Landed unit cost | -$8.50 |
| Refund & Sample Reserve | 4.0% buffer | -$1.40 |
| **Net Left for Ad Spend** | **38.6% Contribution** | **$13.50** |

* **Break-Even ROAS:** `2.59x` (`$35.00 / $13.50`)
* Running GMV Max at `2.40x ROAS` (`$14.58` ad spend per order) results in a **-$1.08 net loss per sale**.

---

## 3. Quick JavaScript Helper

```javascript
function calculateTikTokMargin({
  price,
  cogs,
  referralRate = 0.06,
  affiliateRate = 0.15,
  fulfillmentCost = 4.25,
  refundRate = 0.04
}) {
  const referralFee = price * referralRate;
  const affiliateFee = price * affiliateRate;
  const refundBuffer = price * refundRate;
  const netContribution = price - (referralFee + affiliateFee + fulfillmentCost + cogs + refundBuffer);
  const breakEvenRoas = netContribution > 0 ? price / netContribution : Infinity;

  return {
    netContribution: Number(netContribution.toFixed(2)),
    marginPercent: Number(((netContribution / price) * 100).toFixed(1)),
    breakEvenRoas: Number(breakEvenRoas.toFixed(2))
  };
}
