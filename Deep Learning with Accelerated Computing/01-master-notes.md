# Deep Learning with Accelerated Computing — Complete Deep-Dive Study Guide (CO1–CO3)

> **Exam Target:** Thursday, Dec 17, 2026 · 10:00–11:30 AM IST · **45 Marks · 90 Minutes** (`Q1 = CO1 · 15M`, `Q2 = CO2 · 15M`, `Q3 = CO3 · 15M`)
>
> **How to Use This Guide:** Every single topic from the official KL University Course Handout (**Lecture Sessions 1–12 & Skilling Sessions 1–24**), ALL 12 official classroom decks & notes (**`M1-S1`–`M1-S4`**, **`M2-S5`–`M2-S8`**, **`M3-S9`–`M3-S12`**), *Drishti* SLM, Context7-verified PyTorch AMP/`torch.onnx.export`/`torch.utils.checkpoint` docs, and DeepWiki-verified PyTorch DDP & NVIDIA Triton internals is explained from scratch in plain English—with analogies, Mermaid/ASCII diagrams, full whiteboard math, verified code, and 15-mark scenario playbooks.

---

## Complete Handout & Lecture Slide Coverage Map (Sessions 1–12)

| Sessions | CO | Detailed Topics Covered |
| :--- | :---: | :--- |
| **M1-S1 – S4** | **CO1** | DLAC Covenant (*"A speedup you did not profile is a rumour"*) · VisionPort 8-Stage Drive-Thru Stack & Exact Tensor Shapes at Every Stage · Confidence Thresholding & Non-Maximum Suppression (NMS) · 6 VisionPort Codebase Modules & COCO JSON Format · Why `.pt`, `.onnx`, and `.plan` Are NOT Interchangeable · Training vs. Inference & Lifecycle Ripple · GPU Economics (`H100`, `A100`, `L40S`, `RTX 4090`) & Throughput/$ · Amdahl's Law & Tail Latency (`p50=8ms / p99=190ms`) · Course Boundaries (DLAC vs. NLPL/GALE vs. EATM) |
| **M2-S5 – S8** | **CO2** | Inference-Cost Equation (`Latency, Throughput, VRAM, Power`) · **7 Core Inference Formulas & LLM Serving Math** (`TTFT + (N-1)×TPOT`, `1/TPOT`, Energy `Wh/kWh`, `inf/J`, Little's Law Concurrency) · 3 Official Deployment Constraint Numericals (7B on 16 GB GPU → INT8; 100-tok `<3s`; `1M×300` in 8h = `10,417 tok/s`) & 4-Step Precision Method · Affine Quantization `(S, Z, q, x_hat)` & Per-Channel vs. Per-Tensor · Dynamic vs. Static PTQ (Calibration Cache) vs. QAT (Fake Quantization + STE) · Structured vs. Unstructured Pruning (`2:4` Tensor Cores; why 90% sparsity ≠ 10× speed) · Knowledge Distillation (`CE + T²·KL`) & 5 Official Compression Recipes · `PyTorch → ONNX` (`dynamo=True`, `dynamic_shapes`, `verify_onnx_program`) → `TensorRT` (**4 Pillars** & Opt Profiles) · Static vs. Triton Dynamic Batching (DeepWiki Verified) vs. vLLM Continuous Batching |
| **M3-S9 – S12** | **CO3** | PyTorch Autograd (`requires_grad`, dynamic DAG, `grad_fn`, house-price & `MSELoss=5.6667`, `zero_grad`, `detach()`, `no_grad()`, `inference_mode()`, custom `autograd.Function`) · Optimisers (`SGD+Momentum`, `AdamW` decoupled decay, `Lion` 1-state) · LR Schedules (Warmup, Step, Cosine, One-Cycle, Reduce-on-Plateau), 6 Classroom Scenarios & 4-Step Exam Formula · **3-Way GPU Memory Toolkit:** AMP (FP16 5-bit `GradScaler` vs. BF16 8-bit) vs. Gradient Accumulation (`micro×accum×N_GPUs`) vs. Gradient Checkpointing (`use_reentrant=False`) · Exact Context7-Verified AMP + `unscale_()` Clipping Loop · PyTorch DDP 6-Step Workflow (`init_process_group`, `LOCAL_RANK`, `DistributedSampler` + `set_epoch()`, `bucket_cap_mb` overlapped NCCL All-Reduce, `gradient_as_bucket_view=True`) vs. `DataParallel` · 4-GPU Traffic-Signal Scenario (`51,200` imgs, `200` steps/epoch) · Full vs. Sharded Checkpointing & Atomic `os.replace(tmp, CKPT)` |

---

# CO1 · Module M1: The Deep Learning System as a Whole (15 Marks)

## 1. VisionPort Explained From Scratch: The Fast-Food Drive-Thru Analogy

DLAC teaches **outside-in**: start from a real production computer-vision service (**VisionPort**, detecting cars, auto-rickshaws, and pedestrians in Indian traffic photos) and measure every millisecond before tuning anything. Its golden rule: ***"A speedup you did not profile is a rumour."***

```mermaid
flowchart LR
    C["1. Traffic Camera<br/>Sends raw JPEG"] --> GW["2. API Gateway<br/>Auth, validate,<br/>rate-limit"]
    GW --> Pre["3. CPU Preprocess<br/>Decode JPEG, Letterbox 640×640,<br/>Normalize 0..1, HWC→CHW"]
    Pre --> Tri["4. Triton Server<br/>Dynamic Batcher<br/>(B, 3, 640, 640)"]
    Tri --> TRT["5. TensorRT (.plan)<br/>Fused GPU Kernels<br/>(FP16 / INT8)"]
    TRT --> GPU["6. GPU Execution<br/>CUDA Grid→Blocks→Threads<br/>& Tensor Cores"]
    GPU --> Post["7. Postprocess<br/>Conf >= 0.50, Unscale,<br/>NMS"]
    Post --> Out["8. JSON Response<br/>Class + Score + [x,y,w,h]"]
```

### Exact Tensor Shapes & Data Formats at Every Stage (Skilling Session 3)

| Stage | Operation Performed | Exact Data Format / Tensor Shape |
| :--- | :--- | :--- |
| **1. HTTP Request** | Compressed photo arrives over network | Binary JPEG bytes |
| **2. Decode & Letterbox** | Decompress pixels & pad aspect ratio to square (avoids squashing objects!) | `uint8` `(H, W, 3)` → `(640, 640, 3)` (HWC) |
| **3. Normalize & Transpose** | Divide pixels by `255.0`; move channels first for GPU kernels | `float32` / `float16` `(3, 640, 640)` (CHW) |
| **4. Triton Dynamic Batch** | Packs $B$ concurrent images & copies CPU → GPU (H2D over PCIe) | `(B, 3, 640, 640)` (NCHW) |
| **5. TensorRT Engine** | Runs fused neural network forward pass on GPU Tensor Cores | `(B, N_boxes, 6)` (`config.pbtxt`: `dims: [-1, 6]`, `-1` = dynamic count) |
| **6. Postprocessing** | Copies GPU → CPU (D2H), filters scores `< 0.50`, runs **NMS** | Clean JSON list of `{class, confidence, [x, y, w, h]}` |

* **Confidence Thresholding & NMS Made Simple:**
  * On candidate scores `[0.95, 0.49, 0.50, 0.12]` with threshold `0.50`, keeping `score >= 0.50` retains **`0.95` and `0.50`** (`0.49` and `0.12` are discarded).
  * **NMS (Non-Maximum Suppression):** Detectors routinely draw 4–5 overlapping boxes around the *same* bus. NMS keeps the highest-confidence box and deletes any same-class neighbor whose **IoU (Intersection over Union)** exceeds a threshold (e.g., `0.45`).

---

## 2. Six Codebase Pieces, COCO JSON & Why `.pt`, `.onnx`, `.plan` Are NOT Interchangeable

* **VisionPort's 6 Codebase Modules:** (1) **Data Pipeline** (loads images + **COCO JSON** with 3 top-level keys: `images` [`image_id`], `categories` [`category_id`], and `annotations` [`[x, y, width, height]` bounding boxes]), (2) **Architecture File**, (3) **Training Loop**, (4) **Evaluation Harness (`mAP@0.5`)**, (5) **Optimisation Script (`PyTorch → ONNX → TensorRT`)**, (6) **Triton `config.pbtxt`**.

| Model Artifact | Kitchen Analogy | What It Stores Inside | Can It Replace the Others? |
| :--- | :--- | :--- | :--- |
| **PyTorch Checkpoint (`.pt`)** | **Chef's working notebook** | Weights + optimizer states + LR scheduler + epoch | Needed for **training & resuming**; slow for production serving |
| **ONNX Graph (`.onnx`)** | **Universal printed recipe** | Framework-independent math graph + weights | Portable across runtimes, **not yet tuned to your GPU** |
| **TensorRT Engine (`.plan`)** | **Pre-baked machine binary** | Fused CUDA kernels auto-tuned for **one exact GPU architecture** (SM count, SRAM, Tensor Cores) | Fastest serving, **cannot train**, and **NOT portable across GPU models** (an L40S `.plan` will NOT run on an H100!) |

---

## 3. Training vs. Inference, GPU Economics & Amdahl's Law

| Dimension | Training (Schooling the Model) | Inference (Serving Live Users) |
| :--- | :--- | :--- |
| **Passes Executed** | Forward + **Backward pass** + Optimizer step | **Forward pass ONLY** (`torch.inference_mode()`) |
| **VRAM Consumers** | Weights + Gradients + Optimizer states (`2×` for AdamW) + **Saved Activations** | Weights + KV cache / working buffers |
| **Primary Metrics** | Samples/sec, time-to-convergence | **`p99` tail latency (ms)**, **Throughput/$**, Power (W) |

* **Lifecycle Ripple Rule:** Changing input resolution or pixel normalization in training without updating Triton preprocessing causes silent accuracy collapse with zero code exceptions!
* **GPU Economics & 4-Step Selection Rule:**
  $$\text{Throughput per Dollar} = \frac{\text{Throughput (images/sec)} \times 3,600}{\text{Hourly Cost (\$/hr)}}$$
  * **4-Step Pick:** (1) Fits in **VRAM**? → (2) Meets **`p99` SLO**? → (3) Compute **Throughput/$** → (4) Pick the **cheapest passing GPU**!
  * *Classroom M1-S3 Worked Check:* GPU A (`1,500 img/s @ $3.00/hr`) = `1,800,000 img/$` vs. GPU B (`600 img/s @ $0.90/hr`) = **`2,400,000 img/$`** → **GPU B delivers +33.3% more value per dollar!** *(Compare `H100 80G` giant LLM training, `A100 40/80G` enterprise training, **`L40S 48G` CV/GenAI inference value king**, `RTX 4090 24G` lab prototyping.)*
* **Amdahl's Law & Tail Latency (`p50=8 ms, p99=190 ms`):** If 6 pipeline stages take `[8, 20, 4, 9, 14, 5] = 60 ms`, making the `9 ms` GPU stage **3× faster** (`9 → 3 ms`) drops total latency only to **`54 ms`** (**`1.11×` speedup!**) because `20 ms` CPU preprocess + `14 ms` postprocess dominate **56.7%** of total time! For `p50=8 ms` vs. `p99=190 ms`, profile **dynamic-batch queue delay, CPU decode/GC spikes, and PCIe H2D/D2H stalls** before modifying model weights!
* **Course Boundaries:** **DLAC** (CV/DL depth, CUDA, TensorRT/Triton, training scale) · **NLPL/GALE** (LLMs, tokenization, RAG, PEFT) · **EATM** (TinyML on microcontrollers like ESP32/STM32).

---

# CO2 · Module M2: Inference Optimisation (15 Marks · `M2-S5`–`M2-S8`)

## 1. The Inference-Cost Equation, 7 Core Formulas & LLM Serving Math (`M2-S5`)

Every deployment balances four linked variables: **Latency (ms)**, **Throughput (req/s)**, **GPU Memory (VRAM)**, and **Power (W)**—driving batch size to `1` lowers latency but starves GPU Tensor Cores, crushing throughput/$!

| Metric | Exact Formula | Whiteboard Practice Check (`M2-S5 Notes`) |
| :--- | :--- | :--- |
| **Total Latency** | $\sum \text{stage times}$ (`Output Time - Input Time`) | `8 + 15 + 5 = 28 ms` |
| **Throughput** | $\text{Inputs Processed} / \text{Total Time}$ | `600 images / 12 s = 50 img/s` |
| **Weight Memory** | $\text{Params} \times (\text{Bits} / 8)$ | `50M × 32 / 8 = 200 MB` |
| **% Memory Reduction** | $\frac{\text{Orig} - \text{New}}{\text{Orig}} \times 100$ | `800 MB → 200 MB = 75% reduction` |
| **Energy & Energy Efficiency** | $\text{Power} \times \text{Time}$ ; $\text{Inferences} / \text{Energy}$ | `250 W × 4 h = 1,000 Wh (1 kWh)`; `10,000 / 100 J = 100 inf/J` |
| **End-to-End LLM Latency** | $\text{TTFT} + (N - 1) \times \text{TPOT}$ | `200 ms + 99 × 20 ms = 2,180 ms` (FP16) |
| **Per-User Speed & Concurrency** | $1 / \text{TPOT}$ ; $\text{Concurrency} = \text{Throughput} \times \text{Latency}$ | Batch Decode = `(B × tok/step) / step_time` |

### Why Lower Precision Speeds Up Decoding & Three Official `M2-S5` Deployment Numericals
Autoregressive decoding is **memory-bandwidth bound**—halving weight bytes (`FP32 4 B → FP16/BF16 2 B → INT8 1 B → INT4 0.5 B`) roughly halves HBM read time (`1× → ~2× → ~4× → ~8×` ideal; large-batch compute-bound prefill gains less, and INT4 dequantization overhead trims theoretical gains).
* **4-Step Precision Decision Method:** (1) Check **Memory** → (2) Check **Latency / Throughput** → (3) Check **Accuracy** → (4) Pick the **lowest precision that passes all three!**
  1. **Memory Scenario (7B on 16 GB GPU, 2 GB CUDA overhead → 14 GB free):** FP32 `28 GB` (OOM) · FP16 `14 GB` (`0 GB` for KV cache → fails!) · **INT8 `7 GB` (`7 GB` KV cache → sensible default!)** · INT4 `3.5 GB` (`10.5 GB` KV cache → only if higher concurrency/longer context needed & accuracy passes).
  2. **Latency Scenario (`100` tokens within `< 3 s`, `TTFT = 200 ms`, FP16 `TPOT = 20 ms`):** FP16 = `200 + 99×20 = 2,180 ms` (passes!), INT8 (`~10 ms`) = `1,190 ms`, INT4 (`~5 ms`) = `695 ms`.
  3. **Throughput Scenario (`1,000,000` reqs × `300` tokens in `8 hours`):** Required = $\frac{3 \times 10^8}{8 \times 3,600} = \mathbf{10,417\text{ tok/s}}$. If FP16 gives `4,000 tok/s` and INT8 gives `8,000 tok/s`, both miss → need larger batch, multiple GPUs, or INT4 + accuracy audit!

---

## 2. Affine Quantization, PTQ vs. QAT (STE), Pruning & Distillation (`M2-S6`–`S7`)

### Plain-English Intuition — Rounding Room Temperature
Instead of storing every weight as `24.3819274` (**FP32**, 4 bytes), quantization maps a real range $[\alpha, \beta]$ onto compact integer ticks $[q_{\min}, q_{\max}]$ (**INT8**, 1 byte)—cutting VRAM **4×** and unlocking fast INT8 Tensor Cores!

$$S = \frac{\beta - \alpha}{q_{\max} - q_{\min}}, \quad Z = \text{round}\!\left(q_{\min} - \frac{\alpha}{S}\right), \quad q = \text{clamp}\!\left(\text{round}\!\left(\frac{x}{S}\right) + Z,\; q_{\min},\; q_{\max}\right), \quad \hat{x} = S(q - Z)$$

* **Whiteboard Worked Example:** Quantize $x = 0.5$ from $[-1.0, 1.0]$ to UINT8 $[0, 255]$:
  $S = 2.0 / 255 = 0.007843$ · $Z = \text{round}(0 - (-1.0 / 0.007843)) = \text{round}(127.5) = \mathbf{128}$ *(round-half-to-even)* · $q = \text{round}(0.5 / 0.007843) + 128 = 64 + 128 = \mathbf{192}$ · Dequantized $\hat{x} = 0.007843 \times (192 - 128) = \mathbf{0.502}$ (error just `0.002`!).
* **Why Per-Channel Beats Per-Tensor:** Imagine grading 64 classes on one giant curve (**Per-Tensor**): if 1 outlier channel spans `[-100, +100]` while 63 channels live in `[-0.5, +0.5]`, those 63 channels collapse to `0`! **Per-Channel** gives every output filter its own $(S_c, Z_c)$ ruler, preserving full accuracy.

### PTQ (Dynamic vs. Static) vs. QAT & The Straight-Through Estimator (STE)

```mermaid
flowchart TD
    Start["Trained FP32 Model"] --> PTQ["Try PTQ First (Fast, no retraining!)"]
    PTQ --> Dyn["Dynamic PTQ<br/>Weights quantized offline; activations scaled on-the-fly (FC/RNN)"]
    PTQ --> Stat["Static PTQ<br/>Calibration dataset fixes activation (S, Z) & cache (CNNs)"]
    Stat --> Gate{"Accuracy >= target<br/>(e.g. >= 94%)?"}
    Gate -- "Yes" --> TRT["Export to TensorRT INT8!"]
    Gate -- "No (95%→90%)" --> QAT["QAT (Quantization-Aware Training)<br/>Fake-quantize nodes during fine-tuning<br/>+ STE passes grad (d_x_hat/dx = 1) through round()"]
```

* **Why QAT Needs STE:** The staircase `round()` function has derivative **`0` almost everywhere**—backpropagation dies! **STE** applies `round()` normally in the forward pass (**fake quantization**), and pretends `round()` is the identity ($\frac{\partial \hat{x}}{\partial x} = 1$ inside clamp bounds) during the backward pass so weights learn to survive INT8 rounding!

### Pruning, Knowledge Distillation & 5 Official Recipes (`M2-S7`)
* **Structured vs. Unstructured Pruning:** **Structured pruning** deletes entire convolution filters or attention heads—shrinking matrix dimensions for **immediate GPU speedup**. **Unstructured pruning** zeroes scattered individual weights—**90% sparsity does NOT give 10× speedup** on dense GPUs unless hardware supports **NVIDIA 2:4 Structured Sparsity** (2 zeros in every 4 contiguous values → up to 2× Tensor Core speedup)!
* **Knowledge Distillation (Teacher → Student):** Small student copies a giant teacher's softened probabilities ($T > 1$ exposes *"dark knowledge"*):
  $$\mathcal{L}_{\text{distill}} = \alpha\,\mathcal{L}_{\text{CE}}(y, \sigma(z_s)) + (1 - \alpha)\,T^2\,\text{KL}\!\left(\sigma(z_t / T)\;\|\;\sigma(z_s / T)\right)$$
* **5 Official Classroom Compression Recipes:** (1) **Mobile Image Classification** → Quantization + Distillation · (2) **Autonomous Vehicle Detection** → Structured Pruning + FP16/INT8 + Fine-Tuning · (3) **Medical Imaging** → Mild Structured Pruning + Distillation · (4) **IoT Smart Agriculture** → Distillation + INT8 · (5) **LLM Deployment** → INT8 / INT4 Quantization.

---

## 3. ONNX (`dynamo=True`), TensorRT Compilation & Triton Batching (`M2-S8`)

```mermaid
flowchart LR
    PT["PyTorch (.pt)"] --> ONNX["torch.onnx.export(..., dynamo=True, dynamic_shapes=...)<br/>+ verify_onnx_program() Parity Check"]
    ONNX --> TRT["TensorRT Builder (trtexec + Opt Profiles)<br/>1. Layer Fusion (Conv+BN+ReLU)<br/>2. Precision Opt · 3. Auto-Tuning · 4. Memory Reuse"]
    TRT --> Plan["GPU Engine (.plan)"] --> Serve["Triton / ORT / vLLM"]
```

* **Modern PyTorch ONNX Export (Context7 Verified):** Use `torch.onnx.export(model, args, dynamo=True, dynamic_shapes=...)` and verify numerical parity against eager PyTorch via `torch.onnx.verification.verify_onnx_program(...)`.
* **Why TensorRT Kernel Fusion Yields 3–6× Speedup:** Eager PyTorch runs `Conv → BatchNorm → ReLU` as 3 separate kernels—writing to and reading from slow GPU **HBM** 3 times. TensorRT fuses all 3 into **ONE CUDA kernel** keeping intermediate values in ultra-fast on-chip registers/SRAM! Dynamic batch sizes require **optimization profiles** (`min / opt / max` shapes).
* **Batching Modes (DeepWiki Verified via `triton-inference-server/server`):**
  * **Static Batching:** Fixed batch size $B$ (wastes GPU under light traffic).
  * **Dynamic Batching (Triton):** `max_batch_size` is the capacity ceiling (NOT a target Triton must wait to fill!). `preferred_batch_size` (e.g., `[2, 6]`) lets Triton dispatch **immediately** without waiting when queued requests hit a preferred total (requests larger than the largest preferred size also dispatch immediately). `max_queue_delay_microseconds` bounds the extra wait when queued requests haven't formed a preferred size—dispatching at expiry rather than waiting forever! *(For TensorRT, leave `preferred_batch_size` unset unless using multiple optimization profiles.)*
  * **Continuous Batching (vLLM):** Iteration-level LLM scheduling swapping finished replies out every single token step so short answers never wait behind long essays!

---

# CO3 · Module M3: Training Deep Networks (15 Marks · `M3-S9`–`M3-S12`)

## 1. PyTorch Autograd, Optimisers, LR Schedules & 4-Step Exam Formula (`M3-S9`–`S10`)

* **Autograd (`M3-S9`):** Like a calculator recording a tape as you compute forward: every op on `requires_grad=True` tensors adds a node to a **dynamic DAG (define-by-run)** tagged with `grad_fn`. Calling `loss.backward()` walks backward via the chain rule and **adds (`+=`)** into `.grad` → always call `optimizer.zero_grad(set_to_none=True)`!
  * *Worked `MSELoss` Check (`M3-S9`):* `y_true = [10.0, 20.0, 30.0]`, `y_pred = [12.0, 18.0, 33.0]` → errors `[+2, -2, +3]` → $\text{MSE} = \frac{4+4+9}{3} = \mathbf{5.6667}$.
  * *Gradient Contexts:* `detach()` severs a tensor from the graph · `torch.no_grad()` disables tracking (saves VRAM) · `torch.inference_mode()` is fastest for pure serving · Subclass `torch.autograd.Function` (`forward`/`backward`) for custom ops like **STE**.
* **Optimisers (`M3-S10`):**
  * **SGD + Momentum** (heavy ball smoothing zig-zags; 1 state $v_t = 0.9 v_{t-1} + g_t$): strong generalization on vision CNNs (ResNet/YOLO).
  * **AdamW** (2 states: 1st moment $m_t$ + 2nd moment $v_t$ + **decoupled weight decay** $\theta \leftarrow \theta - \eta\lambda\theta$): Transformer default! *(Beats vanilla Adam+L2 because L2 gets distorted by dividing by $\sqrt{\hat{v}_t}$!)*
  * **Lion** (sign of momentum + decoupled decay; **1 state — half AdamW's optimizer VRAM!**).
* **6 Official Classroom Scenarios (`M3-S10`):** Fruit CNN first try → `AdamW + Step/Cosine` · Established vision CNN → `SGD+Mom + Step` · Pretrained Transformer FT → `AdamW + Warmup → Linear/Cosine` · Oscillating loss → `Lower LR / Decay` · Val loss plateaus → `Reduce-on-Plateau` · Tight VRAM → `SGD/Lion + Step/Cosine`.
* **4-Step Exam Formula:** **(1) Identify scenario** → **(2) Name optimiser & schedule** → **(3) Explain mechanism** → **(4) Connect to convergence, stability, generalization, or VRAM**.

---

## 2. Three-Way GPU Memory Toolkit (`M3-S11`) & Context7-Verified AMP Loop

| Technique | What VRAM It Cuts | How It Works | Speed Trade-Off & Canonical Rule |
| :--- | :--- | :--- | :--- |
| **AMP (`torch.amp`)** | Precision memory (weights/activations) | FP16/BF16 forward + FP32 master weights (**FP16** has 5-bit exp → needs `GradScaler` against underflow; **BF16** has 8-bit exp → no scaler!) | **Often faster** (Tensor Cores!). Call **`scaler.unscale_(opt)` ONCE strictly BEFORE `clip_grad_norm_`**! |
| **Gradient Accumulation** | Micro-batch activation VRAM | Divide micro-batch loss by $k$, sum `.grad` across $k$ steps, step once ($\text{Eff} = \text{micro} \times \text{accum} \times N_{\text{GPUs}}$) | Slightly slower/step; keep scale constant across all $k$ micro-batches! |
| **Gradient Checkpointing** | Deep intermediate activation VRAM | **Discard** intermediate activations in forward; **recompute** them during backward (`checkpoint(fn, x, use_reentrant=False)`) | **~20–30% extra compute** in exchange for massive activation VRAM savings! |

```python
# Context7-verified PyTorch AMP + Gradient Accumulation + Gradient Clipping loop
scaler = torch.amp.GradScaler("cuda")
optimizer.zero_grad(set_to_none=True)

for step, (x, y) in enumerate(loader):
    with torch.autocast(device_type="cuda", dtype=torch.float16):
        loss = loss_fn(model(x), y) / accum_steps
    scaler.scale(loss).backward()               # ALWAYS call backward() OUTSIDE autocast!

    if (step + 1) % accum_steps == 0:
        scaler.unscale_(optimizer)               # Mandatory ONCE before clipping (calling twice raises RuntimeError!)
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
        scaler.step(optimizer)                   # Auto-skips optimizer.step() if inf/NaN detected; never double-unscales!
        scaler.update()                          # Update scale ONLY at effective-batch boundary!
        optimizer.zero_grad(set_to_none=True)
```

---

## 3. PyTorch DDP 6-Step Workflow, Traffic-Signal Scenario & Atomic Checkpointing (`M3-S12`)

```mermaid
flowchart LR
    subgraph DP["Legacy nn.DataParallel (Slow!)"]
        P0["1 Python Process (GIL!)"] --> G0["GPU 0 Hub (scatters weights & gathers all outputs!)"] --> G1["GPU 1"]
    end
    subgraph DDP["Standard DistributedDataParallel (torchrun)"]
        R0["Rank 0 → GPU 0<br/>(Saves Atomic Checkpoint)"] <-->|"NCCL Bucket All-Reduce (bucket_cap_mb)<br/>Overlapped with backward!<br/>gradient_as_bucket_view=True"| R1["Ranks 1..3 → GPUs 1..3"]
    end
```

* **6-Step DDP Workflow (DeepWiki Verified via `pytorch/pytorch`):**
  1. `dist.init_process_group(backend="nccl")` (`world_size` = total ranks; `rank` = `0 .. world_size-1`).
  2. Read `LOCAL_RANK` and call `torch.cuda.set_device(local_rank)` (**1 dedicated process per GPU — zero Python GIL contention!**).
  3. Wrap `DDP(model, device_ids=[local_rank], gradient_as_bucket_view=True)`: DDP groups gradients into `bucket_cap_mb` buckets and launches NCCL All-Reduce **as soon as each bucket fills while backward is still running**! `gradient_as_bucket_view=True` makes `.grad` tensors direct views into communication buckets—eliminating a full gradient-size VRAM copy *(caveat: `.grad.detach_()` is unsupported)*.
  4. Shard data via `DistributedSampler(dataset, shuffle=True)` and **call `sampler.set_epoch(epoch)` every epoch** so shuffles change across epochs!
  5. Local forward/backward → All-Reduce averages gradients across all ranks → identical synchronized optimizer update on every GPU.
  6. **Atomic Checkpointing (Rank 0 Only):** Save `{epoch, model.module.state_dict(), optimizer, scheduler, scaler, RNG}` to a temp file `tmp`, then call **`os.replace(tmp, CKPT)`** (atomic POSIX rename prevents half-written corrupt checkpoints on sudden node crashes!). All ranks resume via `torch.load(CKPT, map_location=device)`. *(Use **sharded checkpoints** per rank for huge FSDP/ZeRO models.)*
* **Official `M3-S12` 4-GPU Traffic-Signal Scenario:** `51,200` images, `world_size = 4` GPUs, `global_batch = 256` → **`local_batch = 64`**, **`12,800` images/rank/epoch**, **`200` steps/epoch**. Node pre-empted at Epoch 7 Step 120 resumes cleanly from Rank 0's atomic Epoch 6 checkpoint—losing only 120 steps instead of 6+ epochs!

---

# KL University Mid-Term Scenario Playbook (3 × 15 Marks · CFAI Rubric)

### Q1 · CO1 (15M): VisionPort Campus Traffic Deployment
* **(a) [5M · BTL3]:** `[8, 20, 4, 9, 14, 5] = 60 ms`; 3× faster GPU (`9→3 ms`) drops total only to `54 ms` (`1.11×` — Amdahl's Law). GPU A `1.8M img/$` vs. GPU B **`2.4M img/$`** (+33.3% value meeting `<= 20 ms` GPU SLO) → **pick GPU B**.
* **(b) [6M · BTL4]:** Trace shapes `(H,W,3) → (B,3,640,640) → (B,N,6)`; `20 ms` CPU preprocess + `14 ms` NMS = 56.7% → move to GPU; compile `.plan` directly on GPU B (hardware-specific!).
* **(c) [4M · BTL5]:** `p50=8 ms, p99=190 ms` → profile dynamic-batch queue delay, CPU decode/GC spikes, and PCIe stalls before touching weights.

### Q2 · CO2 (15M): 7B Serving Constraints & Autonomous Detector Compression
* **(a) [5M · BTL3]:** 7B on 16 GB GPU (`2 GB` overhead → `14 GB` free): FP32 `28 GB` OOM, FP16 `14 GB` (`0 GB` KV → fails), **INT8 `7 GB` (`7 GB` KV → default!)**; `100` tokens @ `TTFT=200ms, TPOT=20ms` = `2,180 ms` (FP16) vs. `1,190 ms` (INT8); affine UINT8 check (`x=0.5 → q=192 → 0.502`).
* **(b) [6M · BTL4]:** Autonomous detector dropping `95% → 90% < 94%` under Static INT8 PTQ → **Structured pruning** (immediate GEMM speedup) + **QAT with STE** (recovers `>= 94%`).
* **(c) [4M · BTL5]:** `torch.onnx.export(..., dynamo=True, dynamic_shapes=...)` + `verify_onnx_program` → TensorRT (`Conv+BN+ReLU` fusion + opt profiles); minimal `max_queue_delay_microseconds` for safety-critical vehicles.

### Q3 · CO3 (15M): 4-GPU Reproducible AMP + Checkpointing + DDP Training
* **(a) [5M · BTL3]:** `51,200` imgs, `4` GPUs, `global=256`, `micro=16` → `accum = 256 / (16 × 4) = 4`, `12,800 imgs/rank`, `200 steps/epoch`. Contrast AMP, Gradient Accumulation, and Gradient Checkpointing (`use_reentrant=False`).
* **(b) [6M · BTL4]:** Canonical AMP loop (`scaler.unscale_(opt)` **once before** `clip_grad_norm_`, `backward()` outside `autocast`) + `AdamW + Warmup → Cosine` justified via 4-Step Formula.
* **(c) [4M · BTL5]:** Migrate `DataParallel` → `DDP` (`DistributedSampler` + `set_epoch()`, `bucket_cap_mb` overlapped NCCL All-Reduce, `gradient_as_bucket_view=True`) + Rank-0 atomic `os.replace(tmp, CKPT)` recovery.
