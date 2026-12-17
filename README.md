# JEPA-CRYPT — Public Benchmarks

Public benchmark results for **JEPA-CRYPT** (128-bit end-to-end encrypted world models) evaluated on the official public **Push-T** robotics physics benchmark (`swm/PushT-v1`, 50 episodes, `CEMSolver`) against published plaintext baselines.

> **Scope:** Public benchmark results and graphics only. No source code, model architecture specifications, training recipes, or cryptographic implementation details are published in this repository.

---

## 1. Official Public Push-T Control Benchmark (`swm/PushT-v1`)

All models are evaluated under the official Push-T planning protocol (`swm/PushT-v1`, 50 evaluation episodes, `seed = 42`, `goal_offset = 25`, `CEMSolver` with 300 samples, 30 iterations, top-30 elites, horizon 5, action block 5) using the public `quentinll/lewm-pusht` dataset and pretrained reference baseline.

![JEPA-CRYPT Official Public Push-T Control Benchmark](assets/pusht_benchmark_hero.png)

| Model | Execution Mode | Server Predictor Params | Bootstraps | 1-Step MSE (↓) | 5-Step Rollout nMSE (`c3 / c1`, ↓) | **Official Push-T Success Rate** | 50-Ep Eval Time |
|---|---|---:|---:|---:|---|---:|---:|
| **PLDM** *(published)* | Plaintext | — | N/A | — | — | `78.0%` | — |
| **DINO-WM** *(published)* | Plaintext | — | N/A | — | — | `92.0%` | — |
| **LeWorldModel** *(published / repro)* | Plaintext | `11.74M` | N/A | `0.0074` | `0.0351 / 0.0369` | `96.0% ± 2.8%` *(repro: `92–98%`)* | `44.8s` |
| **JEPA-CRYPT — Standard** | **128-bit FHE** | `6.96M` (`1.7×` smaller) | **`0`** | `0.0094` | `0.0401 / 0.0508` | **`98.0%` (`49/50`)** | `24.1s` |
| **JEPA-CRYPT — Compact** | **128-bit FHE** | **`4.66M`** (`2.5×` smaller) | **`0`** | `0.0114` | `0.0459 / 0.0533` | **`100.0%` (`50/50`)** | **`19.9s`** |

*Note: A 1–3 episode difference on a 50-episode benchmark lies within standard binomial and sampling variance (`±2.8%`). The headline result is matching published plaintext state-of-the-art accuracy under 128-bit encryption at up to `2.5×` smaller server size.*

---

## 2. Held-Out Physics Prediction & Multi-Step Rollout Accuracy

Evaluated on 1,024 held-out Push-T validation trajectories across both 1-step dynamics prediction and 5-step open-loop rollouts.

![JEPA-CRYPT Held-Out Push-T Physics Prediction & Multi-Step Rollout Error](assets/rollout_accuracy_overview.png)

---

## 3. 128-Bit Encrypted Verification & Blind Planning

Verified end-to-end on real held-out Push-T states and 10D action sequences with **zero plaintext states, actions, or goals exposed to the server** and **zero bootstrapping**.

![JEPA-CRYPT 128-Bit End-to-End Encrypted Verification Scorecard](assets/encrypted_verification_scorecard.png)

| Verified Model | Security Level | Bootstraps | Encrypted vs. Plaintext Cosine | Max Absolute Error | Blind Encrypted Anomaly Ratio (VoE) | Blind 16-Candidate MPC Agreement |
|---|---|---:|---:|---:|---:|---:|
| **JEPA-CRYPT — Standard** (`6.96M`) | 128-bit | **`0`** | **`1.000000000000`** | `2.71 × 10⁻⁸` | **`210.0×`** (`rel_err = 2.88 × 10⁻⁹`) | **`16/16` (`100%`, `ρ = 1.0000`)** |
| **JEPA-CRYPT — Compact** (`4.66M`) | 128-bit | **`0`** | **`1.000000000000`** | `3.84 × 10⁻⁸` | **`166.4×`** (`rel_err = 8.21 × 10⁻⁹`) | **`16/16` (`100%`, `ρ = 1.0000`)** |

---

## 4. Machine-Readable Summary

See [`benchmarks.csv`](benchmarks.csv) for the summary table in CSV format.

## References

- **Push-T Environment & Evaluation Protocol:** `stable-worldmodel` (`swm/PushT-v1`)
- **Public Dataset & Pretrained Plaintext Baseline:** `quentinll/lewm-pusht` (*LeWorldModel*)
