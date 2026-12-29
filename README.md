# WSL_Programmatic_Skweak (S validation failed - help wanted)

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `not_applicable (label model)` |
| Learning paradigm (method) | weakly_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke (fitted here) |
| S verdict | **fail**, seed repeats 0/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

> **Status: S validation failed.** In our short first-pass check this model did not converge, or did not beat
> the trivial reference below. The code and the result are published so that the attempt is visible; this is
> not yet a working reference implementation.

## What failed

- Verdict: **fail** - not above majority vote
- test accuracy (binary): **0.6737** (reference: 0.7272)
- Our setup is a small, simplified benchmark with a fixed budget and no tuning (see the docstring of the
  script in `code/`), so the cause may be our simplification rather than the method.

## Help wanted: making it converge

Have you trained this model successfully, or can you see what our setup is missing? We would be glad to hear
from you. Please open an **issue** or a **pull request** with:

- the settings (learning rate, schedule, batch size, number of steps) or code changes that made it converge,
- the data you used and the result you obtained,
- any known pitfalls of the method.

Contributions that reach a pass will be credited in this README.

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | fitted on the normal training data (no gradient training) |
| Data | Crop36 Fashion binary task, R18 features, 10 synthetic LFs + 100-crop dev set |
| Verdict | **fail** - not above majority vote |
| Metric | test accuracy (binary) = **0.6737** (reference: chance / trivial baseline = 0.7272) |
| Compute | 0.0 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 0/4 pass |


## Notes

skweak (Lison et al. 2021) aggregation for non-sequential data: naive-Bayes generative model with a full emission table per LF (vote in {-1, abstain, +1} given the class, abstains modelled), initialised from majority-vote posteriors, EM 50 iterations; 7333 unlabelled / 1851 test crops; given LFs: coverage 0.47, accuracies 0.44-0.81; end model on 7333 crops with votes; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/wsl_prog.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/wsl_prog.py --model skweak
python - <<'EOF'
import json; print(json.load(open("runs/wslb_skweak/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
