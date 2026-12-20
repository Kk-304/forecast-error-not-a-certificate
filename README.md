# Forecast Error Alone Cannot Size a Fixed-Point Datapath for Chaotic Time-Series Surrogates

**Kushagra Kishore** · NeurIPS 2026 Workshop TS-LIMITS · **Spotlight**

[Paper (PDF)](paper.pdf) · [Poster (PDF)](poster.pdf) · [NeurIPS page](LINK) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Kk-304/forecast-error-not-a-certificate/blob/main/quantization_vs_chaos.ipynb)

![A screened-out reservoir looks fine on forecast error and Lyapunov exponent but its long-run marginal has collapsed](figures/fig1_motivating.png)

*Same architecture, two seeds, full precision. Seed 1 (centre) has competitive one-step error, a near-correct Lyapunov exponent and a butterfly-shaped attractor over the first 6,000 steps, but over 40,000 steps its |x| marginal collapses onto a spike. Seed 2 (right) keeps the climate.*

## In short

Chaotic-system surrogates get squeezed into fixed-point hardware, and word length is usually chosen by sweeping precision and watching one-step forecast error. That procedure can't tell you where to stop.

On twelve Lorenz-63 echo state networks:

- **The climate breaks, the forecast error doesn't notice.** Closed-loop climate fidelity is measurably distorted in the median from 20 total bits and lost for most reservoirs at 18. One-step RMSE rises smoothly through both points with no knee or feature.
- **The choice of threshold is arbitrary, and it matters.** Depending on the RMSE accept threshold, the same curve licenses anywhere from 22 to 14 bits, a 2.0× to 4.9× reduction in an arithmetic-cost proxy. At 15 bits it claims 4.27× for models that have all lost the climate.
- **A calibrated criterion gives a stable answer.** A closed-loop distributional test, calibrated against 200 draws of its own sampling noise, gives a 22-bit budget (1.99×) for any tolerance from its noise floor up to 0.5.
- **Each model needs its own check.** Per-reservoir budgets range from 18 to 31 bits, and five of twelve are non-monotone.
- **Only one combination sees the transition.** In a 2×2 factorial (teacher-forced vs closed-loop, pointwise vs distributional), only the closed-loop distributional comparison detects it. Forecast quality ranks which reservoirs are fragile but supplies no threshold.
- **QAT doesn't help here.** One-step readout quantization-aware training recovers no additional word length; it lowers survival wherever post-training quantization kept anything.

![One-step RMSE vs climate distance across word lengths](figures/fig2_sweep.png)

*Top: one-step RMSE (red) rises smoothly; median climate distance (blue) crosses the tolerance and collapses. Dashed: survival tolerance 0.4; dotted: 99th percentile of the metric's own noise null. Bottom: mean largest Lyapunov exponent (tangent proxy).*

## Setup

- **System:** Lorenz-63, RK4, Δt = 0.02, 15,000 training and 10,000 held-out samples
- **Model:** echo state network, N = 300, spectral radius 1.2, quadratic ridge readout (following Pathak et al., 2017)
- **Quantization:** simulated fixed-point Q(8.n), swept from 31 to 11 total bits, post-training
- **Climate metric:** symmetrized marginal Wasserstein-1 over 40,000-step closed-loop rollouts, calibrated against a 200-draw noise null; checked against a sliced-Wasserstein joint criterion (rank correlation 0.999)
- **Reservoirs:** seeds 1–15 screened at full precision; 12 retained

## What's in this repo

```
paper.pdf                     camera-ready workshop paper
poster.pdf                    TS-LIMITS poster
quantization_vs_chaos.ipynb   all experiments, with outputs
figures/                      figures from the notebook
requirements.txt
```

## Reproducing the results

```bash
pip install -r requirements.txt
jupyter notebook quantization_vs_chaos.ipynb
```

Or open it in Colab with the badge above. Run top to bottom. Everything runs on CPU in double precision; the full notebook takes roughly 2.5 hours for 12 reservoirs. The notebook keeps its outputs, so you can read every number without running it.

Where each result comes from:

| Notebook section | Paper |
|---|---|
| §4b noise floor from disjoint segments | Table 5 |
| §5 seed screening, §5b motivating figure | Table 9, Figure 1 |
| §6 post-training quantization sweep, §9 cost proxy | Table 1, Table 2 |
| §8 one-step readout QAT and full-precision control | Section 5.6, Table 10 |
| §10B noise null for the actual comparison | Table 4, Section 5.3 |
| §10A per-reservoir minimum word length | Table 6, Figure 3 |
| §10C Lyapunov proxy over the full rollout | Table 7 |
| §11 2×2 factorial (driving mode × metric) | Table 3, Section 5.4 |
| §12 joint sliced-Wasserstein criterion | Table 8 |
| §13 paper figures | Figures 2 and 3 |

Quantization is simulated: values are snapped to the fixed-point grid, but products accumulate in double precision and the squared feature block is not re-quantized, so a physical implementation would fail no later than these estimates.

## Citation

```bibtex
@inproceedings{kishore2026forecast,
  title     = {Forecast Error Alone Cannot Size a Fixed-Point Datapath for Chaotic Time-Series Surrogates},
  author    = {Kishore, Kushagra},
  booktitle = {NeurIPS 2026 Workshop on Generalization for Time Series in Tight Settings: Latency, Inference, Memory, prIvacy and Sustainability (TS-LIMITS)},
  year      = {2026}
}
```

## License

Code released under the MIT License. Paper and poster © 2026 Kushagra Kishore.
