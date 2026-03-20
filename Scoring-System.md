# Scoring System

WinPosture calculates a **0–100 security score** that summarizes your system's posture into a single number. This page explains exactly how that number is derived and what it means.

---

## How It Works

The scoring model is subtractive — it starts at 100 and deducts points for each failed or warned check, weighted by severity. Think of it like a driving test: you start with a perfect score and lose points for each mistake, with dangerous mistakes costing more than minor ones.

### Deduction Table

| Outcome | Severity | Points Deducted |
|---------|----------|-----------------|
| FAIL | CRITICAL | −15 |
| FAIL | HIGH | −10 |
| FAIL | MEDIUM | −5 |
| FAIL | LOW | −2 |
| WARN | CRITICAL | −7 |
| WARN | HIGH | −5 |
| WARN | MEDIUM | −2 |
| WARN | LOW | −1 |
| WARN | INFO | 0 |
| PASS | any | 0 |
| INFO | any | 0 |
| ERROR | any | 0 |

WARN deductions are calculated as `floor(FAIL deduction / 2)` for the corresponding severity.

The final score is clamped to the range `[0, 100]` — it can never go negative or above 100.

---

## Grade Scale

| Score Range | Grade | Label | What It Means |
|-------------|-------|-------|---------------|
| 90–100 | **A** | Excellent | System is well-hardened with minimal or no issues |
| 80–89 | **B** | Good | Solid configuration with a few areas to improve |
| 70–79 | **C** | Fair | Passing, but several findings need attention |
| 60–69 | **D** | Poor | Significant security gaps present |
| 0–59 | **F** | Critical | Serious misconfiguration — immediate remediation needed |

The passing threshold for exit codes is **70** (grade C or above). A score below 70 causes `winposture` to exit with code `1`.

---

## What Affects the Score (and What Doesn't)

**Affects the score:**
- FAIL results — weighted by severity (CRITICAL costs the most)
- WARN results — half the deduction of a FAIL at the same severity level

**Does NOT affect the score:**
- PASS results — no deduction
- INFO results — informational inventory data (startup programs, OS version, etc.)
- ERROR results — checks that couldn't complete (e.g., access denied without admin)

This means running without admin privileges will generally produce a *higher* score than running with admin, because admin-only checks that would have failed are skipped entirely (recorded as INFO). The score reflects what was actually tested, not what was skipped.

---

## Per-Category Scores

The HTML report breaks the overall score down by category. Each category gets its own independent 0–100 score, calculated the same way — start at 100, deduct based on that category's FAIL/WARN results only.

This helps identify which areas need the most work. A system might score 85 overall but have a 40 in "Patching" — the category breakdown surfaces that immediately.

---

## Score Examples

Here are some example scenarios to build intuition for how the scoring works:

**Scenario: Clean machine, everything passing**
No deductions → Score: **100 (A)**

**Scenario: Defender real-time protection off**
One CRITICAL FAIL (−15) → Score: **85 (B)**

**Scenario: Firewall disabled on all three profiles**
Three HIGH FAILs (−10 × 3 = −30) → Score: **70 (C)**

**Scenario: No updates in 60+ days, no AV, firewall off, SMBv1 enabled**
CRITICAL FAIL ×3, HIGH FAIL ×3 → at least −75 → Score: **25 (F)**

**Scenario: Mostly good, a few warnings**
Four MEDIUM WARNs (−2 × 4 = −8) → Score: **92 (A)**

---

## Customizing the Score via Profiles

Custom profiles can influence the score in two ways:

1. **Disabling checks** — Removed checks produce no results and no deductions. Use this for checks that genuinely don't apply to your environment.

2. **Severity overrides** — Changing a check's severity changes its deduction weight. Downgrading a check from HIGH to LOW means a failure costs −2 instead of −10.

See the [Usage Guide](Usage-Guide#custom-profiles) for profile configuration details.

---

## Design Rationale

A few deliberate choices behind the scoring model:

- **Subtractive rather than additive** — You start secure and lose points for problems. This avoids the question of "how many points is a passing check worth?" and keeps the math simple.
- **WARN costs less than FAIL** — Warnings represent configurations that aren't ideal but aren't actively dangerous. They still contribute to the score to encourage improvement, but at half the weight.
- **ERROR doesn't penalize** — If a check couldn't run (access denied, timeout, missing cmdlet), it would be unfair to dock points. The error count is reported separately so you know to rerun with admin.
- **No partial credit** — A check either passes, fails, or warns. This keeps results binary and actionable: either you need to fix it or you don't.
