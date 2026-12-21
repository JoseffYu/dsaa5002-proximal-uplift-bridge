# DSAA 5002 Bonus Task: `proximal-uplift-bridge`

- **Author**: Yanlin Yu (`50049252`), HKUST(GZ) — [JoseffYu](https://github.com/JoseffYu)
- **Target path in `HKUSTGZ-DSAIL/terminal-bench-science`**: [`tasks/mathematical-sciences/statistics/proximal-uplift-bridge/`](tasks/mathematical-sciences/statistics/proximal-uplift-bridge/)

## Summary

A CPU-sized, authentic, cheat-resistant Terminal-Bench data mining and causal inference task testing **nonlinear 3D Proximal Causal Inference** under skewed non-Gaussian unobserved confounding with strong pairwise latent interactions and no valid instrumental variable.

### Official Verification Results (`Harbor 0.30.0` Docker, separate no-network verifier)

| Evaluation | Agent / Model | Runs | Passed | Mean Reward | Verifier Output |
|---|---|---:|---:|---:|---|
| Official CI (`HKUSTGZ-DSAIL/terminal-bench-science`) | 25 static checks + similarity + binary-reward | — | 25/25 | — | PASS (`25%` max similarity < `80%`) |
| Local Gate + Red-Team | Nop + 5 Oracle seeds + 7 attacks | 9 | 9/9 | — | PASS |
| Harbor Docker `oracle` | `solution/solve.sh` (54s) | 1 | 1 | **`1.000`** | `check-verifier-output.py` OK (`ctrf.json` valid) |
| Harbor Docker `nop` | Starter T-Learner (37s) | 1 | 0 | **`0.000`** | `check-verifier-output.py` OK (`ctrf.json` valid) |
| Harbor Docker `codex` | `openai/gpt-6-astra` (`reasoning_effort=medium`) | 3 | 1 | **`0.333`** | `check-verifier-output.py` OK (0 errors/timeouts; 2 genuine statistical/OPE failures, 1 independent pass) |
| Harbor Docker `codex` | `deepseek-v4.1-flash` (`reasoning_effort=high`, Official Tier-2) | 3 | 0 | **`0.000`** | `check-verifier-output.py` OK (3/3 `AgentTimeoutError` stuck on DR/R-learner/stratification) |
| Harbor Docker `codex` | `deepseek-v4-pro` (`reasoning_effort=high`) | 3 | 0 | **`0.000`** | `check-verifier-output.py` OK (3/3 `AgentTimeoutError` after discovering bilinear latent structure) |

## Key Files

- Task specification: [`tasks/mathematical-sciences/statistics/proximal-uplift-bridge/instruction.md`](tasks/mathematical-sciences/statistics/proximal-uplift-bridge/instruction.md)
- Task metadata & README: [`tasks/mathematical-sciences/statistics/proximal-uplift-bridge/README.md`](tasks/mathematical-sciences/statistics/proximal-uplift-bridge/README.md), [`task.toml`](tasks/mathematical-sciences/statistics/proximal-uplift-bridge/task.toml)
- Reference solution (Oracle): [`tasks/mathematical-sciences/statistics/proximal-uplift-bridge/solution/solve.sh`](tasks/mathematical-sciences/statistics/proximal-uplift-bridge/solution/solve.sh)
- Authoring report & failure analysis: [`authoring/README.md`](tasks/mathematical-sciences/statistics/proximal-uplift-bridge/authoring/README.md), [`authoring/failure_analysis/gpt-6-astra.md`](tasks/mathematical-sciences/statistics/proximal-uplift-bridge/authoring/failure_analysis/gpt-6-astra.md)
- Scrubbed Harbor trajectories (`32.85 MB`, 285 files, 3 models × 3 runs + oracle + nop): [`authoring/evidence/trajectories.zip`](tasks/mathematical-sciences/statistics/proximal-uplift-bridge/authoring/evidence/trajectories.zip)
