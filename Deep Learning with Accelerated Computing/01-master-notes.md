# Deep Learning with Accelerated Computing — Zero-to-Hero Visual Study Guide (CO1–CO3)

> **Who This Guide Is Written For:** Anyone starting from absolute zero. Every single session from the official KL University Course Handout (**Lecture Sessions 1–12 & Skilling Sessions 1–15 / 24**) is explained in plain English first using real-world analogies and visual diagrams (Mermaid + ASCII), then built up to exam-grade math, verified PyTorch/TensorRT/Triton code, and full **15-mark scenario playbooks** for the **Thu, Dec 17, 2026 Mid-Term Examination** (90 min · 45 marks · 3 × 15M).

---

## Handout Session-to-Section Coverage Map (100% of Mid-Sem Syllabus)

| Handout Sessions | CO | Official Handout Topics Covered | Where to Study Below |
| :--- | :--- | :--- | :--- |
| **L1–L4** (+ S1–S8) | CO1 | VisionPort live Indian-traffic object-detection stack; training vs. inference & full lifecycle; VisionPort 6 codebase modules & **COCO JSON** format; why `.pt` checkpoint, `.onnx` graph & `.plan` TensorRT engine are NOT interchangeable; end-to-end HTTP request trace with **tensor shapes at every stage**; GPU economics (`H100`, `A100`, `L40S`, `RTX 4090`), throughput/$, Amdahl's Law, confidence threshold + NMS & course boundaries (DLAC vs. NLPL vs. EATM) | [CO1 · Sections 1–4](#co1--module-m1-the-deep-learning-system-as-a-whole-15-marks) |
| **L5–L8** (+ S9–S15) | CO2 | Inference-cost equation (latency, throughput, VRAM, power); FP32 → FP16/BF16 → INT8 → INT4; affine quantization `(S, Z)` & per-tensor vs. per-channel; PTQ (Dynamic vs. Static, calibration data & cache) vs. QAT (fake quantization + Straight-Through Estimator); structured vs. unstructured pruning (2:4 sparsity) & knowledge distillation (soft-label loss + 5 official recipes); PyTorch → ONNX (**parity report**) → TensorRT (**4 pillars**, workspace/profiles, kernel fusion); Triton, ONNX Runtime, vLLM & Static / Dynamic / Continuous batching | [CO2 · Sections 1–4](#co2--module-m2-inference-optimisation-15-marks) |
| **L9–L12** (+ S16–S24) | CO3 | PyTorch autograd (dynamic DAG, `grad_fn`, `requires_grad`, `detach()`, `no_grad()`, `inference_mode()`, custom `torch.autograd.Function`); SGD+Momentum vs. AdamW vs. Lion & LR schedules (Warmup, Cosine, One-Cycle); Mixed Precision AMP (FP16 vs. BF16, FP32 master weights, `GradScaler`), gradient accumulation, effective batch size & gradient clipping (`unscale_()` order); DDP vs. `DataParallel` (NCCL All-Reduce); full vs. sharded checkpointing & reliable resumption | [CO3 · Sections 1–4](#co3--module-m3-training-deep-networks-15-marks) |

---

# CO1 · Module M1: The Deep Learning System as a Whole (15 Marks)

## 1. VisionPort Explained From Scratch: The Fast-Food Drive-Thru Analogy

DLAC teaches **outside-in**: start with a live real-world system (**VisionPort**, detecting cars, rickshaws, and pedestrians in Indian traffic photos) and peel back the layers. Its golden rule: ***"A speedup you did not profile is a rumour."***

Imagine an express drive-thru kitchen handling traffic photos:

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

### Tensor Shape & Data Format at Every Single Stage (Handout Skilling Session 3!)

| Stage | What Happens | Data Format / Tensor Shape |
| :--- | :--- | :--- |
| **1. HTTP Request** | Raw compressed photo arrives | Binary JPEG bytes |
| **2. Decode & Letterbox** | Decompress pixels; pad aspect-ratio to square (no stretching!) | `uint8` array `(H, W, 3)` → `(640, 640, 3)` (HWC) |
| **3. Normalize & Transpose** | Divide by `255.0`, reorder channels first for PyTorch/GPU | `float32` / `float16` `(3, 640, 640)` (CHW) |
| **4. Triton Dynamic Batch** | Packs $B$ concurrent images together & copies CPU → GPU (H2D) | `(B, 3, 640, 640)` (NCHW) |
| **5. TensorRT Engine** | Runs fused neural network forward pass on GPU Tensor Cores | Output tensor e.g. `(B, N_boxes, 6)` (`config.pbtxt`: `dims: [-1, 6]`) |
| **6. Postprocessing** | Copies GPU → CPU (D2H), drops scores `< 0.50`, runs **NMS** | Clean JSON list of `{class, confidence, [x, y, w, h]}` |

* **Confidence Thresholding & NMS Made Simple:**
  * Suppose a detector outputs 4 boxes with scores `[0.95, 0.49, 0.50, 0.12]` and threshold `0.50`. Keeping `score >= 0.50` retains **`0.95` and `0.50`** (`0.49` and `0.12` vanish).
  * **NMS (Non-Maximum Suppression):** Detectors often draw 5 overlapping boxes around the *same* bus. NMS picks the highest-confidence box and deletes overlapping same-class boxes whose **IoU (Intersection over Union)** exceeds a cutoff (e.g., `0.45`).

## 2. VisionPort's 6 Codebase Modules, COCO JSON & Why 3 Model Files Aren't Interchangeable

1. **Data Pipeline:** Loads images + **COCO JSON annotations** (`images` list with `image_id`, `categories` list with `category_id`, `annotations` list with `[x, y, width, height]` bounding boxes), checks for missing/invalid boxes, applies augmentations.
2. **Architecture File:** Defines the neural network layers (backbone, neck, detection head).
3. **Training Loop:** Runs forward → loss → backward → optimizer step → LR scheduler → checkpoint save.
4. **Evaluation Harness:** Computes fixed validation accuracy (**mAP@0.5**).
5. **Optimisation Script:** Exports `PyTorch (.pt) → ONNX (.onnx) → TensorRT (.plan)`.
6. **Triton Config (`config.pbtxt`):** Tells Triton tensor shapes (`-1` = dynamic dimension), `max_batch_size`, queue delay, and GPU count.

### Why `.pt` Checkpoint, `.onnx` Graph & `.plan` Engine Are NOT Interchangeable (Handout Skilling Session 7!)

| Artifact | Analogy | What It Contains | Can It Replace the Others? |
| :--- | :--- | :--- | :--- |
| **PyTorch Checkpoint (`.pt`)** | **Chef's working notebook** | Raw weights + optimizer state + scheduler + epoch | Needed for **training/resuming**; slow for production serving |
| **ONNX Graph (`.onnx`)** | **Universal printed recipe** | Framework-independent math graph + weights | Portable across runtimes, but **not yet hardware-tuned** to a specific GPU |
| **TensorRT Engine (`.plan`)** | **Pre-baked machine program** | Fused CUDA kernels auto-tuned for **one exact GPU model** (SM count, Tensor Cores, SRAM) | Fastest inference, **cannot be trained**, and **cannot run on a different GPU architecture** (an L40S `.plan` won't run on H100!) |

## 3. Training vs. Inference & The Deep-Learning Lifecycle

| Dimension | Training (Schooling the Model) | Inference (Putting It to Work) |
| :--- | :--- | :--- |
| **Passes Run** | Forward + **Backward pass** + Optimizer update | **Forward pass ONLY** (`torch.inference_mode()`) |
| **GPU Memory (VRAM)** | **Huge:** Weights + Gradients + Optimizer states (2× for Adam) + **Saved Activations** | **Small:** Weights + temporary working buffers |
| **Primary Metrics** | Samples/sec, time-to-convergence | **`p99` tail latency (ms)**, **Throughput/$**, Power (W) |
| **Batch Size & Precision** | Large batches (`32–4096`); FP32 / AMP | Small/dynamic batches (`1–32`); FP16 / INT8 / INT4 |

* **Lifecycle Ripple Rule:** If you change input size or pixel normalization during training without updating preprocessing in Triton serving, accuracy collapses silently even though zero code crashes!

## 4. GPU Economics, Amdahl's Law & Course Boundaries

$$\text{Throughput per Dollar} = \frac{\text{Throughput (images/sec)} \times 3600}{\text{Hourly Cost (\$/hr)}}$$

| GPU | Architecture | VRAM | Key Precisions | Illustrative $/hr | Best Workload Fit |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **H100** | Hopper | 80 GB HBM3 | FP8, FP16, BF16, TF32 | $2.00 – $8.00 | Giant LLM training & extreme serving |
| **A100** | Ampere | 40 / 80 GB HBM2e | FP16, BF16, TF32, INT8 | $1.00 – $5.00 | Enterprise DL training & heavy serving |
| **L40S** | Ada Lovelace | 48 GB GDDR6 | FP8, FP16, BF16, INT8 | $0.70 – $3.00 | **Best Throughput/$** for CV & GenAI inference! |
| **RTX 4090** | Ada Lovelace | 24 GB GDDR6X | FP8, FP16, BF16, INT8 | $0.30 – $1.50 | Student labs, local prototyping |

* **4-Step GPU Pick Rule:** (1) Does model+batch fit in **VRAM**? → (2) Does it meet **`p99` latency SLO**? → (3) Compute **Throughput/$** → (4) Pick the **cheapest GPU** that passes! *(Classroom M1-S3: GPU A `1500 img/s @ $3/h` = `1.8M img/$` vs. GPU B `600 img/s @ $0.90/h` = **`2.4M img/$`** → GPU B wins by +33.3%!)*
* **Amdahl's Law Trap:** If your 6 pipeline stages take `[8, 20, 4, 9, 14, 5] = 60 ms`, speeding up the `9 ms` GPU stage by **3×** (`9 → 3 ms`) only shrinks total latency to **`54 ms`** (`1.11×` speedup!) because `20 ms` CPU preprocessing + `14 ms` NMS dominate 56.7% of the time!
* **Course Boundaries:** **DLAC** (CV/DL depth, CUDA, TensorRT, Triton, training scale) · **NLPL/GALE** (LLMs, tokenization, RAG, PEFT) · **EATM** (TinyML on microcontrollers like ESP32/STM32).

---

# CO2 · Module M2: Inference Optimisation (15 Marks)

## 1. The Inference-Cost Equation & Quantization (Shrink Numbers to Go Faster)

Every deployment juggles 4 linked knobs: **Latency (ms)**, **Throughput (req/s)**, **GPU VRAM (GB)**, and **Power (W)**.

**What is Quantization (Zero-Knowledge Analogy)?** Imagine measuring room temperature as `24.3819274 °C` (**FP32** — 32 bits, 4 bytes) vs. just rounding it to **`24 °C`** (**INT8** — 8 bits, 1 byte). You shrink memory **4×** and let GPU INT8 Tensor Cores multiply **2–4× faster** with almost zero real-world error!

| Format | Size per Weight | Memory vs. FP32 | 7B Model Weights VRAM | Key Trait |
| :--- | :--- | :--- | :--- | :--- |
| **FP32** | 32-bit (**4 B**) | $1\times$ | **28 GB** (OOM on 24 GB 4090!) | Full baseline training precision |
| **FP16** | 16-bit (**2 B**) | **$2\times$ smaller** | **14 GB** | 5-bit exponent (narrow range); 2× Tensor Core speed |
| **BF16** | 16-bit (**2 B**) | **$2\times$ smaller** | **14 GB** | **8-bit exponent** (same range as FP32—drop-in safe!) |
| **INT8** | 8-bit (**1 B**) | **$4\times$ smaller** | **7 GB** | 2–4× faster INT8 Tensor Cores; needs `(S, Z)` calibration |
| **INT4** | 4-bit (**0.5 B**) | **$8\times$ smaller** | **3.5 GB** | Extreme compression; needs group scaling or QAT |

### Affine Quantization Math & Per-Tensor vs. Per-Channel
To squeeze real numbers $x \in [\alpha, \beta]$ onto integer ticks $[q_{\min}, q_{\max}]$:
$$S = \frac{\beta - \alpha}{q_{\max} - q_{\min}}, \quad Z = \text{round}\!\left(q_{\min} - \frac{\alpha}{S}\right), \quad q = \text{clamp}\!\left(\text{round}\!\left(\frac{x}{S}\right) + Z,\; q_{\min},\; q_{\max}\right), \quad \hat{x} = S(q - Z)$$
* *Whiteboard Worked Example:* Map $x = 0.5$ from $[-1.0, 1.0]$ into UINT8 $[0, 255]$:
  $S = 2.0/255 = 0.007843$; $Z = \text{round}(0 - (-1.0/0.007843)) = \mathbf{128}$; $q = \text{round}(0.5/0.007843) + 128 = 64 + 128 = \mathbf{192}$; dequantized $\hat{x} = 0.007843 \times (192 - 128) = \mathbf{0.502}$ (error just `0.002`!).
* **Per-Tensor vs. Per-Channel:** Imagine grading 64 classes on one giant curve (**Per-Tensor**): if 1 outlier channel has weights up to `100` while 63 channels live in `[-0.5, 0.5]`, those 63 channels get crushed to `0`! **Per-Channel** gives every output filter its own `(S_c, Z_c)` ruler—protecting accuracy cleanly.

## 2. PTQ (Static vs. Dynamic) vs. QAT (Straight-Through Estimator)

```mermaid
flowchart TD
    Start["Trained FP32 Model"] --> PTQ["Try PTQ First<br/>(Fast, no retraining!)"]
    PTQ --> Dyn["Dynamic PTQ<br/>Weights quantized offline;<br/>activations scaled on the fly (FC/RNN)"]
    PTQ --> Stat["Static PTQ<br/>Run Calibration Dataset to record<br/>activation ranges & calibration cache (CNNs)"]
    Stat --> Check{"Meets Accuracy<br/>e.g. >= 94%?"}
    Check -- "Yes" --> Ship["Export to TensorRT INT8!"]
    Check -- "No (e.g. 95%→90%)" --> QAT["Use QAT (Quantization-Aware Training)<br/>Insert fake-quantize nodes during fine-tuning<br/>+ STE passes gradients through round()"]
```

* **Why QAT Needs the Straight-Through Estimator (STE):** The `round()` staircase function is flat almost everywhere, so its calculus derivative is **zero** ($\frac{d}{dx}\text{round}(x) = 0$)—backpropagation would completely die! **STE** solves this with a clever trick: during the forward pass, round the numbers normally (**fake quantization**); during the backward pass, pretend `round()` wasn't there ($\frac{\partial \hat{x}}{\partial x} = 1$ inside clamp bounds) so weights learn to compensate for rounding error!

## 3. Pruning & Knowledge Distillation (+ 5 Official Compression Recipes)

* **Unstructured vs. Structured Pruning:**
  * **Unstructured Pruning** pokes tiny random holes (zeroes individual weights) across a weight matrix. Looks tiny on paper, **but** standard dense GPU hardware still multiplies zeros unless you use **NVIDIA 2:4 Structured Sparsity** (2 zeros in every 4 contiguous values → up to 2× Tensor Core speedup).
  * **Structured Pruning** chops off entire convolution filters or Transformer attention heads—literally shrinking matrix dimensions for **instant GPU speedup** with zero special kernels!
* **Knowledge Distillation (Teacher → Student):** A small **student** (e.g., 1B) learns from a giant **teacher** (7B) by copying the teacher's **softened probabilities** (temperature $T > 1$ reveals *"dark knowledge"* like *"this cat looks 15% like a fox and 0.001% like a truck"*):
  $$\mathcal{L}_{\text{distill}} = \alpha\,\mathcal{L}_{\text{CE}}(y, \sigma(z_s)) + (1 - \alpha)\,T^2\,\text{KL}\!\left(\sigma(z_t / T)\;\|\;\sigma(z_s / T)\right)$$
* **5 Official Classroom Compression Recipes (`M2-S7`):**
  1. **Mobile Image Classification** → Quantization + Knowledge Distillation
  2. **Autonomous Vehicle Real-Time Object Detection** → Structured Pruning + FP16/INT8 Quantization + Fine-Tuning
  3. **Medical Image Classification (accuracy-critical)** → Mild Structured Pruning + Knowledge Distillation
  4. **IoT Smart Agriculture** → Knowledge Distillation + INT8 Quantization
  5. **Large Language Model Deployment** → Quantization (INT8 / INT4)

## 4. ONNX → TensorRT Compilation & Triton Batching

```mermaid
flowchart LR
    PT["PyTorch (.pt)"] --> ONNX["ONNX (.onnx)<br/>+ Parity Check vs PyTorch"]
    ONNX --> TRT["TensorRT Builder (trtexec)<br/>1. Layer/Kernel Fusion (Conv+BN+ReLU)<br/>2. FP16/INT8 Precision Opt<br/>3. GPU Kernel Auto-Tuning<br/>4. Tensor Memory Reuse"]
    TRT --> Plan["GPU Engine (.plan)"] --> Serve["Triton / ONNX Runtime / vLLM"]
```

* **Why Kernel Fusion Gives 3–6× Speedup:** In eager PyTorch, `Conv → BatchNorm → ReLU` writes results out to slow GPU **HBM** and reads them back 3 separate times. TensorRT welds all 3 into **ONE fused kernel** keeping values in ultra-fast on-chip registers/SRAM! Always run a **parity check** (compare PyTorch vs. ONNX/TensorRT output tensors on identical images within numerical tolerance).
* **Batching Modes (Verified via `triton-inference-server/server`):**
  * **Static Batching:** Rigid batch size $B$ (wastes GPU if traffic is light).
  * **Dynamic Batching (Triton):** Auto-enabled for TensorRT when `max_batch_size > 1` **and no scheduler is explicitly set**. `max_queue_delay_microseconds` is an **upper cap**—Triton fires early as soon as a preferred batch fills (huge throughput boost, tiny bounded queue wait).
  * **Continuous Batching (vLLM):** For variable-length LLM replies—swaps out finished sequences at *every single decode step* so short answers never wait for long essays!

---

# CO3 · Module M3: Training Deep Networks (15 Marks)

## 1. PyTorch Autograd: How Neural Networks Learn Automatically

Imagine building a calculator tape while doing forward math: every time PyTorch adds or multiplies tensors with `requires_grad=True`, it draws a **dynamic computation graph (DAG)** on the fly (`define-by-run`), tagging each result with a `grad_fn` pointer back to the operation that made it.
* Calling `loss.backward()` walks backward down the tape applying the chain rule and **adds (`+=`)** gradients into `.grad`. *(That's why forgetting `optimizer.zero_grad(set_to_none=True)` accidentally mixes yesterday's gradients into today's step!)*
* **Gradient Contexts (Handout Skilling Session 38):** `detach()` severs a tensor from the graph; `torch.no_grad()` disables gradient tracking to save VRAM; `torch.inference_mode()` is even faster for pure serving. Subclass `torch.autograd.Function` (`forward` + `backward`) to write custom gradients like **STE**!

## 2. Optimizers (SGD+Momentum vs. AdamW vs. Lion) & Learning-Rate Schedules

| Optimizer | Plain-English Intuition | Optimizer Memory / Param | Best Fit |
| :--- | :--- | :--- | :--- |
| **SGD + Momentum** | Heavy bowling ball rolling downhill—momentum smooths zig-zags | **1 state** ($v$) | Vision CNNs (ResNet/YOLO — generalizes super well!) |
| **AdamW** | Smart hiker taking big steps on flat ground, tiny steps on steep cliffs + **decoupled weight decay** | **2 states** ($m, v$) | **Default workhorse** for Transformers & general DL |
| **Lion** | Uses only the **sign** (`+1` / `-1`) of momentum with decoupled decay | **1 state** ($m$ — **half AdamW's VRAM!**) | Large-batch vision/LLM runs where VRAM is tight |

> **Why AdamW Beats Adam + L2:** Vanilla Adam+L2 folds weight decay inside the gradient and divides it by $\sqrt{\hat{v}_t}$, making regularization swing wildly across weights. **AdamW** applies weight decay directly to weights $\theta \leftarrow \theta - \eta\lambda\theta$ cleanly!

* **Learning-Rate Schedules:** **Linear Warmup** (gentle ramp `0 → lr_max` over first 2–5% of steps so noisy early Adam estimates don't blow up weights) → **Cosine Annealing** (smooth cosine curve down into wide, flat minima) OR **One-Cycle Policy** (ramp up high to regularize, then anneal low for fast super-convergence).

## 3. Mixed Precision (AMP), Gradient Accumulation & Gradient Clipping

* **Why FP16 Needs `GradScaler` (and BF16 Does Not):**
  * **FP16** has only **5 exponent bits** (smallest normal $\approx 6\times 10^{-5}$)—tiny gradients silently round down to **zero (underflow)**! **`GradScaler`** multiplies the loss by a huge factor (e.g., `65,536`) before `.backward()` so gradients survive in FP16, then divides them back down before updating **FP32 master weights** (automatically skipping a step & halving the scale if `inf`/`NaN` appears).
  * **BF16** has **8 exponent bits** (exact same dynamic range as FP32!) → **no `GradScaler` needed!**
* **Gradient Accumulation & Effective Batch Size:** Can't fit batch `64` in GPU VRAM? Run 4 micro-batches of `8` across 2 GPUs, dividing each loss by `4`:
  $$\text{Effective Batch Size} = \text{Micro-Batch} \times \text{Accumulation Steps} \times N_{\text{GPUs}}$$
* **Gradient Clipping (`clip_grad_norm_` vs. `clip_grad_value_`):** Stops exploding gradients. Always prefer **by norm** (scales full vector preserving direction). **CRITICAL RULE (Verified via PyTorch Docs):** Always call **`scaler.unscale_(optimizer)` ONCE strictly BEFORE `clip_grad_norm_`** (calling it twice before `step()` raises `RuntimeError`; clipping before unscaling clips against the wrong scaled norm!).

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

## 4. Multi-GPU Training (`DDP` vs. `DataParallel`) & Resumable Checkpointing

```mermaid
flowchart LR
    subgraph DP["Legacy nn.DataParallel (Slow!)"]
        P0["1 Python Process (GIL bottleneck!)"] --> G0["GPU 0 (Overloaded hub:<br/>scatters weights & gathers all outputs!)"]
        G0 --> G1["GPU 1"]
    end
    subgraph DDP["Standard DistributedDataParallel (Fast!)"]
        R0["Process 0 → GPU 0"] <-->|"NCCL Ring/Tree All-Reduce<br/>(overlapped with backward buckets!)"| R1["Process 1 → GPU 1"]
    end
```

* **Checkpointing Discipline ("Always Be Able to Resume"):** Save all **6 items**: `model.state_dict()`, `optimizer.state_dict()`, `scheduler.state_dict()`, `scaler.state_dict()`, `epoch/step`, and **RNG states**. Use **full checkpointing** (Rank 0 saves one file — simple for DDP) vs. **sharded checkpointing** (each rank saves its own shard in parallel — prevents CPU OOM on giant models).

---

# KL University Mid-Term Scenario Playbook (3 × 15 Marks · CFAI Rubric)

### Q1 · CO1 Scenario (15M): VisionPort Campus Traffic Deployment
*Scenario:* VisionPort's pipeline measures `[8 ms gateway, 20 ms CPU preprocess, 4 ms batching, 9 ms TensorRT GPU, 14 ms NMS/post, 5 ms serialize]`. GPU-tier SLO `<= 20 ms`. GPU A: `1,500 img/s @ $3.00/h, GPU p99=11 ms`; GPU B: `600 img/s @ $0.90/h, GPU p99=18 ms`.
* **(a) [5M · BTL3]:** Total = `60 ms`; 3× faster GPU (`9→3 ms`) drops total only to `54 ms` (`1.11×` — Amdahl's Law). GPU A = `1.8M img/$` vs. GPU B = **`2.4M img/$`** (+33.3% value while meeting GPU SLO `<= 20 ms`) → **pick GPU B**.
* **(b) [6M · BTL4]:** Trace tensor shapes `(H,W,3) → (B,3,640,640) → (B,N,6)`; `20 ms` CPU preprocess + `14 ms` NMS = 56.7% of latency → move resize/NMS to GPU; recompile `.plan` on GPU B directly (hardware-specific!).
* **(c) [4M · BTL5]:** For `p50=8 ms, p99=190 ms`, profile dynamic-batch queue delay, CPU decode/GC spikes, and H2D/D2H PCIe stalls before altering weights.

### Q2 · CO2 Scenario (15M): Autonomous Vehicle Real-Time Detector Compression
*Scenario:* FP32 detector (`95%` mAP) drops to `90%` mAP under Static INT8 PTQ (safety floor `>= 94%`).
* **(a) [5M · BTL3]:** Explain per-channel vs. per-tensor (outlier protection), Dynamic vs. Static PTQ (calibration dataset/cache), and affine `(S, Z, q, x_hat)`.
* **(b) [6M · BTL4]:** Apply **structured pruning** (removes whole filters for immediate GEMM speedup) + **QAT with STE** (fake-quantize forward + identity gradient backward to recover `>= 94%` mAP).
* **(c) [4M · BTL5]:** Export `PyTorch → ONNX (parity check) → TensorRT` (`Conv+BN+ReLU` fusion); set tiny/zero `max_queue_delay_microseconds` for safety-critical vehicle latency vs. high-throughput cloud batching.

### Q3 · CO3 Scenario (15M): 2-GPU Reproducible AMP + DDP Training Failure
*Scenario:* 2-GPU FP16 run (`micro_batch=8`, target `effective_batch=64`) hits `NaN` loss and scales poorly under `nn.DataParallel`.
* **(a) [5M · BTL3]:** `accum_steps = 64 / (8 × 2) = 4`; divide micro-batch loss by `4`; explain FP16's 5-bit exponent underflow (`GradScaler` + FP32 master weights) vs. 8-bit BF16.
* **(b) [6M · BTL4]:** Provide the canonical 8-line AMP loop calling `scaler.unscale_(optimizer)` **once before** `clip_grad_norm_` at the effective-batch boundary, with `backward()` outside `autocast`.
* **(c) [4M · BTL5]:** Migrate `DataParallel` (GIL + GPU-0 hotspot) → `DDP` (`torchrun`, overlapped NCCL All-Reduce) and save all 6 resumable checkpoint fields.
