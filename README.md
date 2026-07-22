# Correcting Sponsored Ad RoI with Difference-in-Differences

MSBA 6441 – Causal Inference | Assignment 3

Uses a natural experiment — an unplanned technical glitch that halted Google's sponsored search ads for 3 weeks — to correct an inflated RoI estimate for Bazaar.com's branded-keyword ad campaigns.

## 📁 Project Structure
- `Assignment3.Rmd` — R Markdown source (full analysis + code)
- `Assignment3.pdf` — Compiled report

## 🔍 Overview

**Business problem:** Bazaar.com's analyst (Bob) calculated sponsored search RoI at 320%, assuming every sponsored click was ad-driven. But for branded keywords, users could have reached the same result for free via the organic link — so naive RoI double-counts clicks that weren't actually incremental.

**Natural experiment:** A technical glitch suspended Google's sponsored ads for weeks 10–12, while Bing, Yahoo, and Ask ran uninterrupted — creating a clean treatment/control setup for Difference-in-Differences.

### Method
- **Design:** DiD with Google as treated, Bing/Yahoo/Ask as controls (platform-week panel, 4 platforms × 12 weeks)
- **Identification checks:** Parallel pre-trends (visually confirmed), exogeneity of the glitch, no anticipation, no cross-platform spillover (SUTVA)
- **Models:** DiD regressions on sponsored clicks, organic clicks (substitution), and total traffic (sanity check)

### Key Findings
- **First Difference (naive pre/post):** Understates the loss — misses that competitor platforms were growing over the same period
- **DiD estimate:** Sponsored ads drove **12,204 incremental clicks/week**; ~2,293 of "lost" sponsored clicks shifted to organic (substitution), leaving a net loss of 9,911 clicks/week — confirmed via total-traffic sanity check
- **Incremental share:** Only ~81.2% of sponsored clicks are truly ad-caused (not 100%, as Bob assumed)
- **Corrected RoI: 241%** (vs. Bob's inflated 320%) — still strongly profitable, but a materially different number for budget decisions

## 💡 Recommendations
1. Keep sponsored search, but replace the 320% RoI figure with the DiD-corrected 241%
2. Consider lowering bids on pure-brand keywords, where substitution is highest
3. Re-validate on non-branded keywords before cutting spend — substitution effect is likely weaker there
4. Adopt DiD as the standard framework for evaluating future marketing interventions

## 🛠️ Tools
`R` · `dplyr` · `ggplot2` · `lm` (DiD regression)

## 📌 Notes
Data file (`did_sponsored_ads.csv`) not included due to coursework licensing.
