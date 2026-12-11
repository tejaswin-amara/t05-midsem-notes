# Deep Learning with Accelerated Computing — Complete Zero-to-Hero Visual Study Guide (CO1–CO3)

> **Built for Total Clarity & 45/45 Exam Mastery:** Every single topic from the official KL University Course Handout (**Lecture Sessions 1–12**), ALL official class slide decks (**`M1-S1`–`M1-S4`**, **`M2-S5`–`M2-S8 Complete`**, and newly added **`M3-S9`–`M3-S12`**), *Drishti* SLM, PyTorch official AMP/Checkpointing/DDP docs, and NVIDIA Triton/TensorRT internals is explained from scratch in plain English with everyday analogies, native GitHub **Mermaid & ASCII visuals**, whiteboard worked numericals, verified code, and full **15-mark scenario playbooks** for **Thu, Dec 17, 2026**.

---

## Complete Handout & Lecture Slide Coverage Map (Sessions 1–12)

| Sessions | CO | Official Topics & Classroom Slides Covered |
| :--- | :---: | :--- |
| **M1-S1 – S4** | **CO1** | VisionPort live Indian-traffic drive-thru stack & tensor shapes at every stage (`JPEG → HWC → CHW → (B,3,640,640) → (B,N,6) → NMS → JSON`) · 6 codebase modules & **COCO JSON** · Why **`.pt`**, **`.onnx`**, and **`.plan`** are NOT interchangeable · Training vs. Inference & lifecycle ripple · GPU economics (`H100`, `A100`, `L40S`, `RTX 4090`, Throughput/$: GPU B `2.4M` > GPU A `1.8M img/$`) · Amdahl's Law (`[8,20,4,9,14,5]=60 ms`), `p50=8ms/p99=190ms` tail latency & course boundaries (DLAC vs. NLPL vs. EATM) |
| **M2-S5 – S8** | **CO2** | Inference-cost equation (`Latency, Throughput, VRAM, Power`) · Precision (`FP32 4B → FP16/BF16 2B → INT8 1B → INT4 0.5B`) · Affine quantization `(S, Z, q, x_hat)` & per-channel > per-tensor · Dynamic vs. Static PTQ (calibration dataset & cache) vs. QAT (fake quantization + STE) · Structured vs. Unstructured pruning (`2:4` Tensor Core sparsity) · Knowledge Distillation (`CE + T²·KL`) & **5 Official Compression Recipes** · `PyTorch → ONNX (parity check) → TensorRT` (**4 Pillars**: Layer Fusion, Precision, Auto-Tuning, Memory Reuse) · Triton Dynamic Batching vs. Static vs. vLLM Continuous Batching |
| **M3-S9 – S12** | **CO3** | **S9:** PyTorch Autograd (`requires_grad`, dynamic DAG, `grad_fn`, house-price & `MSELoss=5.6667` worked example, `zero_grad`, `detach()`, `no_grad()`, `inference_mode()`, custom `autograd.Function`) · **S10:** SGD+Momentum (`v_t=βv_{t-1}+g_t`, `β=0.9`), AdamW (1st/2nd moments + decoupled weight decay), Lion (1 state, half VRAM), LR Schedules (Warmup, Step, Cosine, One-Cycle, **Reduce-on-Plateau**), **6 Official Classroom Scenarios** & **4-Step Exam Answer Formula** · **S11:** **3-Way GPU Memory Table** (**AMP** vs. **Gradient Accumulation** vs. **Gradient Checkpointing** `use_reentrant=False`), FP16 vs. BF16, `GradScaler` & `unscale_()` clipping order · **S12:** **DDP 6-Step Workflow** (`init_process_group`, `LOCAL_RANK`, `world_size`, `DistributedSampler`, `set_epoch()`, `NCCL` bucket All-Reduce, `gradient_as_bucket_view=True`), **4-GPU Traffic-Signal Scenario (`51,200` images, `200` steps/epoch)**, DDP vs. `DataParallel`, Full vs. Sharded Checkpointing & **Atomic `os.replace(tmp, CKPT)` Recovery** |

---

# CO1 · Module M1: The Deep Learning System as a Whole (15 Marks)

## 1. VisionPort Explained From Scratch: The Fast-Food Drive-Thru Analogy

DLAC's golden law: ***"A speedup you did not profile is a rumour."***

```mermaid
flowchart LR
    C["1. Client<br/>(Traffic Camera)<br/>Raw JPEG"] --> GW["2. API Gateway<br/>Auth, validate,<br/>rate-limit"]
    GW --> Pre["3. Preprocess (CPU)<br/>Decode, Letterbox 640×640,<br/>Normalize 0..1, HWC→CHW"]
    Pre --> Tri["4. Triton Server<br/>Dynamic Batcher<br/>(B, 3, 640, 640)"]
    Tri --> TRT["5. TensorRT (.plan)<br/>Fused GPU Kernels<br/>(FP16 / INT8)"]
    TRT --> GPU["6. GPU Execution<br/>CUDA Grid→Blocks→Threads<br/>& Tensor Cores"]
    GPU --> Post["7. Postprocess<br/>Conf >= 0.50, Unscale,<br/>NMS"]
    Post --> Out["8. JSON Boxes<br/>Class + Score + [x,y,w,h]"]
```

### Tensor Shape at Every Single Stage (Skilling Session 3)
`Binary JPEG` → `uint8 (H, W, 3)` → Letterbox `(640, 640, 3)` (HWC, preserves aspect ratio) → Normalize & Transpose `float32/16 (3, 640, 640)` (CHW) → Triton Batch + H2D copy **`(B, 3, 640, 640)`** (NCHW) → TensorRT Output **`(B, N_boxes, 6)`** (`config.pbtxt`: `dims: [-1, 6]`, where `-1` = dynamic count) → D2H copy + Threshold (`>= 0.50` on `[0.95, 0.49, 0.50, 0.12]` keeps `0.95` & `0.50`) + **NMS** (deletes overlapping same-class boxes above IoU cutoff) → Clean JSON!

## 2. Six Codebase Pieces, COCO JSON & Why `.pt`, `.onnx`, `.plan` Aren't Interchangeable

* **6 Pieces:** Data pipeline (**COCO JSON**: `images`, `categories`, `annotations [x, y, width, height]`) · Architecture · Training loop · Eval harness (mAP@0.5) · Optimisation script (`trtexec`) · Triton `config.pbtxt`.
* **3 Artifacts:** **`.pt`** (training weights + optimizer + epoch — resumable, slow serving) · **`.onnx`** (portable framework-neutral math graph — not GPU-tuned) · **`.plan`** (TensorRT fused engine auto-tuned for **one exact GPU model** — fastest serving, cannot train, **cannot move from L40S to H100**!).

## 3. Training vs. Inference, GPU Economics & Amdahl's Law

* **Training** (Fwd + Bwd + Opt states + Saved Activations → high VRAM, large batches, samples/s) vs. **Inference** (Fwd only via `inference_mode()` → low VRAM, **`p99` tail latency**, **Throughput/$**, Power).
* **Throughput/$ Formula:** $\frac{\text{img/sec} \times 3600}{\text{\$/hr}}$. Pick rule: **VRAM fit → `p99` SLO → highest Throughput/$** *(Classroom M1-S3: GPU A `1,500 img/s @ $3/h` = `1.8M img/$` vs. GPU B `600 img/s @ $0.90/h` = **`2.4M img/$`** → GPU B wins by +33.3%!)*
* **Amdahl's Law:** Stages `[8, 20, 4, 9, 14, 5] = 60 ms` → speeding up `9 ms` GPU 3× (`9→3 ms`) drops total only to **`54 ms` (`1.11×`)** because `20 ms` CPU preprocess + `14 ms` NMS dominate 56.7%!
* **Boundaries:** **DLAC** (CV/DL depth, CUDA, TRT/Triton, training scale) · **NLPL/GALE** (LLMs/RAG/PEFT) · **EATM** (TinyML MCUs).

---

# CO2 · Module M2: Inference Optimisation (15 Marks)

## 1. Inference-Cost Equation, Precision & Affine Quantization

Optimizes **Latency · Throughput · GPU Memory · Power**.
* **Footprint:** FP32 (`4 B`, 7B=`28 GB`) → FP16/BF16 (`2 B`, `14 GB`) → INT8 (`1 B`, `7 GB`) → INT4 (`0.5 B`, `3.5 GB`).
* **Affine Quantization:**
  $$S = \frac{\beta - \alpha}{q_{\max} - q_{\min}}, \quad Z = \text{round}\!\left(q_{\min} - \frac{\alpha}{S}\right), \quad q = \text{clamp}\!\left(\text{round}\!\left(\frac{x}{S}\right) + Z,\; q_{\min},\; q_{\max}\right), \quad \hat{x} = S(q - Z)$$
  * *Check:* $x = 0.5$ on $[-1.0, 1.0]$ → UINT8 $[0, 255]$: $S = 2/255 = 0.007843$, $Z = \text{round}(127.5) = \mathbf{128}$, $q = \text{round}(63.75)+128 = \mathbf{192}$, $\hat{x} = \mathbf{0.502}$.
* **Per-Channel > Per-Tensor:** Independent $(S_c, Z_c)$ per output filter isolates outliers so other channels keep full resolution.

## 2. PTQ vs. QAT (STE), Pruning, Distillation & 5 Official Compression Recipes

```mermaid
flowchart TD
    Start["FP32 Model"] --> PTQ["Try PTQ First (Fast, no retrain!)"]
    PTQ --> Dyn["Dynamic PTQ<br/>(Activations scaled on-the-fly: FC/RNN)"]
    PTQ --> Stat["Static PTQ<br/>(Calibration dataset + cache: CNN INT8)"]
    Stat --> Gate{"Accuracy >= target<br/>(e.g. >= 94%)?"}
    Gate -- "Yes" --> TRT["Export to TensorRT INT8!"]
    Gate -- "No (95%→90%)" --> QAT["QAT: Fake-quantize nodes during fine-tuning<br/>+ STE passes grad (d_x_hat/dx = 1) through round()"]
```

* **Pruning:** **Structured** (drop whole filters/heads → immediate dense GEMM GPU speedup) vs. **Unstructured** (zero scattered weights → needs **NVIDIA 2:4 sparse Tensor Cores**).
* **Knowledge Distillation:** $\mathcal{L}_{\text{distill}} = \alpha\,\mathcal{L}_{\text{CE}}(y, \sigma(z_s)) + (1-\alpha)\,T^2\,\text{KL}(\sigma(z_t/T)\|\sigma(z_s/T))$.
* **5 Official Compression Recipes (`M2-S7`):** Mobile (Quant+Distill) · Autonomous Vehicle (Struct Prune+FP16/INT8+FT) · Medical (Mild Struct Prune+Distill) · IoT Agri (Distill+INT8) · LLM (INT8/INT4 Quant).

## 3. ONNX → TensorRT Compilation & Triton Batching

```mermaid
flowchart LR
    PT["PyTorch (.pt)"] --> ONNX["ONNX (.onnx)<br/>+ Parity Check"] --> TRT["TensorRT (trtexec)<br/>1. Layer Fusion (Conv+BN+ReLU)<br/>2. Precision Opt · 3. Auto-Tune · 4. Memory Reuse"] --> Plan[".plan Engine"] --> Serve["Triton / ORT / vLLM"]
```

* **Batching:** **Static** (fixed $B$) · **Triton Dynamic** (auto-enabled for TRT when `max_batch_size > 1` & no scheduler set; `max_queue_delay_microseconds` = upper bound; leave `preferred_batch_size` unset unless multi-profile TRT!) · **vLLM Continuous** (iteration-level LLM slot reuse).

---

# CO3 · Module M3: Training Deep Networks (15 Marks · `M3-S9`–`M3-S12`)

## 1. PyTorch Autograd (`M3-S9`)

* **Plain-English Intuition (House Price Example from `M3-S9`):** If actual house price is `₹50 lakh` and the network predicts `₹60 lakh`, the error is `₹10 lakh`. **Autograd (Automatic Differentiation)** computes exact gradients telling every weight *how much* and *in which direction* to adjust to shrink that error!
* **Worked `MSELoss` Check (`M3-S9`):** `y_true = [10.0, 20.0, 30.0]`, `y_pred = [12.0, 18.0, 33.0]` → errors `[+2, -2, +3]` → $\text{MSE} = \frac{4 + 4 + 9}{3} = \frac{17}{3} = \mathbf{5.6667}$.
* **Dynamic Computation Graph (DAG):** Operations on `requires_grad=True` tensors build a define-by-run DAG where outputs carry a `grad_fn` pointer. Calling `loss.backward()` traverses the DAG via the chain rule and **accumulates (`+=`)** into `.grad` → always call `optimizer.zero_grad(set_to_none=True)`!
* **Contexts & Custom Ops:** `detach()` cuts a tensor from the graph · `torch.no_grad()` disables tracking · `torch.inference_mode()` is fastest for serving · Subclass `torch.autograd.Function` (`forward`/`backward`) for custom ops like **STE**.

---

## 2. Optimizers, Learning-Rate Schedules & The 4-Step Exam Formula (`M3-S10`)

* **SGD with Momentum:** Heavy ball smoothing noisy ravines (1 state, low VRAM):
  $$v(t) = \beta\,v(t-1) + g(t) \quad (\beta = 0.9), \qquad \theta(t+1) = \theta(t) - \eta\,v(t)$$
* **AdamW (Adaptive Moment Estimation with Decoupled Weight Decay):** Tracks **1st moment** $m(t) = \beta_1 m(t-1) + (1-\beta_1)g(t)$ (momentum) AND **2nd moment** $v(t) = \beta_2 v(t-1) + (1-\beta_2)g(t)^2$ (adaptive per-parameter scale), applying weight decay **separately** onto weights (2 states → higher VRAM, Transformer default!).
* **Lion:** Sign-based momentum with decoupled decay (**1 state — half AdamW optimizer VRAM!**).

### Official `M3-S10` Scenario Selection Table (Memorize Every Row!)

| Classroom Training Scenario | Official Suggested Choice | Justification (Convergence & Stability) |
| :--- | :--- | :--- |
| Small CNN for fruit classification (first experiment) | **AdamW + Step Decay or Cosine Annealing** | Adaptive per-param updates give fast practical start; decay refines late steps |
| CNN with established vision recipe (ResNet/YOLO) | **SGD with Momentum + Step Decay** | Momentum dampens oscillations; strong generalization on vision CNNs |
| Fine-tuning a pretrained Transformer | **AdamW + Warm-up → Linear/Cosine Decay** | Decoupled weight decay + warm-up protects pretrained weights from noisy early steps |
| Training loss oscillates wildly | **Lower LR / Decay Schedule** (+ check grads/precision) | LR is likely too high; smaller updates restore numerical stability |
| Validation loss stops improving for several epochs | **Existing Optimiser + Reduce-on-Plateau** | Automatically lowers LR whenever validation progress stalls |
| GPU VRAM is tight (optimizer state bottleneck) | **SGD (or Lion) + Step/Cosine Decay** | Uses 1 state (or 0 for vanilla SGD) vs. AdamW's 2 states — verify accuracy! |

> **Official `M3-S10` 4-Step Exam Writing Formula:** **(1) Identify the scenario** (fixed-length, validation-driven, sensitive start, unstable, or VRAM-bound) → **(2) Name the optimiser & schedule** → **(3) Explain the mechanism** (how gradients & LR evolve) → **(4) Connect to outcome** (convergence, stability, generalization, or VRAM).

---

## 3. Three-Way GPU Memory Toolkit: AMP vs. Accumulation vs. Gradient Checkpointing (`M3-S11`)

| Feature | **AMP (`torch.amp`)** | **Gradient Accumulation** | **Gradient Checkpointing** |
| :--- | :--- | :--- | :--- |
| **Problem Solved** | Shrinks precision memory & speeds Tensor Cores | Simulates a **larger effective batch** on small VRAM | Cuts **intermediate activation memory** for deep models |
| **Core Mechanism** | FP16/BF16 forward + FP32 master weights (`GradScaler` for 5-bit FP16; BF16 8-bit needs no scaler!) | Run $k$ small micro-batches (`loss / k`), sum `.grad`, step once | **Discard** intermediate activations in forward; **recompute** them during backward (`torch.utils.checkpoint.checkpoint(fn, x, use_reentrant=False)`)! |
| **Speed Trade-Off** | **Often faster** (Tensor Cores) | Slightly slower per optimizer step | **Slower** (~20–30% extra forward compute) to trade compute for VRAM! |
| **Key Nuance** | Call **`scaler.unscale_(opt)` ONCE strictly BEFORE `clip_grad_norm_`**! | $\text{Eff Batch} = \text{micro} \times \text{accum} \times N_{\text{GPUs}}$ | Use **`use_reentrant=False`** (supports `detach()`/LoRA, early stop, and all backward APIs; forward must be replay-deterministic!) |

```python
scaler = torch.amp.GradScaler("cuda")
optimizer.zero_grad(set_to_none=True)

for step, (x, y) in enumerate(loader):
    with torch.autocast(device_type="cuda", dtype=torch.float16):
        loss = loss_fn(model(x), y) / accum_steps
    scaler.scale(loss).backward()          # ALWAYS outside autocast!

    if (step + 1) % accum_steps == 0:
        scaler.unscale_(optimizer)          # Mandatory ONCE before clipping!
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
        scaler.step(optimizer)              # Auto-skips if inf/NaN
        scaler.update()                     # Update scale ONLY at effective-batch boundary
        optimizer.zero_grad(set_to_none=True)
```

---

## 4. PyTorch DDP 6-Step Workflow, Traffic-Signal Scenario & Atomic Checkpointing (`M3-S12`)

```mermaid
flowchart LR
    subgraph DP["Legacy nn.DataParallel (Avoid!)"]
        P0["1 Python Process (GIL!)"] --> G0["GPU 0 Hub (scatters weights & gathers all outputs!)"] --> G1["GPU 1"]
    end
    subgraph DDP["Standard DistributedDataParallel (torchrun)"]
        R0["Rank 0 → GPU 0<br/>(Saves Atomic Checkpoint)"] <-->|"NCCL Bucket All-Reduce<br/>(overlapped with backward!<br/>gradient_as_bucket_view=True)"| R1["Rank 1..3 → GPUs 1..3"]
    end
```

### The 6-Step DDP Workflow (`M3-S12` Official Table)
1. **Initialise:** `dist.init_process_group(backend="nccl")` — creates communication group across GPUs (`world_size` = total processes, `rank` = unique ID `0 .. world_size-1`).
2. **Assign Device:** Read `LOCAL_RANK` and call `torch.cuda.set_device(local_rank)` → **1 dedicated process per GPU** (zero Python GIL contention!).
3. **Wrap Model:** `model = DDP(model, device_ids=[local_rank], gradient_as_bucket_view=True)` — overlaps bucketed NCCL All-Reduce with `backward()` and avoids duplicate gradient memory!
4. **Shard Data:** `sampler = DistributedSampler(dataset, shuffle=True)` gives each rank a non-overlapping shard; **MUST call `sampler.set_epoch(epoch)`** every epoch so shuffles differ across epochs!
5. **Train:** Local forward/backward → DDP All-Reduce **averages** gradients across all ranks → every replica applies the exact same optimizer update!
6. **Atomic Checkpoint (Rank 0 Only):** `if rank == 0:` save `{epoch, model.module.state_dict(), optimizer, scheduler, scaler, RNG}` to `tmp`, then call **`os.replace(tmp, CKPT)`** (atomic rename ensures a crash mid-write NEVER corrupts the checkpoint!). On resume, every rank loads via `torch.load(CKPT, map_location=device)`. *(Use **sharded checkpoints** per rank for huge FSDP/ZeRO models!)*

### Official `M3-S12` Worked Scenario — 4-GPU Traffic-Signal Classifier
*Setup:* Classify traffic signals (`3` classes: Red, Yellow, Green) with `51,200` images, `world_size = 4` GPUs (`ranks 0–3`), `global_batch = 256`:
* **Local batch/GPU:** $256 / 4 = \mathbf{64}$ · **Images/rank/epoch:** $51,200 / 4 = \mathbf{12,800}$ · **Steps/epoch:** $12,800 / 64 = \mathbf{200}$.
* **Failure Recovery:** Rank 0 writes `traffic_ckpt.pth` after every epoch (`epoch = 6` saved). Node is pre-empted at **Epoch 7, Step 120 of 200**. Relaunching `torchrun` reloads the atomic `epoch = 6` checkpoint onto all 4 GPUs and resumes cleanly from **Epoch 7** (losing only 120 unsaved steps instead of 6+ epochs!).

---

# KL University Mid-Term Scenario Playbook (3 × 15 Marks · CFAI Rubric)

### Q1 · CO1 Scenario (15M): VisionPort Campus Traffic Deployment
* **(a) [5M · BTL3]:** `[8, 20, 4, 9, 14, 5] = 60 ms`; 3× faster GPU (`9→3 ms`) yields `54 ms` (`1.11×` — Amdahl's Law). GPU A `1.8M img/$` vs. GPU B **`2.4M img/$`** (+33.3% value meeting `<= 20 ms` GPU SLO) → **pick GPU B**.
* **(b) [6M · BTL4]:** Trace shapes `(H,W,3) → (B,3,640,640) → (B,N,6)`; `20 ms` CPU preprocess + `14 ms` NMS = 56.7% → move to GPU; explain why `.plan` must be built on GPU B directly.
* **(c) [4M · BTL5]:** `p50=8 ms, p99=190 ms` → profile dynamic-batch queue delay, CPU decode/GC spikes, and PCIe stalls before touching weights.

### Q2 · CO2 Scenario (15M): Autonomous Vehicle Real-Time Detector Compression
* **(a) [5M · BTL3]:** Per-channel vs. per-tensor, Dynamic vs. Static PTQ (calibration cache), affine `(S, Z, q, x_hat)` (`x=0.5 → q=192 → 0.502`).
* **(b) [6M · BTL4]:** **Structured pruning** (immediate dense GEMM speedup) + **QAT with STE** (recover `>= 94%` mAP from `90%` PTQ drop).
* **(c) [4M · BTL5]:** `PyTorch → ONNX (parity check) → TensorRT` (`Conv+BN+ReLU` fusion); minimal/zero `max_queue_delay_microseconds` for safety-critical latency.

### Q3 · CO3 Scenario (15M): 4-GPU Reproducible AMP + Checkpointing + DDP Training
* **(a) [5M · BTL3]:** 4-GPU traffic-signal dataset (`51,200` images, global batch `256` with `micro=16` → `accum = 256 / (16 × 4) = 4`, `12,800` images/rank, `200` optimizer steps/epoch). Contrast AMP, Gradient Accumulation, and Gradient Checkpointing (`use_reentrant=False`).
* **(b) [6M · BTL4]:** Canonical AMP loop calling `scaler.unscale_(optimizer)` **once before** `clip_grad_norm_` at effective-batch boundary, `backward()` outside `autocast`, plus `AdamW + Warmup → Cosine` justification via the 4-Step Formula.
* **(c) [4M · BTL5]:** Migrate `DataParallel` (GIL + GPU-0) → `DDP` (`DistributedSampler` + `set_epoch()`, NCCL bucket All-Reduce, `gradient_as_bucket_view=True`) + Rank-0 atomic `os.replace(tmp, CKPT)` recovery from Epoch 6 after an Epoch 7 crash.
