# SemiSL_Generative_TripleGAN

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.observed_attribute` |
| Learning paradigm (method) | semi_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36 R18 features, 10 % labelled |
| Verdict | **pass** - converged, above the reference |
| Metric | test top-1 (36 classes, R18 features) = **0.7391** (reference: chance / trivial baseline = 0.7026) |
| Training loss, first 10 % → last 10 % | 1.83351 → 0.8149 |
| Compute | 0.003 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

Triple-GAN (Li et al. 2017) on R18 features: classifier C, conditional generator G(y, z), discriminator D(x, y); D separates labelled pairs from (G(y,z), y) and (x_u, C(x_u)) pairs (weights 0.5 / 0.5); C: CE + adversarial term (weight 0.3) + CE on generated pairs after 1/2 of the steps (R_P, weight 0.1); 2671 labelled / 26716 crops (R18 features, PCA 50), 4000 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/b8.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/b8.py --model triplegan
python - <<'EOF'
import json; print(json.load(open("runs/semib_triplegan/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
