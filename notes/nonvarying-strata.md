# Which stratum the Prym eigenform curves sit in, and whether it is varying

This note records literature only. It measures and proves nothing. Dates are 2026-12-11.

## Strata

| Source (archived) | Curves | Stratum | Verdict |
| --- | --- | --- | --- |
| omega-ed6-h1plus-measure, prym-omega-ed6-h1plus | Prym eigenform curves ΩE_D(6), genus 4 | H(6)^even | nonvarying |
| prym-eigenform-pipeline-d12 | Prym eigenform curves ΩE_D(4), D = 12, genus 3 | H(4)^odd | nonvarying |

Spin parity. Möller (arXiv:1111.2624, Prop. 2.2) proves h^0(X, O_X(3P)) = 2, which places ΩE_D(6) ⊂ H(6)^even. Möller (arXiv:1111.2624, Lemma 2.1) and Lanneau–Nguyen (arXiv:1111.2299, Remark 1.2) place ΩE_D(4) ⊂ H(4)^odd, since W_D(4) is disjoint from the hyperelliptic locus by that lemma, via Kontsevich–Zorich's classification of H(4).

The index README writes ΩE_5(6). The sources write ΩE_D(6), with D a discriminant, so read that as ΩE_D(6).

## What Chen (arXiv 2612.17279) says

Chen, "Nonvarying and varying strata of Abelian differentials" (dated 2026-12-09), defines a stratum as nonvarying when all Teichmüller curves in it have the same area Siegel–Veech constant. By Eskin–Kontsevich–Zorich [EKZ14, Theorem 1] that constant and the sum L of Lyapunov exponents determine each other.

Its Theorem 1.1 says that for g ≥ 6 every nonhyperelliptic connected component is varying. That matches the statement "from genus 6 up, every stratum that is not hyperelliptic is varying". The paper does not classify H(4)^odd or H(6)^even itself. Section 1.1 says that for g ≤ 5 the varying and nonvarying strata were already settled by Chen–Möller [CM12, Theorems 1.1–1.3] and Yu–Zuo [YZ13], and Corollary 1.6 relies on that. The paper does not mention Prym loci.

So the nonvarying verdict for our two strata comes from Chen–Möller (arXiv 1104.3932):

- H(4)^odd: Theorem 1.1 (every genus 3 stratum except the principal one is nonvarying). L = 8/5.
- H(6)^even: Theorem 1.2. L = 14/7 = 2.

## Consistency with the sources

- Genus 3: 1 + 2/5 + 1/5 = 8/5, the Chen–Möller value for H(4)^odd. This matches prym-eigenform-pipeline-d12.
- Genus 4: 1 + 4/7 + 2/7 + 1/7 = 14/7, the Chen–Möller value for H(6)^even. The 1/7 is the H^- exponent recorded in prym-omega-ed6-h1plus. This is a consistency check on the candidate 4/7, 2/7 split, not a proof of it.

## What this does and does not give

Because both strata are nonvarying, every Teichmüller curve in them, including each Prym eigenform curve, has the same L (and the same area Siegel–Veech constant). One curve can stand in for the others for that sum only.

It does not say how L splits into individual exponents. For ΩE_D(6), Möller (arXiv:1111.2624, §5, Prop. 5.1) fixes only the H^- (Prym) exponents at {1, 1/7}, so the H^+ pair is constrained only by λ1⁺ + λ2⁺ = 6/7. Yu–Zuo (arXiv:1203.6053) computes Harder–Narasimhan (Weierstrass) slopes, not individual Lyapunov exponents, and ΩE_D(6) is not algebraically primitive (trace field Q(√D) of degree ≤ 2 < 4; McMullen 2006). By Eskin–Kontsevich–Möller–Zorich (Geom. Topol. 2018), HN partial sums give lower bounds for (λ1⁺, λ2⁺), not equality.

So the literature does not establish the 4/7, 2/7 split for ΩE_D(6). Keeping `promote_ready = false` is justified on literature grounds as well as computational ones.

## Numerics (evidence only)

Exact Rauzy–Veech induction was run along the Teichmüller flow on Lanneau–Nguyen Model A surfaces (arXiv:1802.04879, Prop. 2.2), computed exactly over Q(√D), with an exact H± split. For each D = 8, 12, 13, 17 there were 40 runs of T ≈ 1000 and 10 runs of T ≈ 4000, and for D = 8 there were 176 further runs of T ≈ 2000 (one of them hit a step cap at T ≈ 1352 and is kept; dropping it changes nothing). The revised estimates drop the first 300 time units of each run as burn-in and pool all runs of that D, weighting each run by its usable time. Each ±1 SE is the larger of a bootstrap over trajectories and the batch-means SE from blocks of length 250. The split column gives (λ1⁺ − λ2⁺ − 2/7)/SE, which is 0 if (λ1⁺, λ2⁺) = (4/7, 2/7).

| D | λ2⁻ | λ1⁺ | λ2⁺ | λ1⁺ + λ2⁺ | λ1⁺/λ2⁺ | split in SE |
| --- | --- | --- | --- | --- | --- | --- |
| 8 | 0.1432 ± 0.0007 | 0.5741 ± 0.0010 | 0.2815 ± 0.0010 | 0.8556 ± 0.0014 | 2.039 ± 0.007 | +5.3 |
| 12 | 0.1480 ± 0.0021 | 0.5881 ± 0.0024 | 0.2761 ± 0.0024 | 0.8643 ± 0.0036 | 2.130 ± 0.016 | +8.1 |
| 13 | 0.1397 ± 0.0018 | 0.5901 ± 0.0020 | 0.2675 ± 0.0023 | 0.8576 ± 0.0030 | 2.206 ± 0.017 | +12.4 |
| 17 | 0.1462 ± 0.0019 | 0.5823 ± 0.0020 | 0.2795 ± 0.0023 | 0.8618 ± 0.0032 | 2.084 ± 0.014 | +5.9 |

The ratio 4/7 : 2/7 would be 2. The SEs of the ratios are from the bootstrap only. λ1 = 1 is reproduced to within 0.0003 (1.00006 to 1.00021). λ1 = 1 and λ2⁻ ≈ 1/7 ≈ 0.1429 reproduce Möller, and the plus-part sum matches 6/7 ≈ 0.8571; for D = 12 these sanity checks are marginal, with λ2⁻ about +2.5 SE from 1/7 and the sum about +2.0 SE from 6/7. For D = 12, 13, 17 the split is away from 4/7 ≈ 0.5714 and 2/7 ≈ 0.2857. D = 8 is close to 4/7, 2/7 but not at it (about 5.3 SE on the split). This suggests that the plus-part split depends on D, which nonvarying allows, since it fixes only the sum.

Caveats:

- The errors from separate runs and blocks look close to Gaussian. On blocks of length 250 the kurtosis is between 2.4 and 3.3, and the lag-1 autocorrelation between consecutive blocks is between −0.15 and 0.09. The bootstrap, median-of-means and 10% trimmed estimates agree with the block means to within 0.001. Comparing the T ≈ 1000 and T ≈ 4000 runs with the same estimator, no finite-time bias was found: every difference is within 1.5 SE.
- The order of real multiplication was checked exactly: disc(R) = D for all four surfaces, where R is the ring of elements of Q(√D) that preserve the Prym lattice. The discriminants 8, 12, 13, 17 are fundamental, and the intersection form on the Prym part is 2J ⊕ 2J, polarization type (2,2) (Lanneau–Nguyen, arXiv:1802.04879, proof of Prop. 2.2).
- The gluings were read off Lanneau–Nguyen's figure (arXiv:1802.04879, Fig. 1) and then checked computationally.
- This is evidence only. `promote_ready` stays false. The weaker claim supported here is that the split appears to depend on D.

The code and logs are not in this repo. They are on Prym's box at `/workspace/prym-lyapunov-plus/`.

### Lagrangian/Grassmannian framing

The Kontsevich–Zorich cocycle preserves the intersection form on H^1, so it is symplectic and its Lyapunov spectrum is symmetric, λ_j = −λ_(2g−j+1) (Eskin–Kontsevich–Zorich, arXiv:1112.5872, §1; Forni–Matheus–Zorich, arXiv:1112.0370, §3.1). The unstable Oseledets bundle, spanned by the directions with positive exponents, is isotropic (Forni–Matheus–Zorich, arXiv:1112.0370, §3.2), and when it has dimension g it is Lagrangian. Eskin–Kontsevich–Zorich use this: for a generic Lagrangian subspace L, the sum λ1 + ⋯ + λ_g is the growth rate of the Hodge norm of L, and it equals the average of the curvature Λ of the determinant line bundle Λ^g H^(1,0) (arXiv:1112.5872, §3.2, Background Theorem of Kontsevich and Forni). Forni–Matheus–Zorich extend the sum formula to invariant subbundles (arXiv:1112.0370, §3.3, Corollary 3.5).

On ΩE_D(6), H1⁺(X, R) is a 4-dimensional symplectic subspace, and the cocycle restricted to it has spectrum λ1⁺ ≥ λ2⁺ ≥ −λ2⁺ ≥ −λ1⁺ with λ1⁺ + λ2⁺ = 6/7, while the individual values are unknown (Eskin–Matheus, arXiv:1210.2157, §3). So λ1⁺ is the growth rate of a generic line in H⁺, and λ1⁺ + λ2⁺ is the growth rate of a generic 2-plane in H⁺, Lagrangian or not. The computation tracks exactly these volumes in its exact integer frames: the slope of the log-volume of the first frame vector in H⁺ gives λ1⁺, and the slope of the log-volume of the first two frame vectors gives λ1⁺ + λ2⁺.

This places the split in the Grassmannian of 2-planes in H⁺, but it does not decide it: the sum λ1⁺ + λ2⁺ is fixed at 6/7, and no such formula is used here for λ1⁺ itself.
