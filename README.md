# Teichmüller computational notes

An index of seven small, separate repositories on Lyapunov exponents of Prym / Teichmüller curves. They were folded here so there is one front door. Each source repository is archived (read-only) and stays as the record. Nothing was copied out of them and nothing was deleted.

This index makes no claims of its own. The "4/7, 2/7" split for ΩE_5(6) is a candidate from the literature (Yu–Zuo, Möller, Eskin–Kontsevich–Zorich). The sources describe it as a candidate that is not measured or proved here. Read each source's own README and NON_CLAIMS for its scope.

## Sources

Each row gives the source, one line on what it holds, and the last commit before it was folded (link and sha).

| Source (archived) | What it holds | Last commit at fold |
| --- | --- | --- |
| [omega-ed6-h1plus-measure](https://github.com/HeywoodGeblomi/omega-ed6-h1plus-measure) | Measure-average engine for λ1⁺, λ2⁺ on H1⁺ of ΩE_5(6). Candidate 4/7 + 2/7. `promote_ready = false`. | [`b7c4a7a`](https://github.com/HeywoodGeblomi/omega-ed6-h1plus-measure/commit/b7c4a7a56595eb26f26324318613f3c61fe53a28) |
| [omega-ed6-uniqueness-lemma](https://github.com/HeywoodGeblomi/omega-ed6-uniqueness-lemma) | Uniqueness lemma for the path-local 2:1 splitting (4/7, 2/7). Not a measurement of the global average. | [`b308655`](https://github.com/HeywoodGeblomi/omega-ed6-uniqueness-lemma/commit/b308655d765fbe8fa43038fb0bcdee9d8f9ea759) |
| [a-to-ratio-check](https://github.com/HeywoodGeblomi/a-to-ratio-check) | Core-only Lean 4 check of the stored matrices A and M_plus (r = s², ρ = s³). | [`a059644`](https://github.com/HeywoodGeblomi/a-to-ratio-check/commit/a05964499e29adef50579647213075b8f24b8317) |
| [a-to-ratio-lean](https://github.com/HeywoodGeblomi/a-to-ratio-lean) | Lean 4 toy proof of an exact 2:1 growth ratio, with a sign-choice caveat. | [`c9bc7a4`](https://github.com/HeywoodGeblomi/a-to-ratio-lean/commit/c9bc7a40a1e6e63f44ab0963dfdbe4f33e0c61be) |
| [prym-omega-ed6-h1plus](https://github.com/HeywoodGeblomi/prym-omega-ed6-h1plus) | Computational note and artefacts on recurrent 2:1 anisotropy on closed geodesics in ΩE_5(6). Conjectural. | [`c3f09f5`](https://github.com/HeywoodGeblomi/prym-omega-ed6-h1plus/commit/c3f09f506f51fcaac5f2fc7e70e4681688fa4f02) |
| [prym-direction-check](https://github.com/HeywoodGeblomi/prym-direction-check) | Preregistered check of whether the recorded 2:1 Prym geodesics double-count unoriented orbits. | [`02f25df`](https://github.com/HeywoodGeblomi/prym-direction-check/commit/02f25dfa77e2e78b9faf3a58438497bf487d5d9e) |
| [prym-eigenform-pipeline-d12](https://github.com/HeywoodGeblomi/prym-eigenform-pipeline-d12) | Computational scaffold for the discriminant-12 Prym eigenform (residual-0 projector, Rauzy evaluation). | [`1624367`](https://github.com/HeywoodGeblomi/prym-eigenform-pipeline-d12/commit/1624367f5e550524413d9d955f634a2e9f013fec) |

## How they relate

- `omega-ed6-h1plus-measure` is the measurement engine. `a-to-ratio-check` reads its `data/kz_along_A.json` at `b7c4a7a`.
- `omega-ed6-uniqueness-lemma` holds the Lean uniqueness lemma and its own A-to-ratio chain.
- `a-to-ratio-lean` is a toy-model Lean proof of the same 2:1 ratio, with a sign-choice caveat.
- `prym-omega-ed6-h1plus` is the older note (August 2026). `prym-direction-check` reads it at `c3f09f5` through the GitHub API.
- `prym-eigenform-pipeline-d12` is a separate discriminant-12 scaffold.

## Licenses

The MIT license in this repository covers this index only. It does not change the license of any source. Each source keeps its own terms. Some of them carry their own `LICENSE` file and some have none, so check the source before reusing anything from it.
