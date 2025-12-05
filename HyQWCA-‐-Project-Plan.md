## Project plan / Roadmap (HyQCA‑Health, 01.01.2026–31.12.2027)

Legend: `[*] done` · `---*----` you are here · `[ ] planned`

### Overall status
**Timeline:** Jan 2026 — Dec 2027  
**We are here:** `---*----` (move the `*` as you progress)

Jan 2026  ----|----  Jul 2026  ----|----  Jan 2027  ----|----  Jul 2027  ----|----  Dec 2027
           ---*----

### Work packages (WP)

**WP0 — Setup & governance (Month 1–2)**
- [ ] Repo + CI/CD + coding standards
- [ ] Data governance, ethics, documentation templates
- [ ] Definition of success metrics & baseline evaluation protocol

**WP1 — Data pipeline & sensor integration (Month 1–6)**
- [ ] Sensor calibration routines (graphene‑printed capacitive tremor sensors)
- [ ] Data ingestion + preprocessing (sync/resample/filter)
- [ ] Dataset versioning + reproducible splits (subject/session aware if applicable)

**WP2 — Classical preprocessing (DL) (Month 2–10)**
- [ ] CNN/Autoencoder denoising + feature learning
- [ ] Robustness tests to noise/drift
- [ ] Lightweight baselines (logistic/MLP) for sanity checks

**WP3 — Quantum modules (VQE/QAOA) (Month 4–14)**
- [ ] Implement VQE/QAOA blocks (Qiskit + PennyLane)
- [ ] Parameterization + differentiation strategy (parameter-shift / adjoint where possible)
- [ ] Simulator benchmarking + resource reporting (qubits, depth, shots)

**WP4 — Hybrid orchestration (RL scheduler) (Month 8–18)**
- [ ] RL environment + reward definition (latency/accuracy/cost)
- [ ] Online scheduling between GPU and QPU (or simulator)
- [ ] Stress tests: throughput, latency, failure modes

**WP5 — End-to-end prototype & validation (Month 12–22)**
- [ ] Integrated pipeline (preprocessing → quantum → decision)
- [ ] Clinical validation plan execution with partner centers
- [ ] Target check: ROC‑AUC ≥ 0.90 and >5% improvement vs classical-only pipeline

**WP6 — TRL progression & demo (Month 18–24)**
- [ ] TRL3 → TRL5 evidence pack (tests, artifacts, documentation)
- [ ] System demo in relevant environment
- [ ] Release package: docs, configs, reproducibility scripts

### Deliverables (editable list)
- D1: Reproducible benchmark suite + metrics dashboard — [ ]  
- D2: Classical preprocessing module (trained + documented) — [ ]  
- D3: Quantum module library (VQE/QAOA) + examples — [ ]  
- D4: RL scheduler + evaluation report — [ ]  
- D5: End-to-end demo + validation report — [ ]  
- D6: Open-source release (tagged version) — [ ]  
- D7: Publications (≥3) — [ ]  
- D8: Dissertation package (cumulative) — [ ]  
