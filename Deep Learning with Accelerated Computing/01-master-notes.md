# Deep Learning with Accelerated Computing — Zero-to-Hero Visual Study Guide (CO1–CO3)

> **Who This Guide Is Written For:** Anyone starting from absolute zero. Every single session from the official KL University Course Handout (**Lecture Sessions 1–12 & Skilling Sessions 1–15 / 24**) is explained in plain English first using real-world analogies and visual diagrams (Mermaid + ASCII), then built up to exam-grade math, verified PyTorch/TensorRT/Triton code, and full **15-mark scenario playbooks** for the **Thu, Dec 17, 2026 Mid-Term Examination** (90 min · 45 marks · 3 × 15M).

---

## Handout Session-to-Section Coverage Map (100% of Mid-Sem Syllabus)

| Handout Sessions | CO | Official Handout Topics Covered | Where to Study Below |
| :--- | :--- | :--- | :--- |
| **L1–L4** (+ S1–S8) | CO1 | VisionPort live Indian-traffic object-detection stack; training vs. inference & full lifecycle; VisionPort 6 codebase modules & **COCO JSON** format; why `.pt` checkpoint, `.onnx` graph & `.plan` TensorRT engine are NOT interchangeable; end-to-end HTTP request trace with **tensor shapes at every stage**; GPU economics (`H100`, `A100`, `L40S`, `RTX 4090`), throughput/$, Amdahl's Law, confidence threshold + NMS & course boundaries (DLAC vs. NLPL vs. EATM) | [CO1 · Sections 1–4](#co1--module-m1-the-deep-learning-system-as-a-whole-15-marks) |
| **L5–L8** (+ S9–S15) | CO2 | Inference-cost equation (latency, throughput, VRAM, power); FP32 → FP16/BF16 → INT8 → INT4; affine quantization `(S, Z)` & per-tensor vs. per-channel; PTQ (Dynamic vs. Static, calibration data & cache) vs. QAT (fake quantization + Straight-Through Estimator); structured vs. unstructured pruning (2:4 sparsity) & knowledge distillation (soft-label loss + 5 official recipes); PyTorch → ONNX (**parity report**) → TensorRT (**4 pillars**, workspace/profiles, kernel fusion); Triton, ONNX Runtime, vLLM & Static / Dynamic / Continuous batching | [CO2 · Sections 1–4](#co2--module-m2-inference-optimisation-15-marks) |
| **L9–L12** (+ S16–S24) | CO3 | PyTorch autograd (dynamic DAG, `grad_fn`, `requires_grad`, `detach()`, `no_grad()`, `inference_mode()`, custom `torch.autograd.Function`); SGD+Momentum vs. AdamW vs. Lion & LR schedules (Warmup, Cosine, One-Cycle); Mixed Precision AMP (FP16 vs. BF16, FP32 master weights, `GradScaler`), gradient accumulation, effective batch size & gradient clipping (`unscale_()` order); DDP (`gradient_as_bucket_view=True`, NCCL All-Reduce) vs. `DataParallel`; full vs. sharded checkpointing & reliable resumption | [CO3 · Sections 1–4](#co3--module-m3-training-deep-networks-15-marks) |

---

# CO1 · Module M1: The Deep Learning System as a Whole (15 Marks)

## 1. VisionPort Explained From Scratch: The Fast-Food Drive-Thru Analogy

DLAC's golden rule: ***"A speedup you did not profile is a rumour."***

```mermaid
flowchart LR
    C["1. Client<br/>(Traffic Camera)<br/>Sends raw JPEG"] --> GW["2. API Gateway<br/>(Order Window)<br/>Auth, validate, rate-limit"]
    GW --> Pre["3. Preprocess (CPU)<br/>Decode JPEG, Letterbox 640×640,<br/>Normalize 0..1, HWC→CHW"]
    Pre --> Tri["4. Triton Server<br/>(Head Chef)<br/>Groups images into Dynamic Batch"]
    Tri --> TRT["5. TensorRT (.plan)<br/>(Specialized Oven)<br/>Fused GPU Kernels (FP16/INT8)"]
    TRT --> GPU["6. GPU Execution<br/>CUDA Grid→Blocks→Threads<br/>& Tensor Cores"]
    GPU --> Post["7. Postprocess<br/>Confidence >= 0.50,<br/>Unscale coords, NMS"]
    Post --> Out["8. JSON Response<br/>Bounding Boxes + Labels"]
```

### Tensor Shape & Data Format at Every Single Stage (Handout Skilling Session 3)

| Stage | What Happens | Data Format / Tensor Shape |
| :--- | :--- | :--- |
| **1. HTTP Request** | Raw compressed photo arrives | Binary JPEG bytes |
| **2. Decode & Letterbox** | Decompress pixels; pad aspect-ratio to square | `uint8` array `(H, W, 3)` → `(640, 640, 3)` (HWC) |
| **3. Normalize & Transpose** | Divide by `255.0`, reorder channels first | `float32` / `float16` `(3, 640, 640)` (CHW) |
| **4. Triton Dynamic Batch** | Packs $B$ images & copies CPU → GPU (H2D) | `(B, 3, 640, 640)` (NCHW) |
| **5. TensorRT Engine** | Runs fused forward pass on GPU Tensor Cores | Output `(B, N_boxes, 6)` (`config.pbtxt`: `dims: [-1, 6]`) |
| **6. Postprocessing** | Copies GPU → CPU (D2H), drops `< 0.50`, runs **NMS** | JSON list of `{class, confidence, [x, y, w, h]}` |

* **Confidence Thresholding + NMS:** On scores `[0.95, 0.49, 0.50, 0.12]`, `>= 0.50` keeps **`0.95` and `0.50`**. **NMS** suppresses overlapping same-class boxes exceeding an IoU cutoff.

## 2. VisionPort's 6 Codebase Modules, COCO JSON & Why 3 Model Files Aren't Interchangeable

1. **Data Pipeline** (**COCO JSON**: `images`, `categories`, `annotations [x, y, width, height]`) · 2. **Architecture** · 3. **Training Loop** · 4. **Evaluation Harness (mAP@0.5)** · 5. **Optimisation Script** · 6. **Triton `config.pbtxt`**.

| Artifact | Analogy | What It Contains | Interchangeable? |
| :--- | :--- | :--- | :--- |
| **PyTorch (`.pt`)** | Chef's notebook | Weights + optimizer + scheduler + epoch | Needed for **training/resuming**; slow for serving |
| **ONNX (`.onnx`)** | Universal recipe | Framework-neutral math graph + weights | Portable, **not yet GPU-tuned** |
| **TensorRT (`.plan`)** | Machine program | Fused kernels tuned for **one exact GPU model** | Fastest serving, **cannot train**, **not portable across GPU models** |

## 3. Training vs. Inference, GPU Economics & Amdahl's Law

* **Training** (Fwd + Bwd + Opt + Activations; large batch; samples/s) vs. **Inference** (Fwd only via `inference_mode()`; small/dynamic batch; **`p99`**, **Throughput/$**, Power).
* **Throughput/$:** $\frac{\text{img/sec} \times 3600}{\text{\$/hr}}$ → GPU A (`1,500 img/s @ $3.00/h`) = `1.8M img/$` vs. GPU B (`600 img/s @ $0.90/h`) = **`2.4M img/$`** (+33.3% value!).
* **Amdahl's Law:** Pipeline `[8, 20, 4, 9, 14, 5] = 60 ms` → speeding up `9 ms` GPU 3× (`9 → 3 ms`) only yields **`54 ms` (`1.11×`)** because `20 ms` CPU preprocess + `14 ms` NMS dominate 56.7%!
* **Boundaries:** **DLAC** (CV/DL depth, CUDA, TensorRT/Triton, scale) · **NLPL/GALE** (LLMs/RAG/PEFT) · **EATM** (TinyML MCUs).

---

# CO2 · Module M2: Inference Optimisation (15 Marks)

## 1. Inference-Cost Equation, Precision & Affine Quantization

* **4 Variables:** Latency · Throughput · GPU Memory · Power.
* **Footprint:** FP32 (`4 B`, 7B=28 GB) → FP16/BF16 (`2 B`, 14 GB) → INT8 (`1 B`, 7 GB) → INT4 (`0.5 B`, 3.5 GB).
* **Affine Quantization:**
  $$S = \frac{\beta - \alpha}{q_{\max} - q_{\min}}, \quad Z = \text{round}\!\left(q_{\min} - \frac{\alpha}{S}\right), \quad q = \text{clamp}\!\left(\text{round}\!\left(\frac{x}{S}\right) + Z,\; q_{\min},\; q_{\max}\right), \quad \hat{x} = S(q - Z)$$
  * *Whiteboard Check:* Map $x = 0.5$ from $[-1.0, 1.0]$ to UINT8 $[0, 255]$: $S = 2.0/255 = 0.007843$; $Z = \text{round}(127.5) = \mathbf{128}$ *(round-half-to-even)*; $q = \text{round}(63.75) + 128 = \mathbf{192}$; $\hat{x} = 0.007843 \times (192 - 128) = \mathbf{0.502}$.
* **Per-Channel > Per-Tensor:** Independent $(S_c, Z_c)$ per filter prevents one outlier channel from crushing resolution in all other channels.

## 2. PTQ vs. QAT (STE), Pruning, Distillation & 5 Official Recipes

```mermaid
flowchart TD
    Start["Trained FP32 Model"] --> PTQ["Try PTQ First (Fast, no retrain!)"]
    PTQ --> Dyn["Dynamic PTQ (on-the-fly activations, FC/RNN)"]
    PTQ --> Stat["Static PTQ (Calibration dataset + cache, CNNs)"]
    Stat --> Check{"Accuracy >= target<br/>(e.g. >= 94%)?"}
    Check -- "Yes" --> Ship["Export to TensorRT INT8!"]
    Check -- "No (e.g. 95%→90%)" --> QAT["QAT: Fake-quantize nodes during fine-tuning<br/>+ STE passes gradients (d_x_hat/dx = 1) through round()"]
```

* **Structured Pruning** (drop filters/heads → immediate GPU speedup) vs. **Unstructured Pruning** (zero scattered weights → needs **NVIDIA 2:4 sparse Tensor Cores**).
* **Knowledge Distillation:** $\mathcal{L}_{\text{distill}} = \alpha\mathcal{L}_{\text{CE}}(y, \sigma(z_s)) + (1-\alpha)T^2\text{KL}(\sigma(z_t/T)\|\sigma(z_s/T))$.
* **5 Official Classroom Compression Recipes (`M2-S7`):** Mobile (Quant+Distill) · Autonomous Vehicle (Struct Prune+FP16/INT8+FT) · Medical (Mild Struct Prune+Distill) · IoT Agri (Distill+INT8) · LLM (INT8/INT4 Quant).

## 3. ONNX → TensorRT Compilation & Triton Batching (Verified vs. NVIDIA Docs)

```mermaid
flowchart LR
    PT["PyTorch (.pt)"] --> ONNX["ONNX (.onnx)<br/>+ Parity Check vs PyTorch"]
    ONNX --> TRT["TensorRT Builder (trtexec)<br/>1. Layer/Kernel Fusion (Conv+BN+ReLU)<br/>2. Precision Opt · 3. Auto-Tuning · 4. Memory Reuse"]
    TRT --> Plan["GPU Engine (.plan)"] --> Serve["Triton / ONNX Runtime / vLLM"]
```

* **Batching:** **Static** (fixed $B$) · **Dynamic (Triton)** (auto-enabled for TensorRT when `max_batch_size > 1` and no scheduler is specified; `max_queue_delay_microseconds` is an upper bound; per NVIDIA Docs, leave `preferred_batch_size` unset unless TensorRT uses multiple optimization profiles!) · **Continuous (vLLM)** (iteration-level LLM slot reuse).

---

# CO3 · Module M3: Training Deep Networks (15 Marks)

## 1. PyTorch Autograd, Contexts, Optimizers & LR Schedules

* **Autograd:** Dynamic DAG (`define-by-run`), `grad_fn` pointers, `.backward()` accumulates (`+=`) → `optimizer.zero_grad(set_to_none=True)`. Contexts: `detach()`, `torch.no_grad()`, `torch.inference_mode()`; custom ops subclass `torch.autograd.Function`.
* **Optimizers:** **SGD+Momentum** (1 state, strong CNN generalization) · **AdamW** (2 states, **decoupled weight decay**, Transformer default) · **Lion** (1 state, sign-based, **half AdamW VRAM**).
* **LR Schedules:** Linear **Warmup** → **Cosine Annealing** or **One-Cycle**.

## 2. AMP (`autocast` + `GradScaler`), Gradient Accumulation, Clipping & DDP

* **FP16 vs. BF16:** FP16 (5-bit exponent → underflow → needs `GradScaler` + FP32 master weights) vs. BF16 (8-bit exponent → FP32 range → no loss scaling!).
* **Effective Batch:** $\text{micro\_batch} \times \text{accum\_steps} \times N_{\text{GPUs}}$.

```python
scaler = torch.amp.GradScaler("cuda")
optimizer.zero_grad(set_to_none=True)

for step, (x, y) in enumerate(loader):
    with torch.autocast(device_type="cuda", dtype=torch.float16):
        loss = loss_fn(model(x), y) / accum_steps
    scaler.scale(loss).backward()          # ALWAYS call backward() OUTSIDE autocast!

    if (step + 1) % accum_steps == 0:
        scaler.unscale_(optimizer)          # Mandatory ONCE before clipping!
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
        scaler.step(optimizer)              # Auto-skips if inf/NaN detected
        scaler.update()                     # Update scale ONLY at effective-batch boundary
        optimizer.zero_grad(set_to_none=True)
```

```mermaid
flowchart LR
    subgraph DP["Legacy nn.DataParallel (Slow!)"]
        P0["1 Python Process (GIL!)"] --> G0["GPU 0 Hub (replicates model every pass!)"] --> G1["GPU 1"]
    end
    subgraph DDP["Standard DistributedDataParallel (Fast!)"]
        R0["Process 0 → GPU 0"] <-->|"NCCL Ring/Tree All-Reduce<br/>(overlapped buckets · gradient_as_bucket_view=True)"| R1["Process 1 → GPU 1"]
    end
```

* **PyTorch DDP Optimization (Verified via Context7):** Setting `gradient_as_bucket_view=True` makes `.grad` tensors direct views into All-Reduce communication buckets, saving peak VRAM equal to total gradient size!
* **Checkpointing:** Save `model`, `optimizer`, `scheduler`, `scaler`, `epoch/step`, and **RNG states** (**full** on rank 0 vs. **sharded** per rank).

---

# KL University Mid-Term Scenario Playbook (3 × 15 Marks · CFAI Rubric)

### Q1 · CO1 Scenario (15M): VisionPort Campus Traffic Deployment
* **(a) [5M · BTL3]:** `[8, 20, 4, 9, 14, 5] = 60 ms`; 3× faster GPU (`9→3 ms`) yields `54 ms` (`1.11×` — Amdahl's Law). GPU A `1.8M img/$` vs. GPU B **`2.4M img/$`** (+33.3% value meeting `<= 20 ms` GPU SLO) → **pick GPU B**.
* **(b) [6M · BTL4]:** Trace shapes `(H,W,3) → (B,3,640,640) → (B,N,6)`; `20 ms` CPU preprocess + `14 ms` NMS = 56.7% → move to GPU; recompile `.plan` directly on GPU B.
* **(c) [4M · BTL5]:** `p50=8 ms, p99=190 ms` → profile dynamic-batch queue delay, CPU decode/GC spikes, and PCIe stalls before touching weights.

### Q2 · CO2 Scenario (15M): Autonomous Vehicle Real-Time Detector Compression
* **(a) [5M · BTL3]:** Per-channel vs. per-tensor, Dynamic vs. Static PTQ (calibration cache), affine `(S, Z, q, x_hat)`.
* **(b) [6M · BTL4]:** **Structured pruning** (immediate dense GEMM speedup) + **QAT with STE** (recover `>= 94%` mAP from `90%` PTQ drop).
* **(c) [4M · BTL5]:** `PyTorch → ONNX (parity check) → TensorRT` (`Conv+BN+ReLU` fusion); minimal/zero `max_queue_delay_microseconds` for safety-critical latency.

### Q3 · CO3 Scenario (15M): 2-GPU Reproducible AMP + DDP Training Failure
* **(a) [5M · BTL3]:** `accum_steps = 64 / (8 × 2) = 4`; divide micro-batch loss by `4`; FP16 5-bit underflow (`GradScaler` + FP32 master weights) vs. 8-bit BF16.
* **(b) [6M · BTL4]:** Canonical 8-line AMP loop calling `scaler.unscale_(optimizer)` **once before** `clip_grad_norm_` at effective-batch boundary, `backward()` outside `autocast`.
* **(c) [4M · BTL5]:** Migrate `DataParallel` (GIL + GPU-0) → `DDP` (`torchrun`, overlapped NCCL All-Reduce, `gradient_as_bucket_view=True`) + 6-field resumable checkpoint.
