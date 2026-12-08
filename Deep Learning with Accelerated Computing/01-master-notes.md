# Deep Learning with Accelerated Computing — Final Mid-Semester Master Study Guide

> **Standalone Study Guarantee:** Self-contained exam preparation guide covering **100% of Modules M1–M3 (CO1–CO3)** for the **Thu, Dec 17, 2026 Mid-Term Examination** (90 minutes · 45 marks · 3 × 15-mark scenario questions). Verified against KLH Handout, ALL classroom slides (`M1-S1` through `M2-S8 Complete`), *Drishti* SLM, Goodfellow *Deep Learning*, PyTorch AMP/DDP official docs (Context7 `/pytorch/pytorch`), and NVIDIA Triton/TensorRT internals (DeepWiki `triton-inference-server/server`).

---

# CO1 · Module M1: The Deep Learning System as a Whole (15 Marks · BTL 2–4)

## 1. VisionPort Stack, Codebase & End-to-End Request Trace

DLAC's second law: *"a speedup you did not profile is a rumour."*

```text
Client (Traffic Camera / JPEG)
  ──► API Gateway (Auth, Rate-Limit, Validation)
  ──► Image Preprocess (Decode, Letterbox Resize, Normalize, HWC → CHW)
  ──► Triton Inference Server (Model Repository + Dynamic Tensor Batching)
  ──► TensorRT Engine (.plan compiled from ONNX for target GPU)
  ──► GPU Execution (CUDA Grid → Thread Blocks → Threads / Tensor Cores)
  ──► Postprocessing (Confidence Thresholding, Coordinate Unscaling, NMS)
  ──► JSON Response (Bounding Boxes + Class Labels + Scores)
```

* **VisionPort 6 Codebase Modules:** (1) Data pipeline, (2) Architecture file, (3) Training loop, (4) Evaluation harness (mAP), (5) Optimisation script (`PyTorch → ONNX → TensorRT` via `trtexec`), (6) Triton `config.pbtxt` & model repository (`model_repo/<name>/config.pbtxt` + `1/model.plan`, with dynamic dimensions such as `dims: [-1, 6]` where `-1` allows variable detection count/batch).
* **Why a TensorRT `.plan` Engine Is Tied to a Target GPU:** During build time, TensorRT benchmarks candidate kernels against the exact GPU's SM count, Tensor Core generation, SRAM/shared memory, and memory layout—an engine compiled on L40S will not run optimally (or at all) on H100/A100.

## 2. Training vs. Inference, GPU Economics & Amdahl's Law

| Dimension | Training | Inference |
| :--- | :--- | :--- |
| **Passes & Memory** | Fwd + **Bwd** + Optimizer states + Saved Activations (high VRAM) | **Fwd only** (`inference_mode()`), low VRAM |
| **Optimization Goal** | Throughput (samples/s), convergence | **`p99` tail latency**, **Throughput/$**, Power (W) |
| **Batch & Precision** | Large batches (32–4096); FP32 / AMP | Small/dynamic batches (1–32); FP16 / INT8 / INT4 |

* **GPU Economics (`H100` / `A100` / `L40S` / `RTX 4090`):**
  $$\text{Throughput per Dollar} = \frac{\text{Throughput (img/sec)} \times 3600}{\text{Hourly Cost (\$/hr)}}$$
  * **Classroom M1-S3 Numerical:** GPU A (`1,500 img/s @ $3.00/h`) = $\mathbf{1,800,000\text{ img/\$}}$; GPU B (`600 img/s @ $0.90/h`) = $\mathbf{2,400,000\text{ img/\$}}$ → **GPU B delivers 33.3% higher throughput/$**. Always check: (1) VRAM fit → (2) `p99` latency SLO → (3) highest throughput/$.
* **Classroom M1-S4 Postprocessing & Amdahl Numericals:**
  * **Confidence Thresholding (`0.50`) + NMS:** On scores `[0.95, 0.49, 0.50, 0.12]`, `>= 0.50` keeps **`0.95` and `0.50`** (`0.49` and `0.12` discarded); **NMS** then sorts kept boxes by confidence and suppresses overlapping boxes of the same class whose IoU exceeds a threshold.
  * **End-to-End Pipeline Amdahl Law:** Stages `[8, 20, 4, 9, 14, 5] ms` → Total = **60 ms**. Making a `14 ms` stage 3× faster (`4.67 ms`) drops total only to **50.67 ms** (`1.18×` speedup)—because preprocessing (`20 ms`) dominates! *Drishti* tail-latency rule (`p50=8 ms, p99=190 ms`): check dynamic-batch queue delay, CPU decode/GC spikes, and host-device PCIe contention before touching the model!
* **Course Boundaries:** **DLAC** (CV/DL depth, GPU/CUDA, TensorRT, Triton, training scale) · **NLPL / GALE** (tokenization, LLMs, RAG, PEFT) · **EATM** (TinyML on MCUs: ESP32/STM32).

---

# CO2 · Module M2: Inference Optimisation (15 Marks · BTL 2–3)

## 1. Inference-Cost Equation, Precision & Affine Quantization

Optimizes four coupled variables: **Latency · Throughput · GPU Memory · Power**.
* **Footprint:** FP32 (`4 B`, 1×) → FP16/BF16 (`2 B`, 2×) → INT8 (`1 B`, 4×) → INT4 (`0.5 B`, 8×). *(7B weights: 28 GB → 14 GB → 7 GB → 3.5 GB.)*
* **Affine Quantization:**
  $$S = \frac{\beta-\alpha}{q_{\max}-q_{\min}}, \quad Z = \text{round}\!\left(q_{\min}-\frac{\alpha}{S}\right), \quad q = \text{clamp}\!\left(\text{round}\!\left(\frac{x}{S}\right)+Z,\; q_{\min},\; q_{\max}\right), \quad \hat{x}=S(q-Z)$$
  * *Quick Worked Check:* Range $[\alpha, \beta] = [-1.0, 1.0]$ mapped to unsigned UINT8 $[0, 255]$: $S = 2.0 / 255 = 0.007843$, $Z = \text{round}(0 - (-1.0/0.007843)) = \mathbf{128}$. Value $x = 0.5 \implies q = \text{round}(0.5/0.007843) + 128 = 64 + 128 = \mathbf{192} \implies \hat{x} = 0.007843 \times (192 - 128) = \mathbf{0.502}$ (error `0.002`).
* **Per-Tensor vs. Per-Channel:** Per-channel assigns distinct $(S_c, Z_c)$ per output filter so one outlier channel does not widen $[\alpha, \beta]$ and crush precision in all other channels.

## 2. PTQ (Static vs. Dynamic) vs. QAT (STE), Pruning & Distillation

* **PTQ Types (`M2-S6`):**
  * **Dynamic PTQ:** Weights pre-quantized; activation ranges computed on-the-fly during inference (best for FC/RNN layers).
  * **Static PTQ:** Representative **calibration dataset** pre-computes fixed activation scales & zero-points (standard for CNN INT8 inference).
* **QAT + Straight-Through Estimator (STE):** Triggered when PTQ drops below required accuracy (e.g., **FP32 `95%` → INT8 PTQ `90%` < required `≥ 94%`**). Inserts **fake-quantization** nodes during training/fine-tuning; **STE** passes gradients straight through non-differentiable rounding ($\frac{\partial \hat{x}}{\partial x} \approx 1$ inside clamp bounds).
* **Pruning & Knowledge Distillation (`M2-S7`):**
  * **Structured Pruning** (drop filters/channels/heads) → immediate dense-GEMM GPU speedup. **Unstructured Pruning** (zero individual weights) → needs hardware sparsity (**NVIDIA 2:4 Tensor Core sparsity**).
  * **Knowledge Distillation:** Compact student learns from teacher's softened probabilities ($T > 1$) via $\mathcal{L} = \alpha\mathcal{L}_{\text{CE}} + (1-\alpha)T^2\text{KL}(\sigma(z_t/T)\|\sigma(z_s/T))$.
* **5 Official Classroom Compression Scenarios (`M2-S7_Updated.pptx`):**
  1. **Mobile Image Classification** → Quantization + Knowledge Distillation
  2. **Autonomous Vehicle Real-Time Object Detection** → Structured Pruning + FP16/INT8 Quantization + Fine-Tuning
  3. **Medical Image Classification (accuracy-critical)** → Mild Structured Pruning + Knowledge Distillation
  4. **IoT Smart Agriculture** → Knowledge Distillation + INT8 Quantization
  5. **Large Language Model Deployment** → Quantization (INT8 / INT4)

## 3. TensorRT Compilation & Triton Batching (`M2-S8 Complete` & DeepWiki Verified)

* **Workflow:** `PyTorch (.pt) → ONNX (.onnx) → Validate ONNX → TensorRT Builder (trtexec --onnx=m.onnx --saveEngine=m.plan --fp16/--int8) → Triton Inference Server`.
* **4 Major TensorRT Optimizations:** (1) **Layer/Kernel Fusion** (`Conv + BN + ReLU` → 1 kernel, cutting slow HBM round-trips for 3–6× speedup), (2) **Precision Optimization** (FP16/BF16/INT8), (3) **Kernel Auto-Selection** (by shape, batch, GPU), (4) **Memory Optimization** (tensor buffer reuse).
* **Batching Dynamics (Verified via `triton-inference-server/server`):**
  * **Static:** Fixed batch size $B$.
  * **Dynamic (Triton):** Auto-enabled for TensorRT models when `max_batch_size > 1` **and no scheduler is explicitly specified**. `max_queue_delay_microseconds` is an **upper bound** on wait time—Triton dispatches earlier as soon as a preferred batch size is reached (`↑throughput`, slight bounded `↑queue delay`).
  * **Continuous (vLLM):** Iteration-level slot reuse for variable-length LLMs.

---

# CO3 · Module M3: Training Deep Networks (15 Marks · BTL 2–3)

## 1. PyTorch Autograd, Optimizers & LR Schedules

* **Autograd:** Dynamic DAG (`define-by-run`), `grad_fn` backward pointers; `.backward()` **accumulates** (`+=`) into `.grad` → must call `optimizer.zero_grad(set_to_none=True)`. Custom ops subclass `torch.autograd.Function` (`forward`/`backward` — used for STE).
* **Optimizers:** **SGD + Momentum** (1 state, strong CNN generalization) · **AdamW** (2 states, **decoupled weight decay**—fixes Adam+L2 dividing decay by $\sqrt{\hat{v}_t}$, Transformer default) · **Lion** (1 state, sign-based momentum, **half AdamW optimizer VRAM**).
* **LR Schedules:** Linear **warmup** (stabilizes early Adam variance) → **Cosine annealing** or **One-Cycle** super-convergence.

## 2. AMP (`autocast` + `GradScaler`), Gradient Accumulation, Clipping & DDP

* **FP16 vs. BF16 AMP:** FP16 has **5 exponent bits** (small gradients underflow → requires **`GradScaler`** + **FP32 master weights**). BF16 has **8 exponent bits** (FP32 range → no loss scaling needed).
* **Effective Batch Size:** $\text{micro\_batch} \times \text{accum\_steps} \times N_{\text{GPUs}}$. Divide micro-batch loss by `accum_steps`.
* **Canonical PyTorch AMP + Gradient Accumulation + Clipping Loop (Verified via Context7 `/pytorch/pytorch`):**
  * Keep scale factor constant across accumulation micro-steps; call `scaler.unscale_(optimizer)` **once per optimizer** strictly **before** `clip_grad_norm_` (calling it twice before `step()` raises `RuntimeError`); call `scaler.update()` only when `scaler.step()` runs.

```python
scaler = torch.amp.GradScaler("cuda")
optimizer.zero_grad(set_to_none=True)

for step, (x, y) in enumerate(loader):
    with torch.autocast(device_type="cuda", dtype=torch.float16):
        loss = loss_fn(model(x), y) / accum_steps
    scaler.scale(loss).backward()  # Always call backward() OUTSIDE autocast

    if (step + 1) % accum_steps == 0:
        scaler.unscale_(optimizer)  # Mandatory ONCE before clipping!
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
        scaler.step(optimizer)      # Skips update automatically if inf/NaN
        scaler.update()             # Adjusts dynamic scale factor at effective-batch boundary
        optimizer.zero_grad(set_to_none=True)
```

* **DDP vs. `DataParallel` & Checkpointing:** **DP** = single process (Python GIL bottleneck + GPU-0 gather/scatter hotspot). **DDP** = 1 process/GPU (`torchrun`), NCCL ring/tree **All-Reduce overlapped with backward buckets**, multi-node capable. Resumable checkpoints save `model`, `optimizer`, `scheduler`, `scaler`, `epoch/step`, and RNG states (**full** on rank 0 vs **sharded** per rank for huge FSDP/ZeRO models).

---

# KL University Mid-Term Scenario Playbook (3 × 15 Marks · CFAI Blueprint)

### Q1 · CO1 Scenario (15M): VisionPort Campus Traffic Deployment
*Scenario:* VisionPort's current pipeline stages measure `[8 ms gateway, 20 ms CPU preprocess, 4 ms batching, 9 ms TensorRT GPU, 14 ms NMS/post, 5 ms serialize]`. Two candidate GPUs are quoted for the inference tier (`GPU-tier SLO <= 20 ms`): GPU A (`1,500 img/s @ $3.00/h, GPU p99=11 ms`) and GPU B (`600 img/s @ $0.90/h, GPU p99=18 ms`).
* **(a) [5M · BTL3] Amdahl Latency & Throughput/$ Computation:** Total end-to-end latency = $8+20+4+9+14+5 = \mathbf{60\text{ ms}}$. Making GPU 3× faster (`9 → 3 ms`) reduces total only to **54 ms** (`1.11×` speedup — Amdahl's Law). GPU A = $\frac{1500\times 3600}{3.00} = \mathbf{1.8\text{M img/\$}}$; GPU B = $\frac{600\times 3600}{0.90} = \mathbf{2.4\text{M img/\$}}$ → **GPU B** wins economically (+33.3% img/$) while meeting the 20 ms GPU SLO.
* **(b) [6M · BTL4] Bottleneck Localization & Request Trace:** Map each stage to VisionPort's 6 codebase modules; show CPU preprocessing (`20 ms`, 33.3%) and postprocessing (`14 ms`, 23.3%) dominate 56.7% of latency—offload resize/normalize & NMS to GPU to hit end-to-end SLA, and explain why `.plan` must be compiled directly on GPU B.
* **(c) [4M · BTL5] Tail-Latency Critique:** If `p50=8 ms` but `p99=190 ms`, list 3 measurable hypotheses (dynamic-batch queue delay, CPU decode/GC contention, host-device PCIe stalls) and how to profile them before touching model weights.

### Q2 · CO2 Scenario (15M): Autonomous Vehicle Real-Time Detector Compression
*Scenario:* An FP32 detector (`95%` mAP) drops to `90%` mAP under Static INT8 PTQ, violating the safety floor (`≥ 94%` mAP).
* **(a) [5M · BTL3] Quantization Diagnosis & Calibration:** Explain per-channel vs per-tensor quantization (outlier filter protection), Static vs Dynamic PTQ, and write affine `(S, Z, q, x_hat)` equations.
* **(b) [6M · BTL4] QAT + Structured Pruning Design:** Combine **structured pruning** (removes whole conv filters for immediate GEMM speedup, unlike unstructured pruning which needs 2:4 sparse Tensor Cores) with **QAT + STE** (fake-quantization nodes adapt weights; STE passes gradients through rounding to recover `≥ 94%`).
* **(c) [4M · BTL5] TensorRT + Triton Serving Trade-off:** Detail `PyTorch → ONNX → TensorRT` (`Conv+BN+ReLU` layer fusion) and explain why safety-critical autonomous vehicles set minimal/zero `max_queue_delay_microseconds` compared to high-throughput cloud servers.

### Q3 · CO3 Scenario (15M): 2-GPU Reproducible AMP + DDP Training Failure
*Scenario:* A 2-GPU FP16 training job (`micro_batch=8`, target `effective_batch=64`) produces `NaN` losses and scales poorly under `nn.DataParallel`.
* **(a) [5M · BTL3] Accumulation & AMP Fix:** Required `accum_steps = 64 / (8 × 2) = 4`. Divide micro-batch loss by `4`. Explain why FP16's 5-bit exponent underflows without `GradScaler` + FP32 master weights (unlike 8-bit BF16).
* **(b) [6M · BTL4] Clipping Bug & Code Snippet:** Write the exact PyTorch loop placing `scaler.unscale_(optimizer)` strictly **once before** `clip_grad_norm_` at the effective-batch boundary, with `backward()` outside `autocast`.
* **(c) [4M · BTL5] DDP & Checkpointing Justification:** Explain why DDP (1 process/GPU, zero GIL, overlapped NCCL All-Reduce) beats DP (GIL + GPU-0 hotspot) and specify all 6 fields required in a resumable checkpoint (`model, optimizer, scheduler, scaler, step, RNG`).
