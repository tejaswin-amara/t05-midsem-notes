# Deep Learning with Accelerated Computing (`25CS3112E`) — Mid-Semester Master Study Guide

> **Standalone Study Guarantee:** Self-contained exam preparation guide covering **100% of Modules M1–M3 (CO1–CO3)** for the **Thu, Dec 17, 2026 Mid-Term Examination** (90 minutes · 45 marks · 15 marks per CO · 12% weightage). Verified against KLH `25CS3112E` handout & session slides (`M1-S1`–`M2-S5`), *Drishti* SLM, Goodfellow *Deep Learning*, PyTorch AMP/DDP docs (Context7 `/pytorch/pytorch`), and NVIDIA Triton/TensorRT internals (DeepWiki `triton-inference-server/server`).

---

# CO1 · Module M1: The Deep Learning System as a Whole (15 Marks · BTL 2–4)

## 1. Canonical Deep-Learning Serving Stack (VisionPort)

DLAC uses an **outside-in** approach starting from **VisionPort**, a live Indian-traffic object-detection service. Its second law: *"a speedup you did not profile is a rumour."*

```text
Client (Traffic Camera / Browser)
  ──► HTTP/gRPC Request (JPEG Image)
  ──► API Gateway (Auth, Rate-Limit, Validation, Routing)
  ──► Image Preprocessing (Decode, Resize/Letterbox, Normalize, HWC → CHW)
  ──► Triton Inference Server (Per-Model Scheduler, Dynamic Tensor Batching)
  ──► Optimized TensorRT Engine (.plan compiled from ONNX: fused kernels, FP16/INT8)
  ──► GPU Execution (CUDA / Tensor Core Kernels on HBM → SRAM)
  ──► Postprocessing (Confidence Thresholding, Coordinate Unscaling, NMS)
  ──► JSON Response (Bounding Boxes + Class Labels + Scores)
```

### VisionPort Six-Component Codebase Map
1. **Data pipeline:** Dataset loading, augmentations, bounding-box transforms, `DataLoader`.
2. **Architecture file:** Neural network backbone, neck, and detection head definition.
3. **Training loop:** Forward pass, loss, `backward()`, optimizer step, LR schedule, checkpointing.
4. **Evaluation harness:** mAP / precision-recall computation on fixed validation split.
5. **Optimisation script:** Export PyTorch → ONNX → TensorRT engine (`FP16`/`INT8`).
6. **Triton config (`config.pbtxt`):** Input/output tensor shapes, `max_batch_size`, dynamic batching queue delay, GPU instance counts.

## 2. Training vs. Inference & The Deep-Learning Lifecycle

| Dimension | Training | Inference (Serving) |
| :--- | :--- | :--- |
| **Goal** | Optimize weights $\theta$ to minimize empirical loss | Serve accurate predictions under strict SLOs |
| **Passes Required** | Forward + **Backward pass** + Optimizer state updates | **Forward pass only** (`torch.no_grad()` / `inference_mode()`) |
| **Memory Footprint** | High: Weights + Gradients + Optimizer states (2× for Adam) + **Saved Activations** | Low: Weights + temporary intermediate buffers |
| **Primary Metric** | Throughput (samples/sec), time-to-convergence, scaling efficiency | **Tail Latency** (`p50`/`p99` ms), Throughput (req/s), **Throughput/$**, Power (W) |
| **Batch Size** | Large batches (32–4096) to saturate GPU compute | Small/variable online batches (1–32) or dynamic batching |
| **Precision** | FP32 / AMP (FP16/BF16 + FP32 master weights) | FP16 / INT8 / INT4 (PTQ or QAT) |

* **Lifecycle Ripple Effect:** `Data Preparation → Architecture → Training → Validation → Optimization (Quant/Compile) → Deployment (Triton) → Monitoring`. Changing an upstream stage (e.g., input resolution or normalization) ripples downstream and causes silent accuracy collapse unless training and serving transforms match identically.

## 3. GPU Economics & Throughput-per-Dollar Reasoning

| GPU | Architecture | VRAM | Key Precisions | Illustrative Cost ($/hr) | Ideal Workload Fit |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **NVIDIA H100** | Hopper | 80 GB HBM3 | FP8, FP16, BF16, TF32 | $2.00 – $8.00 | Large-scale foundation model training & extreme-load serving |
| **NVIDIA A100** | Ampere | 40 / 80 GB HBM2e | FP16, BF16, TF32, INT8 | $1.00 – $5.00 | Enterprise DL training & heavy production inference |
| **NVIDIA L40S** | Ada Lovelace | 48 GB GDDR6 | FP8, FP16, BF16, INT8 | $0.70 – $3.00 | High-value production CV & GenAI inference (often beats H100 in throughput/$) |
| **RTX 4090** | Ada Lovelace | 24 GB GDDR6X | FP8, FP16, BF16, INT8 | $0.30 – $1.50 | Student experiments, small-scale training/prototyping |

$$\text{Throughput per Dollar} = \frac{\text{Throughput (images/sec)} \times 3600}{\text{Hourly Cost (\$/hr)}} \quad \text{or} \quad \text{Cost per 1M Inferences} = \frac{\text{Hourly Cost}}{\text{req/sec} \times 3600} \times 10^6$$

* **4-Step GPU Selection Rule:** (1) Check **VRAM fit** (model + activations + batch) → (2) Benchmark real **throughput & p99 latency** → (3) Compute **throughput-per-dollar** → (4) Pick the **cheapest GPU** that satisfies the latency SLO.

### Worked Numerical 1.1 — GPU Throughput-per-Dollar Selection
*Problem:* VisionPort requires `p99 <= 25 ms`. On **H100 ($4.00/hr)** it achieves **400 img/s** (`p99 = 12 ms`). On **L40S ($1.20/hr)** it achieves **180 img/s** (`p99 = 19 ms`). Which GPU wins economically?
* **H100:** $\frac{400 \times 3600}{4.00} = \mathbf{360,000\text{ img/\$}}$.
* **L40S:** $\frac{180 \times 3600}{1.20} = \mathbf{540,000\text{ img/\$}}$ (**50% more work per dollar!**).
* **Verdict:** Both satisfy `p99 <= 25 ms`, so **L40S** wins on cost efficiency. Never buy the fastest GPU blindly.

## 4. Course Boundaries (Exam Differentiator)
* **DLAC (`25CS3112E`):** Deep-learning fundamentals (CNNs, detection, transformers), GPU architecture, CUDA kernels, TensorRT, Triton, training at scale, profiling.
* **NLPL / GALE:** Language tokenization, LLM prompting, RAG pipelines, PEFT/LoRA, LLM application platforms.
* **EATM (Embedded AI / TinyML):** Deploying ultra-compact AI models onto resource-constrained edge/MCU hardware (ESP32, STM32).

---

# CO2 · Module M2: Inference Optimisation (15 Marks · BTL 2–3)

## 1. The Inference-Cost Equation & Numerical Precision

Every deployment optimizes four coupled variables: **Latency** (time per request, ms), **Throughput** (requests/sec), **GPU Memory** (VRAM footprint, GB), and **Power** (Watts / energy per inference).

| Format | Bits / Bytes | Memory Savings vs FP32 | Key Characteristics & Trade-offs |
| :--- | :--- | :--- | :--- |
| **FP32** | 32-bit / **4 B** | $1\times$ (baseline) | Full training precision; highest memory bandwidth cost |
| **FP16** | 16-bit / **2 B** | **$2\times$** | 5-bit exponent (narrow range, risk of underflow in training); 2× Tensor Core speedup |
| **BF16** | 16-bit / **2 B** | **$2\times$** | 8-bit exponent (same dynamic range as FP32, fewer mantissa bits); drop-in safe |
| **INT8** | 8-bit / **1 B** | **$4\times$** | 2–4× speedup on INT8 Tensor Cores; requires scale/zero-point calibration |
| **INT4** | 4-bit / **0.5 B** | **$8\times$** | Extreme compression (weight-only or W4A16/W4A8); needs group/per-channel scaling or QAT |

### Affine Quantization Math & Granularity
Maps floating-point values $x \in [\alpha, \beta]$ into integer grid $[q_{\min}, q_{\max}]$ (e.g., $[-128, 127]$ for signed INT8):
$$S = \frac{\beta - \alpha}{q_{\max} - q_{\min}}, \qquad Z = \text{round}\!\left(q_{\min} - \frac{\alpha}{S}\right)$$
$$q = \text{clamp}\!\left(\text{round}\!\left(\frac{x}{S}\right) + Z,\; q_{\min},\; q_{\max}\right), \qquad \hat{x} = S \cdot (q - Z)$$

* **Per-Tensor vs. Per-Channel Quantization:**
  * **Per-Tensor:** One $(S, Z)$ pair for the entire weight tensor. A single outlier channel widens $[\alpha, \beta]$ and destroys resolution for all other channels.
  * **Per-Channel:** Distinct $(S, Z)$ per output channel/filter—isolates outliers and preserves accuracy at negligible overhead (standard for weights).

## 2. PTQ vs. QAT (Straight-Through Estimator)

| Feature | Post-Training Quantization (**PTQ**) | Quantization-Aware Training (**QAT**) |
| :--- | :--- | :--- |
| **When Applied** | **After** training finishes (no retraining loop) | **During** training / fine-tuning |
| **Mechanism** | Runs a small **calibration dataset** through the model to measure activation min/max ranges (or KL divergence/entropy) and compute $(S, Z)$ | Inserts **fake-quantization** nodes (quantize → dequantize in FP32) in the forward pass so weights adapt to rounding noise |
| **Backward Pass** | N/A | Uses **Straight-Through Estimator (STE)**: since $\frac{d}{dx}\text{round}(x) = 0$ almost everywhere, STE passes $\frac{\partial \mathcal{L}}{\partial x} \approx \frac{\partial \mathcal{L}}{\partial \hat{x}}$ straight through inside the clamp range |
| **Cost vs Accuracy** | Fast (minutes), tiny data needed; slight accuracy drop at INT8/INT4 | Expensive (needs training data + GPU epochs); recovers nearly full FP32 accuracy even at INT8/INT4 |

## 3. Pruning & Knowledge Distillation

* **Structured vs. Unstructured Pruning:**
  * **Unstructured Pruning:** Zeroes individual low-magnitude weights anywhere in a matrix. Achieves high compression ratios (e.g., 80% zeros), **but** standard dense GPU kernels still multiply zeros unless hardware supports structured sparsity (e.g., NVIDIA Ampere/Hopper **2:4 structured sparsity** = 2 zeros in every 4 contiguous values → up to 2× Tensor Core speedup).
  * **Structured Pruning:** Removes entire convolution channels, filters, or Transformer attention heads. Shrinks tensor dimensions directly → **immediate, hardware-exploitable speedup** on any GPU/CPU with zero special kernels.
* **Knowledge Distillation (Teacher → Student):**
  * Trains a compact **student** (e.g., 1B) to mimic a large **teacher** (e.g., 7B) using **soft probability labels** softened by temperature $T > 1$ (revealing "dark knowledge" about inter-class similarities, e.g., a dog looks more like a wolf than a truck):
    $$\mathcal{L}_{\text{distill}} = \alpha\,\mathcal{L}_{\text{CE}}(y, \sigma(z_s)) + (1 - \alpha)\,T^2\,\text{KL}\!\left(\sigma(z_t / T)\;\|\;\sigma(z_s / T)\right)$$
  * Can also distill intermediate feature maps or use teacher pseudo-labels on unlabeled data.

## 4. Compilation Pipeline & Serving Infrastructure

```text
PyTorch (.pt) ──► ONNX (.onnx, framework-neutral graph) ──► TensorRT Builder ──► GPU Engine (.plan)
                                                              ├── Layer / Kernel Fusion (Conv+BN+ReLU → 1 kernel)
                                                              ├── Precision Calibration (FP16 / INT8)
                                                              └── Target-GPU Kernel Auto-Tuning
```

* **Why Kernel Fusion Creates Huge Speedups:** Running `Conv → BatchNorm → ReLU` as three separate PyTorch eager ops writes and reads intermediate tensors to slow global **HBM** three times. TensorRT fuses them into **one GPU kernel**, keeping intermediates in fast on-chip registers/SRAM—often giving **3×–6× speedups** over eager PyTorch.
* **Serving Frameworks:**
  * **NVIDIA Triton Inference Server:** Multi-framework production server (TensorRT, ONNX, PyTorch, Python backends), HTTP/gRPC endpoints, concurrent model execution, Prometheus/DCGM metrics, dynamic batching.
  * **ONNX Runtime:** Cross-platform lightweight runtime (CPU, edge, DirectML, CUDA).
  * **vLLM (preview):** Specialized LLM serving engine using PagedAttention and **continuous batching**.
* **Batching Dynamics (Verified via DeepWiki `triton-inference-server/server`):**
  1. **Static Batching:** Fixed batch size $B$ set at compile/launch; wastes compute if fewer than $B$ requests arrive.
  2. **Dynamic Batching (Triton):** Auto-enabled for TensorRT when `max_batch_size > 1`; merges concurrent incoming requests up to `max_queue_delay_microseconds`. **Trade-off:** Dramatically increases GPU utilization & throughput at the expense of bounded queueing delay.
  3. **Continuous (Iteration-Level) Batching (vLLM):** For autoregressive LLMs with varying output lengths—as soon as one sequence emits `<EOS>`, a new waiting request slots into that batch position on the very next decode step, eliminating padding waste.

### Worked Numerical 2.1 — Quantization Memory Reduction
*Problem:* A 7B-parameter model is stored in FP32, FP16, INT8, and INT4. Compute raw weight VRAM and check whether it fits on an RTX 4090 (24 GB VRAM) leaving 4 GB for activations/KV cache (20 GB budget).
* **FP32 (4 B/param):** $7 \times 10^9 \times 4\text{ B} = \mathbf{28\text{ GB}}$ → OOM.
* **FP16/BF16 (2 B/param):** $7 \times 10^9 \times 2\text{ B} = \mathbf{14\text{ GB}} \le 20\text{ GB}$ → Fits!
* **INT8 (1 B/param):** $\mathbf{7\text{ GB}}$ ($4\times$ smaller) → Fits with large batch headroom.
* **INT4 (0.5 B/param):** $\mathbf{3.5\text{ GB}}$ ($8\times$ smaller) → Fits easily on edge/consumer GPUs.

---

# CO3 · Module M3: Training Deep Networks (15 Marks · BTL 2–3)

## 1. PyTorch Autograd & Dynamic Computation Graph

* **Define-by-Run (Dynamic DAG):** Whenever operations run on tensors with `requires_grad=True`, PyTorch records a directed acyclic graph (DAG) on the fly. Each output tensor stores a `grad_fn` pointing to the backward function that created it.
* **Backward Mechanics:** Calling `loss.backward()` traverses the DAG in reverse topological order via the chain rule, **accumulating** (`+=`) partial derivatives into leaf tensors' `.grad` attributes (which is why you must call `optimizer.zero_grad(set_to_none=True)` before each optimizer update).
* **Custom `torch.autograd.Function`:** Subclass with `@staticmethod def forward(ctx, ...)` (saving needed tensors via `ctx.save_for_backward(...)`) and `@staticmethod def backward(ctx, grad_output)` — essential for implementing **STE (QAT)** or custom fused CUDA kernels!

## 2. Modern Optimizers & Learning-Rate Scheduling

| Optimizer | Core Update Idea | Memory State / Param | When to Choose |
| :--- | :--- | :--- | :--- |
| **SGD + Momentum** | Exponential moving average of past gradients ($v_t = \mu v_{t-1} + g_t$); smooths oscillations in ravines | 1 state ($v$) | Vision CNNs (ResNet/YOLO) where flat-minima generalization shines |
| **AdamW** | Adaptive per-parameter 1st ($m$) & 2nd ($v$) moments + **decoupled weight decay** ($\theta \leftarrow \theta - \eta\lambda\theta$) | 2 states ($m, v$) | **Default workhorse** for Transformers, ViTs, and general DL |
| **Lion** | Uses only the **sign** of momentum ($\text{sign}(\beta_1 m + (1-\beta_1)g)$) with decoupled decay | **1 state** ($m$ only — half AdamW optimizer VRAM!) | Large-batch vision/LLM training where optimizer memory is tight (needs smaller LR, larger weight decay) |

> **Why AdamW Beats Adam + L2 (Course Key Insight):** In vanilla Adam with L2 regularization, weight decay is added inside the gradient and gets **divided by $\sqrt{\hat{v}_t}$**, causing decay strength to swing arbitrarily by curvature instead of staying uniform. **AdamW** decouples weight decay directly onto $\theta$.

* **LR Schedules:**
  * **Linear Warmup:** Gently ramps LR from $0 \to \eta_{\max}$ over the first 2–5% of steps so large initial Adam variance estimates don't destabilize early weights.
  * **Cosine Annealing:** Smoothly decays $\eta_t = \eta_{\min} + \frac{1}{2}(\eta_{\max}-\eta_{\min})(1 + \cos(\frac{\pi t}{T}))$ for fine convergence into wide minima.
  * **One-Cycle Policy:** Ramps LR up to a high peak (acts as regularizer) then anneals down below initial LR while cycling momentum inversely → fast super-convergence.

## 3. Mixed Precision (AMP), Gradient Accumulation & Gradient Clipping

* **How AMP Works (`torch.autocast` + FP32 Master Weights + `GradScaler`):**
  1. Forward pass runs matrix multiplications/convolutions in **FP16/BF16** (Tensor Core speedup + halved activation VRAM), while numerically sensitive ops (softmax, LayerNorm, reductions) stay in **FP32**.
  2. Optimizer maintains **FP32 master weights** so tiny gradient updates ($\eta \cdot g \sim 10^{-6}$) don't vanish under FP16 rounding.
  3. **Why FP16 Needs `GradScaler` (and BF16 Does Not):** FP16 has only **5 exponent bits** (smallest normal $\approx 6 \times 10^{-5}$), so small gradients underflow to `0`. `GradScaler` multiplies the loss by a large dynamic factor (e.g., $2^{16}$) before `.backward()`, then unscales gradients before `optimizer.step()` (skipping the step and halving the scale if `inf`/`NaN` appears). **BF16** has **8 exponent bits** (identical range to FP32), avoiding underflow without loss scaling.
* **Gradient Accumulation & Effective Batch Size:**
  $$\text{Effective Batch Size} = \text{Micro-Batch Size} \times \text{Accumulation Steps} \times N_{\text{GPUs}}$$
  Divide each micro-batch loss by `iters_to_accumulate` so summed gradients match a true large batch without needing extra activation VRAM.
* **Gradient Clipping:** Prevents exploding gradients (RNNs, deep Transformers): **by norm** (`clip_grad_norm_` — rescales full gradient vector preserving direction, preferred) vs. **by value** (`clip_grad_value_` — clamps individual elements, distorts direction). **Always call `scaler.unscale_(optimizer)` BEFORE clipping!**

### Canonical PyTorch AMP + Gradient Accumulation + Clipping Loop (Verified via Context7)

```python
scaler = torch.amp.GradScaler("cuda")
optimizer.zero_grad(set_to_none=True)

for step, (x, y) in enumerate(loader):
    with torch.autocast(device_type="cuda", dtype=torch.float16):
        loss = loss_fn(model(x), y) / accum_steps
    scaler.scale(loss).backward()  # Always call backward() OUTSIDE autocast

    if (step + 1) % accum_steps == 0:
        scaler.unscale_(optimizer)  # Mandatory BEFORE clipping!
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
        scaler.step(optimizer)      # Skips update automatically if inf/NaN
        scaler.update()             # Adjusts dynamic scale factor
        optimizer.zero_grad(set_to_none=True)
```

## 4. Distributed Data Parallel (DDP) vs. `DataParallel` & Checkpointing

| Dimension | `nn.DataParallel` (DP — Legacy) | `DistributedDataParallel` (**DDP — Standard**) |
| :--- | :--- | :--- |
| **Process Model** | **Single process**, multi-threaded → severely bottlenecked by **Python GIL** | **Multi-process** (`torchrun` / `mp.spawn`), 1 dedicated process per GPU (zero GIL contention) |
| **Communication** | Replicates model from GPU-0 every step, gathers outputs on GPU-0 → severe **GPU-0 memory & bandwidth imbalance** | Peer-to-peer **Ring/Tree All-Reduce** via **NCCL**, bucketed and **overlapped with backward pass** |
| **Multi-Node Support** | Single machine only | Scales seamlessly across multiple nodes/machines |

* **Checkpointing Discipline ("Always Be Able to Resume"):**
  * Save complete resumable state: `model.state_dict()`, `optimizer.state_dict()`, `scheduler.state_dict()`, `scaler.state_dict()`, `epoch/step`, and RNG seeds.
  * **Full Checkpointing:** Rank 0 writes full consolidated weights (simple, works for DDP).
  * **Sharded Checkpointing:** Each rank writes its own shard in parallel (essential for huge FSDP/ZeRO models to avoid CPU RAM OOM and I/O stalls).

## 5. CO1–CO3 Solved Exam Question Bank

* **Q1 (5M — CO1 BTL 4):** Trace a single Indian-traffic JPEG inference request through VisionPort from HTTP arrival to bounding-box response, naming what happens at each layer.
  * *Marking points:* HTTP POST → API Gateway (auth/validation) → Preprocess (JPEG decode, letterbox resize, normalize, CHW) → Triton dynamic batcher groups concurrent tensors → TensorRT `.plan` fused kernels execute on GPU → Postprocess (confidence filter, coordinate unscale, NMS) → JSON bounding boxes.
* **Q2 (5M — CO2 BTL 3):** Why does per-channel INT8 quantization outperform per-tensor quantization, and how does QAT backpropagate through non-differentiable rounding?
  * *Marking points:* Per-tensor lets one outlier channel stretch $[\alpha, \beta]$ and crush precision in all other channels; per-channel assigns independent $(S_c, Z_c)$ per output filter. QAT inserts fake-quantize nodes and applies the **Straight-Through Estimator (STE)**, approximating $\frac{\partial \hat{x}}{\partial x} = 1$ within the clipping range.
* **Q3 (5M — CO3 BTL 3):** Explain why `DDP` outperforms `DataParallel` on a 2-GPU node and why `scaler.unscale_(optimizer)` must precede gradient clipping in FP16 AMP.
  * *Marking points:* DP uses 1 process (Python GIL bottleneck + GPU-0 gather/scatter imbalance); DDP spawns 1 process/GPU with NCCL All-Reduce overlapped with backward buckets. In FP16 AMP, gradients are inflated by `GradScaler`'s scale factor; clipping before `unscale_()` clips against the wrong threshold (almost always clipping valid gradients!).
