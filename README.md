# Confidence and Budgets under Honest Data Insertions

How much can an adversary hurt classification by adding only correctly labeled examples, given a limit on the number of additions?

[Full text](https://andotheror.github.io/p/confidence-and-budgets-under-honest-data-insertions.pdf) | [Paper page](https://andotheror.github.io/p/confidence-and-budgets-under-honest-data-insertions.html) | [DOI](https://doi.org/10.5281/zenodo.21865850)

## Abstract

A monotone adversary observes an i.i.d. labeled sample and appends correctly labeled examples. Recent work determined the worst-budget expected error but left the prescribed-budget and high-confidence laws open. We prove two sharp advances.

First, for VC dimension $d\geq2$, $n$ clean examples, and exact known budget $m$, the worst-class minimax expected error is at least

$$c\min\\!\left\\{1,\frac dn\left[1+\log\\!\left(1+\frac{\min\\{m,n\\}}{d}\right)\right]\right\\}.$$

Thus exactly $m=n$ honest insertions already realize the full $\Theta(1\wedge(d/n)\log(e+n/d))$ worst-budget penalty. The previous all-learner construction used a much larger budget and gave no interpolation in $m$. The proof introduces reciprocal completion: after a rare disagreement is selected from the clean sample, the adversary draws the missing side from its conditional clean law. The two target orientations then induce exactly the same final multiset while every inserted label remains correct.

Second, we determine the worst-budget PAC sample complexity. At $d=1$ it is $\Theta(\varepsilon^{-1}\log(1/\delta))$, with no insertion penalty at any confidence. At every $d\geq2$ it is

$$\Theta\\!\left(\frac{d\log(1/\varepsilon)+\log(1/\delta)}{\varepsilon}\right).$$

The dimension-one upper bound follows from a new nested-disagreement argument that gives the exact tail $\mathbb{P}\\{\mathrm{err}>\varepsilon\\}\leq(1-\varepsilon)^n$.

## Main results

**Theorem (Budget-resolved lower bound).** For $d\geq2$ and an exact known budget $m$, the worst-class minimax expected error is at least the displayed quantity. The point of the interpolation is that the penalty saturates early: exactly $m=n$ insertions already cost the full worst-budget amount, so the damage is not something that requires an unbounded adversary.

**Reciprocal completion.** The construction is what makes the budget-resolved statement possible. A rare disagreement is selected from the clean sample, and the adversary then draws the missing side from its conditional clean law. Both target orientations induce exactly the same final multiset, and every inserted label is correct, so no learner can tell them apart while the adversary never lies.

**Theorem (High-confidence sample complexity).** At $d=1$ the worst-budget PAC sample complexity is $\Theta(\varepsilon^{-1}\log(1/\delta))$, meaning there is no insertion penalty at any confidence level. At every $d\geq2$ it is $\Theta((d\log(1/\varepsilon)+\log(1/\delta))/\varepsilon)$. This closes the high-confidence question, which the expected-error analyses left open.

**Exact tail at dimension one.** A nested-disagreement argument gives $\mathbb{P}\\{\mathrm{err}>\varepsilon\\}\leq(1-\varepsilon)^n$ exactly, rather than up to constants, which is what removes the insertion penalty at $d=1$.

## Relation to prior work

The model is due to Larsen, Pabbaraju and Shetty. The worst-budget expected-error law, taken as a worst case over both the class and the known finite insertion budget, was established by Mehrotra (arXiv:2608.06337). This paper takes the budget as a parameter rather than worst-casing over it, and adds the high-confidence laws. Both are cited and neither is superseded.

## Keywords

monotone adversary, PAC learning, VC dimension, sample complexity, minimax rates, high-probability bounds, insertion budget, robust learning

## Files

- `main_2026-08-10.pdf`, the paper as first published, with its OpenTimestamps proof `main_2026-08-10.pdf.ots`.
- `supplement_2026-08-10.pdf`, the supplement as first published, with its OpenTimestamps proof `supplement_2026-08-10.pdf.ots`.
- source: `aistats2027.sty`, `main_2026-08-10.tex`, `references.bib`, `supplement_2026-08-10.tex`.
