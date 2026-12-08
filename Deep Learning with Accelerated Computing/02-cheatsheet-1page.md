# Deep Learning with Accelerated Computing — 1-Page Exam-Morning Cheat Sheet (CO1–CO3)
**Exam:** Thu, Dec 17, 2026 · 10:00–11:30 AM · 45 Marks (15/CO) · Descriptive

---

## CO1 · The Deep Learning System as a Whole (15M)
* **DLAC Covenant:** *"A speedup you did not profile is a rumour."*
* **VisionPort Stack & Trace:** `Client → API Gateway → Preprocess (decode/letterbox/CHW) → Triton Inference Server (Dynamic Batcher) → TensorRT Engine (.plan) → GPU Kernel → Postprocess (NMS) → JSON Boxes`.
* **6 Codebase Pieces:** Data pipeline · Architecture · Training loop · Eval harness · Optimisation script (ONNX→TRT) · Triton `config.pbtxt`.
* **Training vs Inference:** Training = Fwd + Bwd + Optimizer states + Activations (high VRAM, large batch, throughput). Inference = Fwd only (low VRAM, `p99` latency, throughput/$, power, FP16/INT8/INT4).
* **GPU Economics:** **H100** (Hopper, 80GB, FP8, $2–8/hr) · **A100** (Ampere, 40/80GB, TF32/BF16, $1–5/hr) · **L40S** (Ada, 48GB, FP8, $0.70–3/hr — CV inference value king) · **RTX 4090** (Ada, 24GB, $0.30–1.50/hr).
  $$\text{Throughput/\$} = \frac{\text{img/sec} \times 3600}{\text{\$/hr}} \quad\text{(Rule: VRAM fit → benchmark p99 → highest throughput/\$)}$$
* **Boundaries:** **DLAC** (CV/DL depth, CUDA, TRT/Triton, training scale) · **NLPL/GALE** (LLMs/RAG/PEFT) · **EATM** (Edge/TinyML MCUs).

---

## CO2 · Inference Optimisation (15M)
* **Inference-Cost Equation:** Balance **Latency · Throughput · GPU Memory · Power**.
* **Precision Footprint:** FP32 (`4 B`, 1×) → FP16/BF16 (`2 B`, 2×) → INT8 (`1 B`, 4×) → INT4 (`0.5 B`, 8×).
* **Affine Quantization:** $q = \text{clamp}(\text{round}(x/S)+Z, q_{\min}, q_{\max})$, $\hat{x}=S(q-Z)$. **Per-channel** isolates outlier filters better than **per-tensor**.
* **PTQ vs QAT:**
  * **PTQ:** Post-training calibration set computes $(S, Z)$ (fast, no retrain, slight accuracy loss).
  * **QAT:** Fake-quantize nodes during training + **Straight-Through Estimator (STE)** passes gradients straight through `round()` (recovers FP32 accuracy).
* **Pruning & Distillation:**
  * **Structured pruning** (drop channels/heads) = immediate hardware speedup. **Unstructured** (zero individual weights) = needs 2:4 sparse Tensor Cores.
  * **Distillation:** Student mimics teacher soft labels ($T > 1$) via CE + $T^2\cdot\text{KL}$ loss (e.g., 7B → 1B).
* **Compilation & Batching:** `PyTorch → ONNX → TensorRT` (**kernel fusion** e.g. Conv+BN+ReLU cuts HBM round-trips → 3–6× speedup).
  * **Static** (fixed $B$) · **Dynamic (Triton)** (groups concurrent reqs up to `max_queue_delay_microseconds` → ↑throughput, slight ↑latency) · **Continuous (vLLM)** (iteration-level LLM slot reuse).

---

## CO3 · Training Deep Networks (15M)
* **Autograd:** Dynamic DAG (`define-by-run`), `grad_fn` backward chain, gradients **accumulate** (`+=`) → must `zero_grad(set_to_none=True)`. Custom ops subclass `torch.autograd.Function` (`forward`/`backward`).
* **Optimizers:** **SGD+Momentum** (1 state, great CV generalization) · **AdamW** (2 states, **decoupled** weight decay—not divided by $\sqrt{\hat{v}}$, Transformer default) · **Lion** (1 state, sign-based momentum, half AdamW state VRAM).
* **LR Schedules:** **Warmup** (stabilizes early Adam variance) → **Cosine Annealing** (smooth decay) or **One-Cycle** (up-then-down super-convergence).
* **AMP (`autocast` + `GradScaler`):**
  * FP16 has **5-bit exponent** → small gradients underflow → **needs `GradScaler`** + FP32 master weights. **BF16** has **8-bit exponent** (FP32 range) → no loss scaling needed.
  * **Exact Step Order:** `autocast` forward → `loss / accum` → `scaler.scale(loss).backward()` (outside autocast!) → `scaler.unscale_(opt)` → `clip_grad_norm_` → `scaler.step(opt)` → `scaler.update()` → `zero_grad()`.
  * $\text{Effective Batch} = \text{micro\_batch} \times \text{accum\_steps} \times N_{\text{GPUs}}$.
* **DDP vs DP & Checkpointing:** **DP** = 1 process (Python GIL + GPU-0 bottleneck). **DDP** = 1 process/GPU (`torchrun`), NCCL **All-Reduce** overlapped with backward buckets. Checkpoints save model + optimizer + scheduler + scaler + step + RNG (**full** on rank 0 vs **sharded** per rank for huge models).
