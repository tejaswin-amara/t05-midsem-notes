# Deep Learning with Accelerated Computing — 1-Page Exam-Morning Cheat Sheet (CO1–CO3)
**Exam:** Thu, Dec 17, 2026 · 10:00–11:30 AM · 45 Marks (3 × 15M Scenarios) · M1-S1 through M3-S12 Verified

---

## CO1 · The Deep Learning System as a Whole (15M)
* **DLAC Covenant:** *"A speedup you did not profile is a rumour."*
* **VisionPort Stack & Shapes:** `JPEG → Gateway → Preprocess (letterbox (640,640,3) HWC → float CHW) → Triton (Dynamic Batch (B,3,640,640), dims:[-1,6]) → TensorRT (.plan, GPU-specific!) → GPU → Postprocess (≥0.50 + NMS) → JSON`.
* **COCO JSON & 3 Artifacts:** `images, categories, annotations [x,y,w,h]`. **`.pt`** (train/resume) ≠ **`.onnx`** (portable graph) ≠ **`.plan`** (GPU-specific fused TRT engine).
* **Training vs Inference:** Training = Fwd+Bwd+Opt+Activations (high VRAM, samples/s). Inference = Fwd only (`inference_mode()`, **`p99`**, **Throughput/$**, Power).
* **GPU Economics & Amdahl:** $\text{Throughput/\$}=\frac{\text{img/s}\times 3600}{\text{\$/hr}}$ (GPU B `2.4M` > GPU A `1.8M img/$`; L40S = CV inference value king). Pipeline `[8,20,4,9,14,5]=60 ms` → 3× GPU only gives `54 ms` (`1.11×`). Check queue/CPU/PCIe for `p50=8ms/p99=190ms`.
* **Boundaries:** **DLAC** (CV/CUDA/TRT/Triton/scale) · **NLPL/GALE** (LLMs/RAG/PEFT) · **EATM** (TinyML MCUs).

---

## CO2 · Inference Optimisation (15M)
* **Cost Equation:** Balance **Latency · Throughput · GPU Memory · Power**.
* **Precision & Affine Quant:** FP32 (`4B`, 7B=28G) → FP16/BF16 (`2B`, 14G) → INT8 (`1B`, 7G) → INT4 (`0.5B`, 3.5G). $q=\text{clamp}(\text{round}(x/S)+Z)$, $\hat{x}=S(q-Z)$ (`x=0.5` on `[-1,1]` UINT8 → `Z=128, q=192, x_hat=0.502`). **Per-channel > per-tensor**.
* **PTQ vs QAT:** **Dynamic PTQ** (FC/RNN) vs **Static PTQ** (calibration set/cache, CNN). If accuracy drops (`95%→90% < 94%`) → **QAT** (fake-quantize + **STE** `d_x_hat/dx=1`).
* **Pruning, Distillation & 5 Recipes:** **Structured** (immediate GPU speedup) vs **Unstructured** (needs 2:4 sparse Tensor Cores). Distillation: $\alpha\text{CE}+(1-\alpha)T^2\text{KL}$. Recipes: Mobile (Quant+Distill) · Auto Vehicle (Struct Prune+Quant+FT) · Medical (Mild Struct Prune+Distill) · IoT Agri (Distill+INT8) · LLM (Quant).
* **TRT & Triton:** `PyTorch → ONNX (parity!) → TRT` (**4 Pillars:** Layer Fusion `Conv+BN+ReLU`, Precision, Auto-Tuning, Memory Reuse). Triton Dynamic auto-enabled when `max_batch_size>1` & no scheduler set (`max_queue_delay_microseconds` = upper bound; skip `preferred_batch_size` unless multi-profile TRT) · vLLM Continuous.

---

## CO3 · Training Deep Networks (`M3-S9`–`M3-S12`, 15M)
* **Autograd (`S9`):** Dynamic DAG (`grad_fn`), `+=` accumulation → `zero_grad(set_to_none=True)`. `MSELoss([10,20,30], [12,18,33]) = 5.6667`. `detach()`, `no_grad()`, `inference_mode()`, custom `autograd.Function`.
* **Optimizers & LR (`S10`):** **SGD+Mom** ($v_t=\beta v_{t-1}+g_t$, $\beta=0.9$, 1 state, CNNs) · **AdamW** (2 states `m,v` + decoupled decay, Transformers) · **Lion** (1 state, half VRAM). Schedules: **Warmup → Cosine / Step / One-Cycle / Reduce-on-Plateau** (val stalls). *4-Step Exam Formula:* Scenario → Optimiser+Schedule → Mechanism → Outcome.
* **3-Way GPU Memory Toolkit (`S11`):** **AMP** (precision VRAM + Tensor Cores: FP16 5-bit needs `GradScaler` + FP32 master weights; BF16 8-bit needs no scaling) · **Gradient Accumulation** ($\text{Eff}=\text{micro}\times\text{accum}\times N_{\text{GPUs}}$, `loss/accum`) · **Gradient Checkpointing** (`checkpoint(fn, x, use_reentrant=False)` recomputes activations in backward to save VRAM at ~20–30% compute cost!).
  * **Exact AMP Order:** `autocast` fwd → `loss/accum` → `scaler.scale(loss).backward()` (outside autocast) → **`scaler.unscale_(opt)` ONCE BEFORE `clip_grad_norm_`** → `scaler.step(opt)` → `scaler.update()` → `zero_grad()`.
* **DDP & Atomic Checkpointing (`S12`):** **DP** = 1 proc (GIL + GPU-0). **DDP** = 1 proc/GPU (`torchrun`, `init_process_group("nccl")`, `LOCAL_RANK`, `DistributedSampler` + **`set_epoch(epoch)`**, overlapped NCCL All-Reduce, `gradient_as_bucket_view=True`). *4-GPU Traffic Signal (`51,200` imgs, `global=256`):* `local=64`, `12,800 imgs/rank`, `200 steps/epoch`. Rank 0 saves 6 fields + atomic **`os.replace(tmp, CKPT)`**; reload on all ranks via `map_location=device`!
