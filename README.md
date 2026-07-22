# Correcting Sponsored Ad RoI with Difference-in-Differences

MSBA 6441 – Causal Inference | Assignment 3

## 📖 Background

Bazaar.com, a large U.S. online retailer, runs sponsored search ads on Google and Bing for branded keywords (e.g., "Bazaar shoes"). An analyst on the marketing team calculated the RoI on these campaigns at 320% — a figure used to justify continued ad spend. This project questions that number and re-estimates it using causal inference, leveraging an unplanned outage as a natural experiment.

## 📁 Project Structure
- `Assignment3_YungHsuanHsieh.pdf` — Full report (analysis, code, and interpretation)

## 🔍 The Problem

**Why the naive RoI is wrong:** The original 320% calculation assumes every sponsored click is ad-driven — i.e., that the user would never have visited Bazaar.com without seeing the ad. But for *branded* keyword searches, both the sponsored ad and the organic listing for Bazaar.com typically appear on the same results page. Many users would simply click the free organic link instead. Treating all sponsored clicks as incremental double-counts these users and inflates RoI.

**The opportunity:** A technical glitch unrelated to strategy accidentally suspended Google's sponsored ads for weeks 10–12, while Bing, Yahoo, and Ask continued running normally. This outage functions as a natural experiment — Google becomes the treated group, and the other three platforms serve as controls, unaffected by the shock.

## 🧪 Method

**Data structure:** Platform-week panel — 4 platforms (Google, Bing, Yahoo, Ask) × 12 weeks = 48 observations, tracking average sponsored clicks and average organic clicks per platform per week.

**Design:** Difference-in-Differences (DiD), comparing the change in Google's sponsored clicks before vs. after the outage, relative to the change seen on the unaffected control platforms over the same period.

**Identification assumptions checked:**
- *Parallel trends* — pre-outage, all four platforms track closely together (confirmed visually)
- *Exogeneity* — the glitch was a system failure, not a deliberate strategic decision, so it's uncorrelated with underlying demand shifts
- *No anticipation* — the outage was sudden and unannounced, ruling out pre-emptive behavior changes
- *SUTVA / no spillovers* — branded-keyword searchers rarely switch search engines, so Bing/Yahoo/Ask traffic is unlikely to be contaminated by Google's outage

**Models estimated:**
1. DiD on sponsored clicks — the main causal effect of the ad
2. DiD on organic clicks — captures how much traffic substituted to the free listing
3. DiD on total traffic — a sanity check that the first two results are internally consistent

## 📊 Key Findings

| Step | Estimate | Why it matters |
|---|---|---|
| Naive pre/post (First Difference) | Sponsored clicks fell ~6,123/week | Ignores that competitor platforms were *also* growing over this period — understates the true impact |
| DiD (Sponsored clicks) | **−12,204 clicks/week** | The causal effect, once the common growth trend is netted out |
| DiD (Organic clicks) | +2,293 clicks/week | Substitution: some "lost" sponsored clicks simply moved to the organic listing |
| Net incremental clicks | 12,204 − 2,293 = **9,911/week** | Confirmed independently via the total-traffic DiD |
| Incremental share | **81.2%** | Only this share of sponsored clicks are truly caused by the ad — not the 100% Bob assumed |
| **Corrected RoI** | **241%** | vs. Bob's inflated 320% — still strongly profitable, but a meaningfully different number for budgeting decisions |

## 💡 Recommendations

1. **Retire the 320% figure** — replace it with the DiD-corrected 241% for all future budget and bidding decisions.
2. **Consider lowering bids on pure-brand keywords** — about 19% of sponsored clicks are substitution clicks that would have converted for free via organic search.
3. **Re-validate before cutting non-branded spend** — the substitution effect here is specific to branded queries; on non-branded terms, users are more likely to click a competitor absent a Bazaar ad, so incremental value is likely higher there.
4. **Adopt DiD as the standard evaluation framework** — naive pre/post comparisons systematically overstate RoI by ignoring time trends and substitution effects.

## ⚠️ Limitations
The post-period window is short (3 weeks), and findings apply specifically to branded keywords. Non-branded keyword RoI likely differs, since organic substitution should be weaker when users aren't searching for Bazaar by name.

## 🛠️ Tools
`R` · `dplyr` · `ggplot2` · `lm()` (DiD regression)

## 📌 Notes
Only the compiled PDF report is included here; R Markdown source and data (`did_sponsored_ads.csv`) are not included due to coursework licensing.
