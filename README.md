# Brian Kam

**Lead Research Engineer · Multimodal RLVR Architecture & Deterministic Verification**

Calgary, AB · Remote | [LinkedIn](https://www.linkedin.com/in/brian-kam-537a2431a) | briank.workmail@gmail.com | English · Cantonese (Fluent)

---

Lead Research Engineer (**English for Machines**), RL Environment Domain Writer (**Mercor**), and Oracle-tier AI Model Evaluator & Humanity's Last Exam Sprint Contributor (**Outlier AI / Scale AI**).

I design and evaluate procedural Reinforcement Learning with Verifiable Rewards (RLVR) environments, deterministic code verifiers (`0` LLM judges), multimodal post-training pipelines (SFT & online GRPO), and adversarial anti-reward-hacking benchmarks for vision-language models.

### Selected Research & Live Benchmarks

- **[Project Laura (`EFM-TR-04`, First Author)](https://github.com/ICodeService4u/english-for-machines/blob/main/reports/04-project-laura-vision-tower-lora-disentanglement.pdf):** *Multi-Turn Blueprint Grounding, Deterministic Process Verification, and Cross-Engine Vision-Tower LoRA Disentanglement on Qwen2.5-VL-7B* — Fine-tuned rank-64 LoRA across 584 vision and decoder tensors (`0.0% → 77.1%` held-out in-domain strict pass across 3,492 synthetic blueprint tasks) and isolated a vLLM Punica serving discrepancy that silently dropped 192 trained vision-tower adapters (`+24.2 pp` strict-pass recovery under unmerged tower-connector serving).
- **[Who Defines the Reward? (Sole Author)](https://github.com/ICodeService4u/english-for-machines/blob/main/reports/who-defines-the-reward.pdf):** *On Delegating Judgment to LLM Graders in Reinforcement Learning* — Position paper analyzing reward specification authority, configurable intermediate-vs-outcome reward profiles, domain lexing, and GRPO within-group normalization dynamics.
- **[EFM AEC-BIM Engineering Benchmark (Kaggle Benchmarks)](https://www.kaggle.com/benchmarks/briankam1001/efm-aec-bim-engineering-audit):** Live zero-judge multimodal engineering leaderboard evaluating frontier VLMs across open-ended code-violation audits, coupled multi-constraint design satisfaction, and stateful switchgear LOTO graph simulation with paired RLVR grading profiles.

### Core Focus Areas

- **Procedural Multimodal RLVR Environments:** Architected parameterized 4K technical-drawing and specification generators across 11 engineering disciplines with progressive difficulty tiers and calibrated multi-document distractor archives.
- **Deterministic Verification (`0` LLM Judges):** Designed standalone compiled Rust verifiers enforcing visual region-of-interest grounding, causal evidence ordering, unknown-count (`0..N`) structured audits, coupled constraint satisfaction, and stateful topological graph simulation.
- **Multimodal Post-Training & Serving Parity:** Built end-to-end LoRA SFT and online GRPO training pipelines for open-weight VLMs, including token-level PyTorch-vs-vLLM log-probability parity gates and vision-tower gradient verification.
- **Automated Static QA & Anti-Reward-Hacking CI:** Specified adversarial test gates verifying deterministic replay, visual legibility, non-compensatory safety gates, anti-hedging enforcement, and zero prompt or answer leakage prior to release.

---

*Note: Production task generators and commercial RLVR training suites are proprietary IP maintained in private repositories (`English for Machines`: [github.com/ICodeService4u/english-for-machines](https://github.com/ICodeService4u/english-for-machines)).*
