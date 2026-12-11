# Deep Learning with Accelerated Computing — Complete Zero-to-Hero Visual Study Guide (CO1–CO3)

> **Built for Total Clarity & 45/45 Exam Mastery:** Every single topic from the official KL University Course Handout (**Lecture Sessions 1–12**), ALL official slide decks & notes (**`M1-S1`–`M1-S4`**, **`M2-S5 Notes.docx`–`M2-S8 Complete.pdf`**, **`M3-S9.pdf`–`M3-S12.pdf`**), *Drishti* SLM, PyTorch official AMP / `torch.onnx.export` / `torch.utils.checkpoint` / DDP docs (Context7 & DeepWiki), and NVIDIA Triton/TensorRT internals is explained from scratch with analogies, native GitHub **Mermaid & ASCII visuals**, whiteboard worked numericals, verified code, and **3 × 15-mark scenario playbooks** for **Thu, Dec 17, 2026**.

---

## Complete Handout & Lecture Slide Coverage Map (Sessions 1–12)

| Sessions | CO | Official Topics, Numericals & Classroom Slides Covered |
| :--- | :---: | :--- |
| **M1-S1 – S4** | **CO1** | VisionPort live Indian-traffic drive-thru stack & tensor shapes at every stage (`JPEG → HWC → CHW → (B,3,640,640) → (B,N,6) → NMS → JSON`) · 6 codebase modules & **COCO JSON** · Why **`.pt`**, **`.onnx`**, and **`.plan`** are NOT interchangeable · Training vs. Inference & lifecycle ripple · GPU economics (`H100`, `A100`, `L40S`, `RTX 4090`, Throughput/$: GPU B `2.4M` > GPU A `1.8M img/$`) · Amdahl's Law (`[8,20,4,9,14,5]=60 ms`), `p50=8ms/p99=190ms` tail latency & course boundaries (DLAC vs. NLPL vs. EATM) |
| **M2-S5 – S8** | **CO2** | **S5:** **7 Core Inference Formulas** (Latency, Throughput, Weight Memory, Energy `Wh/kWh`, Energy Efficiency `inf/J`, `% Memory Reduction`) + **LLM Serving Formulas (`TTFT + (N-1)×TPOT`, `1/TPOT`, Batch Decode Throughput, Little's Law Concurrency)** + **3 Deployment Constraint Numericals** (7B on 16 GB GPU → INT8 default; 100-token `<3s` latency; 1M×300 tok in 8h = `10,417 tok/s`) & **4-Step Precision Decision Method** · **S6:** Affine quantization `(S, Z, q, x_hat)`, per-channel > per-tensor, Dynamic vs. Static PTQ (calibration dataset & cache) vs. QAT (fake quantization + STE) · **S7:** Structured vs. Unstructured pruning (`2:4` Tensor Core sparsity, why 90% sparsity ≠ 10× speedup), Knowledge Distillation (`CE + T²·KL`) & **5 Official Compression Recipes** · **S8:** `PyTorch → ONNX` (`torch.onnx.export(..., dynamo=True, dynamic_shapes=...)` + `verify_onnx_program` parity check) → `TensorRT` (**4 Pillars**, optimization profiles for dynamic shapes) · Triton Dynamic Batching vs. Static vs. vLLM Continuous Batching |
| **M3-S9 – S12** | **CO3** | **S9:** PyTorch Autograd (`requires_grad`, dynamic DAG, `grad_fn`, house-price & `MSELoss=5.6667`, `zero_grad`, `detach()`, `no_grad()`, `inference_mode()`, custom `autograd.Function`) · **S10:** SGD+Momentum (`β=0.9`), AdamW (1st/2nd moments + decoupled weight decay), Lion (1 state, half VRAM), LR Schedules (Warmup, Step, Cosine, One-Cycle, **Reduce-on-Plateau**), **6 Official Classroom Scenarios** & **4-Step Exam Formula** · **S11:** **3-Way GPU Memory Toolkit** (**AMP** vs. **Gradient Accumulation** vs. **Gradient Checkpointing** `use_reentrant=False`), FP16 vs. BF16, `GradScaler` & `unscale_()` clipping order · **S12:** **DDP 6-Step Workflow** (`init_process_group`, `LOCAL_RANK`, `DistributedSampler` + `set_epoch()`, `bucket_cap_mb` overlapped NCCL All-Reduce, `gradient_as_bucket_view=True`), **4-GPU Traffic-Signal Scenario (`51,200` images, `200` steps/epoch)**, DDP vs. `DataParallel`, Full vs. Sharded Checkpointing & **Atomic `os.replace(tmp, CKPT)` Recovery** |

---

# CO1 · Module M1: The Deep Learning System as a Whole (15 Marks)

## 1. VisionPort Drive-Thru Stack & Tensor Shapes at Every Stage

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

* **Exact Tensor Shapes (`Skilling Session 3`):** `Binary JPEG` → `uint8 (H, W, 3)` → Letterbox `(640, 640, 3)` (HWC) → Normalize & Transpose `float32/16 (3, 640, 640)` (CHW) → Triton Batch + H2D **`(B, 3, 640, 640)`** (NCHW) → TensorRT Output **`(B, N_boxes, 6)`** (`config.pbtxt`: `dims: [-1, 6]`) → D2H + Threshold (`>= 0.50` on `[0.95, 0.49, 0.50, 0.12]` keeps `0.95` & `0.50`) + **NMS** (drops overlapping same-class boxes above IoU cutoff) → Clean JSON!
* **6 Codebase Pieces & COCO JSON:** Data pipeline (**COCO JSON**: `images`, `categories`, `annotations [x, y, width, height]`) · Architecture · Training loop · Eval harness (`mAP@0.5`) · Optimisation script (`trtexec`) · Triton `config.pbtxt`.
* **Why `.pt`, `.onnx`, `.plan` Are NOT Interchangeable:** **`.pt`** (training weights + optimizer + epoch — resumable, slow serving) · **`.onnx`** (portable framework-neutral math graph — not GPU-tuned) · **`.plan`** (TensorRT fused engine auto-tuned for **one exact GPU architecture** — fastest serving, cannot train, **cannot move L40S → H100**!).
* **Training vs. Inference, GPU Economics & Amdahl's Law:**
  * Training = Fwd + Bwd + Opt + Saved Activations (large batch, samples/s) vs. Inference = Fwd only (`inference_mode()`, **`p99`**, **Throughput/$**, Power).
  * **Throughput/$:** $\frac{\text{img/sec}\times 3600}{\text{\$/hr}}$ → Pick rule: **VRAM fit → `p99` SLO → highest Throughput/$** *(GPU B `600 img/s @ $0.90/h = 2.4M img/$` beats GPU A `1,500 img/s @ $3/h = 1.8M img/$` by +33.3%!)*.
  * **Amdahl's Law:** `[8, 20, 4, 9, 14, 5] = 60 ms` → speeding up `9 ms` GPU 3× (`9→3 ms`) drops total only to **`54 ms` (`1.11×`)** because `20 ms` CPU preprocess + `14 ms` NMS dominate 56.7%!
  * **Course Boundaries:** **DLAC** (CV/CUDA/TRT/Triton/scale) · **NLPL/GALE** (LLMs/RAG/PEFT) · **EATM** (TinyML MCUs).

---

# CO2 · Module M2: Inference Optimisation (15 Marks · `M2-S5`–`M2-S8`)

## 1. Inference Performance Formulas, LLM Serving Math & 3 Deployment Scenarios (`M2-S5`)

| Core Metric | Formula | Quick Practice Check (`M2-S5 Notes.docx`) |
| :--- | :--- | :--- |
| **Total Latency & Throughput** | $\sum\text{stage times}$ ; $\text{Inputs}/\text{Total Time}$ | `8+15+5 = 28 ms`; `600 imgs / 12 s = 50 img/s` |
| **Weight Memory & % Reduction** | $\text{Params} \times \text{Bits}/8$ ; $\frac{\text{Orig}-\text{New}}{\text{Orig}}\times 100$ | `50M × 32 / 8 = 200 MB`; `800 → 200 MB = 75%` cut |
| **Energy & Energy Efficiency** | $\text{Power} \times \text{Time}$ ; $\text{Inferences}/\text{Energy}$ | `250 W × 4 h = 1,000 Wh (1 kWh)`; `10,000 / 100 J = 100 inf/J` |
| **End-to-End LLM Latency** | $\text{TTFT} + (N - 1) \times \text{TPOT}$ | `200 ms + 99 × 20 ms = 2,180 ms` (FP16) |
| **Per-User Speed & Concurrency** | $1 / \text{TPOT}$ ; $\text{Concurrency} = \text{Throughput} \times \text{Latency}$ | Little's Law; Batch decode = `(B × tok/step) / step_time` |

* **Why Lower Precision Speeds Up Decoding:** Autoregressive decoding is **memory-bandwidth bound**—halving weight bytes (FP32 `4 B` → FP16/BF16 `2 B` → INT8 `1 B` → INT4 `0.5 B`) roughly halves HBM read time (`1× → ~2× → ~4× → ~8×` ideal; compute-bound large-batch prefill gains less, and dequantization overhead reduces real INT4 speedups!).
* **Three Official `M2-S5` Deployment Constraint Numericals (4-Step Method: Memory → Latency/Throughput → Accuracy → Lowest Passing Precision):**
  1. **Memory Constraint (7B on 16 GB GPU, 2 GB CUDA overhead → 14 GB free):** FP32 `28 GB` (OOM) · FP16 `14 GB` (`0 GB` for KV cache → fails!) · **INT8 `7 GB` (`7 GB` KV cache → sensible default!)** · INT4 `3.5 GB` (`10.5 GB` KV cache → only if higher concurrency/longer context needed & accuracy passes).
  2. **Latency Constraint (`100` tokens within `3 s`, `TTFT=200 ms`, FP16 `TPOT=20 ms`):** FP16 = `200 + 99×20 = 2,180 ms` (passes!), INT8 (`~10 ms`) = `1,190 ms`, INT4 (`~5 ms`) = `695 ms`.
  3. **Throughput Constraint (`1,000,000` reqs × `300` tok in `8 hrs`):** Required = $\frac{3\times 10^8}{8\times 3600} = \mathbf{10,417\text{ tok/s}}$. If FP16 gives `4,000 tok/s` and INT8 gives `8,000 tok/s`, both fall short → need larger batch, more GPUs, or INT4 + accuracy verification!

---

## 2. Affine Quantization, PTQ vs. QAT (STE), Pruning & Distillation (`M2-S6`–`S7`)

$$S = \frac{\beta - \alpha}{q_{\max} - q_{\min}}, \quad Z = \text{round}\!\left(q_{\min} - \frac{\alpha}{S}\right), \quad q = \text{clamp}\!\left(\text{round}\!\left(\frac{x}{S}\right) + Z,\; q_{\min},\; q_{\max}\right), \quad \hat{x} = S(q - Z)$$

* *Check:* $x = 0.5$ on $[-1.0, 1.0]$ → UINT8 $[0, 255]$: $S = 2/255 = 0.007843$, $Z = \text{round}(127.5) = \mathbf{128}$, $q = \text{round}(63.75)+128 = \mathbf{192}$, $\hat{x} = \mathbf{0.502}$. **Per-Channel > Per-Tensor** (isolates outlier filters!).
* **PTQ vs. QAT:** **Dynamic PTQ** (weights offline, activations on-the-fly — FC/RNN) vs. **Static PTQ** (calibration dataset + cache fixes activation scales — CNN INT8). If PTQ drops below target (`95% → 90% < 94%`), switch to **QAT** (fake-quantize nodes + **STE** passes $\frac{\partial \hat{x}}{\partial x}=1$ through `round()`).
* **Pruning & Distillation (`M2-S7`):** **Structured pruning** (drop filters/heads → immediate GPU speedup) vs. **Unstructured pruning** (zero scattered weights — **90% sparsity ≠ 10× speedup** without **NVIDIA 2:4 sparse Tensor Cores**!). **Distillation:** $\mathcal{L}_{\text{distill}} = \alpha\,\mathcal{L}_{\text{CE}}(y, \sigma(z_s)) + (1-\alpha)\,T^2\,\text{KL}(\sigma(z_t/T)\|\sigma(z_s/T))$.
* **5 Official Classroom Compression Recipes:** Mobile (Quant+Distill) · Autonomous Vehicle (Struct Prune+FP16/INT8+FT) · Medical (Mild Struct Prune+Distill) · IoT Agri (Distill+INT8) · LLM (INT8/INT4 Quant).

## 3. ONNX (`dynamo=True`), TensorRT & Triton Batching (`M2-S8`)

```mermaid
flowchart LR
    PT["PyTorch (.pt)"] --> ONNX["torch.onnx.export(..., dynamo=True, dynamic_shapes=...)<br/>+ verify_onnx_program() Parity Check"] --> TRT["TensorRT (trtexec + Opt Profiles)<br/>1. Layer Fusion (Conv+BN+ReLU)<br/>2. Precision · 3. Auto-Tune · 4. Memory Reuse"] --> Plan[".plan"] --> Serve["Triton / ORT / vLLM"]
```

* **Dynamic Shapes & Optimization Profiles (Context7 & `M2-S8`):** Modern `torch.onnx.export` defaults to `dynamo=True` with `dynamic_shapes` (or `ShapesCollection`) and verifies parity via `torch.onnx.verification.verify_onnx_program`. TensorRT requires **optimization profiles** specifying `min / opt / max` shapes for dynamic batch $N$.
* **Batching:** **Static** · **Triton Dynamic** (auto-enabled for TRT when `max_batch_size > 1` & no scheduler set; `max_queue_delay_microseconds` = upper bound; skip `preferred_batch_size` unless multi-profile TRT!) · **vLLM Continuous** (iteration-level LLM slot reuse).

---

# CO3 · Module M3: Training Deep Networks (15 Marks · `M3-S9`–`M3-S12`)

## 1. PyTorch Autograd, Optimisers, LR Schedules & 4-Step Exam Formula (`M3-S9`–`S10`)

* **Autograd (`S9`):** House-price error intuition (`₹50L vs ₹60L`); `MSELoss([10,20,30], [12,18,33]) = (4+4+9)/3 = 5.6667`. Dynamic DAG (`grad_fn`); `.backward()` accumulates (`+=`) → `optimizer.zero_grad(set_to_none=True)`. Contexts: `detach()`, `torch.no_grad()`, `torch.inference_mode()`, custom `torch.autograd.Function`.
* **Optimisers & LR (`S10`):** **SGD+Momentum** ($v_t = 0.9\,v_{t-1} + g_t$, 1 state, strong CNN generalization) · **AdamW** (1st/2nd moments `m,v` + **decoupled weight decay**, 2 states, Transformers) · **Lion** (sign-based, 1 state, half AdamW VRAM).
* **6 Official Scenarios:** Fruit CNN first try → `AdamW + Step/Cosine` · Established CNN recipe → `SGD+Mom + Step` · Pretrained Transformer FT → `AdamW + Warmup → Linear/Cosine` · Oscillating loss → `Lower LR / Decay` · Val loss plateaus → `Reduce-on-Plateau` · Tight VRAM → `SGD/Lion + Step/Cosine`.
* **4-Step Exam Answer Formula:** **(1) Scenario type** → **(2) Optimiser + LR schedule** → **(3) Mechanism** → **(4) Convergence/stability/VRAM outcome**.

---

## 2. Three-Way GPU Memory Toolkit (`M3-S11`) & DDP + Atomic Checkpointing (`M3-S12`)

| Technique | Core Mechanism | Trade-Off & Canonical Rule |
| :--- | :--- | :--- |
| **AMP (`torch.amp`)** | FP16/BF16 forward + FP32 master weights (`GradScaler` for 5-bit FP16; 8-bit BF16 needs no scaling!) | **Often faster** (Tensor Cores); call **`scaler.unscale_(opt)` ONCE strictly BEFORE `clip_grad_norm_`**! |
| **Gradient Accumulation** | Sum `.grad` over $k$ micro-batches (`loss / k`), step once ($\text{Eff} = \text{micro} \times \text{accum} \times N_{\text{GPUs}}$) | Slightly slower/step; simulates huge batch on small VRAM |
| **Gradient Checkpointing** | Discard intermediate activations in forward; recompute in backward (`checkpoint(fn, x, use_reentrant=False)`) | **~20–30% slower** to trade compute for huge activation VRAM savings! |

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
        scaler.step(optimizer)              # Auto-skips if inf/NaN
        scaler.update()                     # Update scale ONLY at effective-batch boundary
        optimizer.zero_grad(set_to_none=True)
```

* **DDP 6-Step Workflow (DeepWiki Verified):** (1) `dist.init_process_group("nccl")` → (2) `torch.cuda.set_device(LOCAL_RANK)` (1 proc/GPU, zero GIL!) → (3) `DDP(model, device_ids=[local_rank], gradient_as_bucket_view=True)` (`bucket_cap_mb` overlaps All-Reduce with backward; bucket-view `.grad` avoids duplicate gradient memory & copies after 1st iter—note `detach_()` on `.grad` is unsupported!) → (4) `DistributedSampler` + **`sampler.set_epoch(epoch)`** → (5) averaged All-Reduce gradients → (6) Rank 0 atomic **`os.replace(tmp, CKPT)`** saving `{epoch, model.module, optimizer, scheduler, scaler, RNG}` (reload via `map_location=device`; use **sharded checkpoints** for giant FSDP/ZeRO models!).
* **4-GPU Traffic-Signal Scenario (`51,200` imgs, `world_size=4`, `global=256`):** `local=64`, `12,800 imgs/rank`, `200 steps/epoch`; crash at Epoch 7 Step 120 resumes cleanly from Rank 0's atomic Epoch 6 checkpoint!

---

# KL University Mid-Term Scenario Playbook (3 × 15 Marks · CFAI Rubric)

### Q1 · CO1 (15M): VisionPort Campus Traffic Deployment
* **(a) [5M · BTL3]:** `[8, 20, 4, 9, 14, 5] = 60 ms`; 3× faster GPU (`9→3 ms`) gives `54 ms` (`1.11×` — Amdahl's Law). GPU A `1.8M img/$` vs. GPU B **`2.4M img/$`** (+33.3% value meeting `<= 20 ms` GPU SLO) → **pick GPU B**.
* **(b) [6M · BTL4]:** Trace shapes `(H,W,3) → (B,3,640,640) → (B,N,6)`; `20 ms` CPU preprocess + `14 ms` NMS = 56.7% → move to GPU; compile `.plan` directly on GPU B.
* **(c) [4M · BTL5]:** `p50=8 ms, p99=190 ms` → profile dynamic-batch queue delay, CPU decode/GC spikes, and PCIe stalls before touching weights.

### Q2 · CO2 (15M): 7B Serving Constraints & Autonomous Detector Compression
* **(a) [5M · BTL3]:** 7B on 16 GB GPU (2 GB overhead → 14 GB free): FP32 `28 GB` OOM, FP16 `14 GB` (`0 GB` KV cache → fails), **INT8 `7 GB` (`7 GB` KV → default!)**; `100` tokens @ `TTFT=200ms, TPOT=20ms` = `2,180 ms` (FP16) vs `1,190 ms` (INT8); affine UINT8 check (`x=0.5 → q=192 → 0.502`).
* **(b) [6M · BTL4]:** Autonomous detector dropping `95% → 90% < 94%` under Static INT8 PTQ → **Structured pruning** (immediate GEMM speedup) + **QAT with STE** (recovers `>= 94%`).
* **(c) [4M · BTL5]:** `torch.onnx.export(..., dynamo=True, dynamic_shapes=...)` + `verify_onnx_program` → TensorRT (`Conv+BN+ReLU` fusion + opt profiles); minimal `max_queue_delay_microseconds` for safety-critical vehicles.

### Q3 · CO3 (15M): 4-GPU Reproducible AMP + Checkpointing + DDP Training
* **(a) [5M · BTL3]:** `51,200` imgs, `4` GPUs, `global=256`, `micro=16` → `accum = 256/(16×4) = 4`, `12,800 imgs/rank`, `200 steps/epoch`. Contrast AMP, Gradient Accumulation, and Gradient Checkpointing (`use_reentrant=False`).
* **(b) [6M · BTL4]:** Canonical AMP loop (`scaler.unscale_(opt)` **once before** `clip_grad_norm_`, `backward()` outside `autocast`) + `AdamW + Warmup → Cosine` justified via 4-Step Formula.
* **(c) [4M · BTL5]:** Migrate `DataParallel` → `DDP` (`DistributedSampler` + `set_epoch()`, `bucket_cap_mb` overlapped NCCL All-Reduce, `gradient_as_bucket_view=True`) + Rank-0 atomic `os.replace(tmp, CKPT)` recovery.
