# Which stratum the Prym eigenform curves sit in, and whether it is varying

This note records literature only. It measures and proves nothing. Dates are 2026-12-11.

## Strata

| Source (archived) | Curves | Stratum | Verdict |
| --- | --- | --- | --- |
| omega-ed6-h1plus-measure, prym-omega-ed6-h1plus | Prym eigenform curves ΩE_D(6), genus 4 | H(6)^even (spin parity from Möller, as recorded in the source) | nonvarying |
| prym-eigenform-pipeline-d12 | Prym eigenform curves ΩE_D(4), D = 12, genus 3 | H(4)^odd | nonvarying |

The index README writes ΩE_5(6). The sources write ΩE_D(6), with D a discriminant, so read that as ΩE_D(6).

## What Chen (arXiv 2612.17279) says

Chen, "Nonvarying and varying strata of Abelian differentials" (dated 2026-12-09), defines a stratum as nonvarying when all Teichmüller curves in it have the same area Siegel–Veech constant. By Eskin–Kontsevich–Zorich [EKZ14, Theorem 1] that constant and the sum L of Lyapunov exponents determine each other.

Its Theorem 1.1 says that for g ≥ 6 every nonhyperelliptic connected component is varying. That matches the statement "from genus 6 up, every stratum that is not hyperelliptic is varying". The paper does not classify H(4)^odd or H(6)^even itself. Section 1.1 says that for g ≤ 5 the varying and nonvarying strata were already settled by Chen–Möller [CM12, Theorems 1.1–1.3] and Yu–Zuo [YZ13], and Corollary 1.6 relies on that. The paper does not mention Prym loci.

So the nonvarying verdict for our two strata comes from Chen–Möller (arXiv 1104.3932):

- H(4)^odd: Theorem 1.1 (every genus 3 stratum except the principal one is nonvarying). L = 8/5.
- H(6)^even: Theorem 1.2. L = 14/7 = 2.

## Consistency with the sources

- Genus 3: 1 + 2/5 + 1/5 = 8/5, the Chen–Möller value for H(4)^odd. This matches prym-eigenform-pipeline-d12.
- Genus 4: 1 + 4/7 + 2/7 + 1/7 = 14/7, the Chen–Möller value for H(6)^even. The 1/7 is the H^- exponent recorded in prym-omega-ed6-h1plus. This matches the recorded 4/7, 2/7 split.

## What this does and does not give

Because both strata are nonvarying, every Teichmüller curve in them, including each Prym eigenform curve, has the same L (and the same area Siegel–Veech constant). One curve can stand in for the others for that sum only.

It does not say how L splits into individual exponents. The 4/7 and 2/7 still rest on Yu–Zuo and Möller, as the source READMEs state. `promote_ready` stays false for any computed claim about them.
