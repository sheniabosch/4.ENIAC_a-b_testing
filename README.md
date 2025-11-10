# 4.ENIAC_a-b_testing
Case Study – Eniac’s A/B Test (Completed)

Objective: Designed and analyzed an A/B test to improve the homepage “SHOP NOW” button CTR at Eniac, using real user feedback and experimental rigor.
Project Goal: Tested 4 button variants (original + 3 UX-redesigned) to lift click-through rate from ~2% while preserving downstream user experience—no aggressive sales pressure.
Key Achievements:
Ran a 4-arm A/B test over 7 days (Oct 13–20, 2021) with 50,061 total visits.
Chose CTR as primary metric; tracked secondary signals: bounce rate, time-on-page, add-to-cart rate.
Applied chi-square test on click counts vs. visits → rejected null for Variant C (p < 0.01).
Recommended Variant C (“Browse Collections” + teal gradient) → projected +0.8% CTR lift = ~400 extra clicks/day.

Focus: Full-cycle experiment design—from hypothesis to statistical validation—because data beats design debates.

Steps Completed:
🧩 Explored raw experiment data (visits, clicks per variant)
🧩 Performed chi-square test of independence on contingency table


Experiment Design Summary:

Variants: Yes, included all 4 (A=control, B/C/D=test)
Business Value: Higher CTR → more qualified traffic → increased conversion & revenue
Primary Metric: Click-Through Rate (CTR)
Secondary Metrics: Bounce rate, session duration, add-to-cart rate
Hypotheses:
H₀: No difference in CTR across variants
H₁: At least one variant has higher CTR

Significance Threshold: α = 0.05
MDE: 0.5% absolute lift (25% relative)
Tooling: Used A/B Tasty — no custom dev needed
