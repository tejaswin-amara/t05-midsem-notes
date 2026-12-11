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

## CO2 · Inference Optimisation (`M2-S5`–`S8`, 15M)
* **7 Core & LLM Serving Formulas (`S5`):** Latency `Output-Input` · Throughput `Inputs/Time` · Weight Mem `Params×Bits/8` · Energy `Power×Time` (`250W×4h=1 kWh`) · Energy Eff `Inferences/Energy` (`100 inf/J`) · `% Mem Cut` `((O-N)/O)×100` · **LLM Latency `TTFT + (N-1)×TPOT`** (`200+99×20=2,180 ms`) · Speed `1/TPOT` · Concurrency `Throughput×Latency` · Req tok/s `(1M×300)/(8×3600)=10,417 tok/s`.
* **7B on 16 GB GPU (2 GB overhead → 14 GB free):** FP32 `28G` (OOM) · FP16 `14G` (`0G` KV → fails!) · **INT8 `7G` (`7G` KV → default!)** · INT4 `3.5G` (`10.5G` KV). *4-Step Pick:* Memory → Latency/Throughput → Accuracy → Lowest passing precision!
* **Affine Quant & PTQ vs QAT (`S6`):** $q=\text{clamp}(\text{round}(x/S)+Z)$, $\hat{x}=S(q-Z)$ (`x=0.5` on `[-1,1]` UINT8 → `Z=128, q=192, x_hat=0.502`). **Per-channel > per-tensor**. Dynamic PTQ (FC/RNN) vs Static PTQ (calibration cache, CNN). Accuracy drop (`95%→90% < 94%`) → **QAT** (fake-quantize + **STE** `d_x_hat/dx=1`).
* **Pruning, Distillation & 5 Recipes (`S7`):** **Structured** (immediate speedup) vs **Unstructured** (**90% sparsity ≠ 10× speed** without 2:4 sparse Tensor Cores!). Distillation: $\alpha\text{CE}+(1-\alpha)T^2\text{KL}$. Recipes: Mobile (Quant+Distill) · Auto Vehicle (Struct Prune+Quant+FT) · Medical (Mild Struct Prune+Distill) · IoT Agri (Distill+INT8) · LLM (Quant).
* **ONNX, TRT & Triton (`S8`):** `torch.onnx.export(..., dynamo=True, dynamic_shapes=...)` + `verify_onnx_program` → TRT (**4 Pillars:** Layer Fusion `Conv+BN+ReLU`, Precision, Auto-Tune, Memory Reuse + opt profiles). Triton Dynamic auto-enabled when `max_batch_size>1` & no scheduler set (skip `preferred_batch_size` unless multi-profile TRT) · vLLM Continuous.

---

## CO3 · Training Deep Networks (`M3-S9`–`S12`, 15M)
* **Autograd (`S9`):** Dynamic DAG (`grad_fn`), `+=` accumulation → `zero_grad(set_to_none=True)`. `MSELoss([10,20,30], [12,18,33]) = 5.6667`. `detach()`, `no_grad()`, `inference_mode()`, custom `autograd.Function`.
* **Optimizers & LR (`S10`):** **SGD+Mom** (`β=0.9`, 1 state, CNNs) · **AdamW** (2 states `m,v` + decoupled decay, Transformers) · **Lion** (1 state, half VRAM). Warmup → Cosine / Step / One-Cycle / **Reduce-on-Plateau**. *4-Step Exam Formula:* Scenario → Optimiser+Schedule → Mechanism → Outcome.
* **3-Way GPU Memory Toolkit (`S11`):** **AMP** (FP16 5-bit needs `GradScaler` + FP32 master weights; BF16 8-bit needs no scaling) · **Gradient Accumulation** ($\text{Eff}=\text{micro}\times\text{accum}\times N_{\text{GPUs}}$, `loss/accum`) · **Gradient Checkpointing** (`checkpoint(fn, x, use_reentrant=False)` recomputes activations in backward, ~20–30% extra compute!).
  * **Exact AMP Order:** `autocast` fwd → `loss/accum` → `scaler.scale(loss).backward()` (outside autocast) → **`scaler.unscale_(opt)` ONCE BEFORE `clip_grad_norm_`** → `scaler.step(opt)` → `scaler.update()` → `zero_grad()`.
* **DDP & Atomic Checkpointing (`S12`):** **DP** = 1 proc (GIL + GPU-0). **DDP** = 1 proc/GPU (`torchrun`, `init_process_group("nccl")`, `LOCAL_RANK`, `DistributedSampler` + **`set_epoch(epoch)`**, `bucket_cap_mb` overlapped NCCL All-Reduce, `gradient_as_bucket_view=True` [no `.grad.detach_()`!]). *4-GPU Traffic Signal (`51,200` imgs, `global=256`):* `local=64`, `12,800 imgs/rank`, `200 steps/epoch`. Rank 0 atomic **`os.replace(tmp, CKPT)`**; reload via `map_location=device`!
