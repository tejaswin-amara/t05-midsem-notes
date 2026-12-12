# Deep Learning with Accelerated Computing (CO1 to CO3)

* **Exam schedule:** Thursday, Dec 17, 2026, 10:00 to 11:30 AM IST.
* **Format:** 45 marks in 90 minutes, split into three 15-mark scenario questions (`Q1 = CO1`, `Q2 = CO2`, `Q3 = CO3`).
* **Scope:** Lecture Sessions 1 to 12 (`M1-S1` to `M3-S12`), Skilling Sessions 1 to 24, and *Drishti* SLM.

## Handout and lecture slide coverage map

| Sessions | CO | Topics covered |
| :--- | :---: | :--- |
| M1-S1 to S4 | CO1 | DLAC profiling rule, VisionPort 8-stage stack + tensor shapes per stage, confidence threshold + NMS, 6 codebase modules + COCO JSON, `.pt`/`.onnx`/`.plan` non-interchangeability, training vs. inference, GPU economics (`H100`, `A100`, `L40S`, `RTX 4090`) + throughput/$, Amdahl's Law, tail latency (`p50=8ms`, `p99=190ms`), DLAC vs. NLPL/GALE vs. EATM |
| M2-S5 to S8 | CO2 | Inference-cost equation, 7 core + LLM serving formulas (`TTFT + (N-1)*TPOT`, `1/TPOT`, energy `Wh`/`inf/J`, concurrency), 3 deployment constraint numericals (7B on 16 GB GPU -> INT8, 100-tok `<3s`, `1M x 300` in 8h = `10,417 tok/s`), affine quantization `(S, Z, q, x_hat)`, per-channel vs. per-tensor, Dynamic vs. Static PTQ vs. QAT (STE), structured vs. unstructured pruning (`2:4` Tensor Cores), distillation + 5 official recipes, `torch.onnx.export(..., dynamo=True)` + `verify_onnx_program`, TensorRT 4 pillars + opt profiles, static vs. Triton dynamic vs. vLLM continuous batching (PagedAttention + chunked prefill) |
| M3-S9 to S12 | CO3 | PyTorch autograd (`requires_grad`, dynamic DAG, `grad_fn`, `MSELoss=5.6667`, `zero_grad`, `detach()`, `no_grad()`, `inference_mode()`, custom `autograd.Function`), SGD+Momentum, AdamW (decoupled decay), Lion (1 state), LR schedules + 6 scenarios + 4-step exam formula, 3-way GPU memory toolkit (AMP vs. accumulation vs. gradient checkpointing `use_reentrant=False` + `preserve_rng_state=True`), verified AMP + `unscale_()` clipping loop, PyTorch DDP 6-step workflow (`init_process_group`, `LOCAL_RANK`, `DistributedSampler.set_epoch()`, `bucket_cap_mb`, `gradient_as_bucket_view=True`) vs. `DataParallel`, 4-GPU traffic-signal scenario (`51,200` imgs, `200` steps/epoch), full vs. sharded checkpointing + atomic `os.replace(tmp, CKPT)` |

# CO1: Module M1 - The deep learning system as a whole (15 marks)

## 1. VisionPort serving stack and tensor shapes

* **Profiling law:** A speedup you did not profile is a rumour.

```mermaid
flowchart LR
    C["1. Traffic Camera<br/>Raw JPEG"] --> GW["2. API Gateway<br/>Auth, validate,<br/>rate-limit"]
    GW --> Pre["3. CPU Preprocess<br/>Decode, Letterbox 640x640,<br/>Normalize 0..1, HWC->CHW"]
    Pre --> Tri["4. Triton Server<br/>Dynamic Batcher<br/>(B, 3, 640, 640)"]
    Tri --> TRT["5. TensorRT (.plan)<br/>Fused GPU Kernels<br/>(FP16 / INT8)"]
    TRT --> GPU["6. GPU Execution<br/>CUDA Grid->Blocks->Threads<br/>and Tensor Cores"]
    GPU --> Post["7. Postprocess<br/>Conf >= 0.50, Unscale,<br/>NMS"]
    Post --> Out["8. JSON Boxes<br/>Class, score, [x,y,w,h]"]
```

* **Stage-by-stage tensor shapes (Skilling Session 3):**
  1. HTTP request: binary JPEG bytes.
  2. Decode + letterbox: `uint8 (H, W, 3)` -> `(640, 640, 3)` (HWC, preserves aspect ratio).
  3. Normalize (`/ 255.0`) + transpose: `float32`/`float16 (3, 640, 640)` (CHW).
  4. Triton dynamic batch + H2D copy: `(B, 3, 640, 640)` (NCHW).
  5. TensorRT output: `(B, N_boxes, 6)` (`config.pbtxt`: `dims: [-1, 6]`, `-1` = dynamic count).
  6. D2H + threshold + NMS: JSON list of `{class, confidence, [x, y, w, h]}`.
* **Confidence thresholding & NMS:** On `[0.95, 0.49, 0.50, 0.12]` at `0.50`, `>= 0.50` keeps `0.95` and `0.50`. **NMS** keeps the top-scoring box per object and suppresses overlapping same-class boxes above an IoU cutoff (e.g., `0.45`).

## 2. Six codebase modules, COCO JSON, and model artifacts

* **Six modules:** Data pipeline, model architecture, training loop, evaluation harness (`mAP@0.5`), optimization script (`PyTorch -> ONNX -> TensorRT`), and Triton `config.pbtxt`.
* **COCO JSON format:** Three top-level lists: `images` (`image_id`), `categories` (`category_id`), and `annotations` (`[x, y, width, height]`).
* **Why `.pt`, `.onnx`, and `.plan` are not interchangeable:**
  * **`.pt` (PyTorch checkpoint):** Weights + optimizer + scheduler + epoch; required for training/resuming, slow for serving.
  * **`.onnx` (ONNX graph):** Framework-independent math graph + weights; portable, untuned for a specific GPU.
  * **`.plan` (TensorRT engine):** Fused CUDA kernels auto-tuned for **one exact GPU model**; fastest serving, cannot train, not portable across GPU architectures (L40S `.plan` will not run on H100).

## 3. Training vs. inference, GPU economics, and Amdahl's Law

* **Training vs. inference:** Training runs forward + backward + optimizer updates (weights + gradients + 2x AdamW states + saved activations -> high VRAM, samples/s). Inference runs forward only under `torch.inference_mode()` (`p99`, throughput/$, power). Changing preprocessing in training without updating Triton causes silent accuracy collapse.
* **GPU economics:** $\text{Throughput/\$} = \frac{\text{img/s} \times 3,600}{\text{\$/hr}}$. 4-step pick: VRAM fit -> `p99` SLO -> highest throughput/$ -> cheapest passing GPU. M1-S3 check: GPU B (`600 img/s @ $0.90/h = 2.4M img/$`) beats GPU A (`1,500 img/s @ $3.00/h = 1.8M img/$`) by +33.3%. Hardware: `H100` (80 GB), `A100` (40/80 GB), **`L40S` (48 GB, high CV/GenAI serving value)**, `RTX 4090` (24 GB).
* **Amdahl's Law & tail latency:** On `[8, 20, 4, 9, 14, 5] = 60 ms`, making the `9 ms` GPU 3x faster (`9 -> 3 ms`) drops total only to `54 ms` (`1.11x`) because `20 ms` CPU preprocess + `14 ms` NMS take `56.7%`. For `p50=8 ms, p99=190 ms`, profile dynamic-batch queue wait, CPU decode/GC pauses, and PCIe stalls before touching weights.
* **Course boundaries:** **DLAC** = CV/CUDA/TRT/Triton/training scale; **NLPL/GALE** = LLMs/RAG/PEFT; **EATM** = TinyML on MCUs.

# CO2: Module M2 - Inference optimization (15 marks)

## 1. Inference-cost equation, core formulas, and LLM serving math (`M2-S5`)

* **Four coupled variables:** Latency (ms), Throughput (req/s), GPU VRAM, and Power (W). Forcing `batch = 1` cuts latency while starving Tensor Cores and hurting throughput/$.

| Metric | Formula | Practice check (`M2-S5`) |
| :--- | :--- | :--- |
| Total latency & throughput | $\sum \text{stage times}$; $\text{Inputs} / \text{Time}$ | `8+15+5 = 28 ms`; `600 / 12 s = 50 img/s` |
| Weight memory & % cut | $\text{Params} \times (\text{Bits}/8)$; $\frac{\text{Orig}-\text{New}}{\text{Orig}}\times 100$ | `50M x 32 / 8 = 200 MB`; `800 -> 200 = 75%` |
| Energy & efficiency | $\text{Power} \times \text{Time}$; $\text{Inferences} / \text{Energy}$ | `250 W x 4 h = 1 kWh`; `10,000 / 100 J = 100 inf/J` |
| End-to-end LLM latency | $\text{TTFT} + (N - 1) \times \text{TPOT}$ | `200 + 99 x 20 = 2,180 ms` (FP16) |
| Speed & concurrency | $1 / \text{TPOT}$; $\text{Throughput} \times \text{Latency}$ | Batch decode = `(B x tok/step) / step_time` |

* **4-step precision pick (Memory -> Latency/Throughput -> Accuracy -> Lowest passing precision):**
  * **7B on 16 GB GPU (2 GB CUDA overhead, 14 GB free):** FP32 `28 GB` OOM; FP16 `14 GB` (`0 GB` KV -> fails); **INT8 `7 GB` (`7 GB` KV -> sensible default)**; INT4 `3.5 GB` (`10.5 GB` KV -> only if higher concurrency needed & accuracy passes).
  * **100 tokens under `3 s` (`TTFT=200ms`, FP16 `TPOT=20ms`):** FP16 `2,180 ms` (passes), INT8 `1,190 ms`, INT4 `695 ms`.
  * **1M reqs x 300 tokens in 8 hrs:** Required = $\frac{3 \times 10^8}{8 \times 3,600} = \mathbf{10,417\text{ tok/s}}$. If FP16 = `4,000` and INT8 = `8,000`, need larger batch, more GPUs, or verified INT4.

## 2. Affine quantization, PTQ vs. QAT (STE), pruning, and distillation (`M2-S6` to `S7`)

$$S = \frac{\beta - \alpha}{q_{\max} - q_{\min}}, \quad Z = \text{round}\!\left(q_{\min} - \frac{\alpha}{S}\right), \quad q = \text{clamp}\!\left(\text{round}\!\left(\frac{x}{S}\right) + Z,\; q_{\min},\; q_{\max}\right), \quad \hat{x} = S(q - Z)$$

* **Worked UINT8 example ($x = 0.5$ on `[-1.0, 1.0]` -> `[0, 255]`):** $S = 2/255 = 0.007843$, $Z = \text{round}(127.5) = \mathbf{128}$ (round-half-to-even), $q = \text{round}(63.75)+128 = \mathbf{192}$, $\hat{x} = \mathbf{0.502}$ (`0.002` error).
* **Per-channel vs. per-tensor:** Per-channel assigns independent `(S_c, Z_c)` per filter so one outlier channel does not crush 63 normal channels to zero.

```mermaid
flowchart TD
    Start["Trained FP32 Model"] --> PTQ["Try PTQ first (no retraining)"]
    PTQ --> Dyn["Dynamic PTQ<br/>Activations scaled on-the-fly (FC/RNN)"]
    PTQ --> Stat["Static PTQ<br/>Calibration dataset fixes activation (S, Z) and cache (CNNs)"]
    Stat --> Gate{"Meets accuracy target<br/>(e.g. >= 94%)?"}
    Gate -- "Yes" --> TRT["Export to TensorRT INT8"]
    Gate -- "No (95% -> 90%)" --> QAT["QAT: Fake-quantize nodes during fine-tuning<br/>+ STE sets d(x_hat)/dx = 1 inside clamp bounds"]
```

* **Straight-Through Estimator (STE):** `round()` has derivative `0` almost everywhere; STE rounds normally in forward (**fake quantization**) and passes $\frac{\partial \hat{x}}{\partial x} = 1$ in backward so weights adapt.
* **Pruning & distillation:**
  * **Structured pruning** deletes whole filters/heads for immediate GPU speedup; **unstructured pruning** zeroes scattered weights (90% sparsity != 10x speed without **NVIDIA 2:4 sparse Tensor Cores**).
  * **Distillation loss:** $\mathcal{L}_{\text{distill}} = \alpha\,\mathcal{L}_{\text{CE}}(y, \sigma(z_s)) + (1 - \alpha)\,T^2\,\text{KL}(\sigma(z_t / T)\,\|\,\sigma(z_s / T))$.
  * **Five official recipes (`M2-S7`):** Mobile (Quant+Distill), Autonomous Vehicle (Struct Prune+FP16/INT8+FT), Medical (Mild Struct Prune+Distill), IoT Agri (Distill+INT8), LLM (INT8/INT4 Quant).

## 3. ONNX (`dynamo=True`), TensorRT, and Triton / vLLM batching (`M2-S8`)

```mermaid
flowchart LR
    PT["PyTorch (.pt)"] --> ONNX["torch.onnx.export(..., dynamo=True, dynamic_shapes=...)<br/>+ verify_onnx_program() parity check"]
    ONNX --> TRT["TensorRT Builder (trtexec + Opt Profiles)<br/>1. Layer Fusion (Conv+BN+ReLU)<br/>2. Precision Opt . 3. Auto-Tuning . 4. Memory Reuse"]
    TRT --> Plan["GPU Engine (.plan)"] --> Serve["Triton / ORT / vLLM"]
```

* **ONNX & TensorRT:** Export with `torch.onnx.export(..., dynamo=True, dynamic_shapes=...)` and verify via `verify_onnx_program()`. TensorRT fuses `Conv + BN + ReLU` into one kernel (keeping intermediates in SRAM/registers instead of 3 HBM round trips) and uses optimization profiles (`min / opt / max`) for dynamic batch sizes.
* **Batching modes (verified via `triton-inference-server/server` and `vllm-project/vllm`):**
  * **Static:** Fixed batch $B$.
  * **Triton dynamic:** `max_batch_size` is a ceiling (not a wait target); `preferred_batch_size` triggers immediate dispatch (omit for single-profile TensorRT); `max_queue_delay_microseconds` bounds extra wait when no preferred size forms.
  * **vLLM continuous batching + PagedAttention:** Combines **iteration-level scheduling with chunked prefill** (mixing prefill chunks and decode steps in one shared token budget, swapping finished replies out every step) with **PagedAttention** (storing KV-cache in non-contiguous fixed-size blocks via block tables to eliminate contiguous max-length VRAM fragmentation).

# CO3: Module M3 - Training deep networks (15 marks)

## 1. PyTorch autograd, optimizers, and LR schedules (`M3-S9` to `S10`)

* **Autograd (`M3-S9`):** Dynamic DAG (`grad_fn`); `.backward()` accumulates (`+=`) into `.grad` -> call `optimizer.zero_grad(set_to_none=True)`. Worked `MSELoss([10,20,30], [12,18,33]) = (4+4+9)/3 = 5.6667`. Contexts: `detach()`, `torch.no_grad()`, `torch.inference_mode()` (fastest for serving), and `torch.autograd.Function` for custom ops (like STE).
* **Optimizers (`M3-S10`):**
  * **SGD + Momentum** ($v_t = 0.9 v_{t-1} + g_t$, 1 state): strong CNN generalization.
  * **AdamW** (2 states `m, v` + **decoupled weight decay** $\theta \leftarrow \theta - \eta\lambda\theta$): Transformer default (beats Adam+L2).
  * **Lion** (sign of momentum + decoupled decay, 1 state): half AdamW's optimizer VRAM.
* **Six classroom scenarios + 4-step exam formula (`M3-S10`):**
  * Fruit CNN first try -> `AdamW + Step/Cosine` · Established vision CNN -> `SGD+Mom + Step` · Pretrained Transformer FT -> `AdamW + Warmup -> Linear/Cosine` · Oscillating loss -> `Lower LR / Decay` · Validation plateau -> `Reduce-on-Plateau` · Tight VRAM -> `SGD/Lion + Step/Cosine`.
  * **4-step formula:** Identify scenario -> name optimizer + schedule -> explain mechanism -> connect to convergence/stability/VRAM.

## 2. Three-way GPU memory toolkit (`M3-S11`) and verified AMP loop

| Technique | Memory target | Mechanism | Trade-off and rule |
| :--- | :--- | :--- | :--- |
| AMP (`torch.amp`) | Precision VRAM | FP16/BF16 forward + FP32 master weights (FP16 5-bit exp needs `GradScaler`; BF16 8-bit exp needs none) | Often faster via Tensor Cores; call `scaler.unscale_(opt)` once before `clip_grad_norm_` |
| Gradient accumulation | Micro-batch activations | Divide micro-batch loss by $k$, sum `.grad`, step once ($\text{Eff} = \text{micro} \times \text{accum} \times N_{\text{GPUs}}$) | Keep scale constant across all $k$ micro-batches |
| Gradient checkpointing | Deep intermediate activations | Discard forward activations; recompute during backward (`checkpoint(fn, x, use_reentrant=False, preserve_rng_state=True)`) | Adds ~20 to 30% compute; explicitly pass `use_reentrant=False` (omitting triggers deprecation warning/future error); `preserve_rng_state=True` stashes CPU + one accelerator RNG for reproducible dropout (do not move tensors across devices inside `fn`) |

```python
scaler = torch.amp.GradScaler("cuda")
optimizer.zero_grad(set_to_none=True)

for step, (x, y) in enumerate(loader):
    with torch.autocast(device_type="cuda", dtype=torch.float16):
        loss = loss_fn(model(x), y) / accum_steps
    scaler.scale(loss).backward()               # Call backward() outside autocast

    if (step + 1) % accum_steps == 0:
        scaler.unscale_(optimizer)               # Call once before clipping (twice raises RuntimeError)
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
        scaler.step(optimizer)                   # Skips step if inf/NaN found; never double-unscales
        scaler.update()                          # Update scale only at effective-batch boundary
        optimizer.zero_grad(set_to_none=True)
```

## 3. PyTorch DDP 6-step workflow and atomic checkpointing (`M3-S12`)

```mermaid
flowchart LR
    subgraph DP["Legacy nn.DataParallel"]
        P0["1 Python Process (GIL)"] --> G0["GPU 0 Hub (replicates model every pass)"] --> G1["GPU 1"]
    end
    subgraph DDP["DistributedDataParallel (torchrun)"]
        R0["Rank 0 -> GPU 0<br/>(Saves Atomic Checkpoint)"] <-->|"NCCL Bucket All-Reduce (bucket_cap_mb)<br/>Overlapped with backward<br/>gradient_as_bucket_view=True"| R1["Ranks 1..3 -> GPUs 1..3"]
    end
```

* **6-step DDP workflow:**
  1. `dist.init_process_group(backend="nccl")` (`world_size`, `rank`).
  2. `torch.cuda.set_device(LOCAL_RANK)` (1 dedicated process per GPU, zero Python GIL contention).
  3. `DDP(model, device_ids=[local_rank], gradient_as_bucket_view=True)` (`bucket_cap_mb` overlaps All-Reduce with backward; bucket-view `.grad` saves full gradient-size VRAM copy, though `.grad.detach_()` is unsupported).
  4. `DistributedSampler(dataset, shuffle=True)` + call `sampler.set_epoch(epoch)` every epoch.
  5. Local forward/backward + averaged All-Reduce gradients keep replicas synced.
  6. **Atomic checkpointing (Rank 0 only):** Save `{epoch, model.module.state_dict(), optimizer, scheduler, scaler, RNG}` to `tmp`, then call `os.replace(tmp, CKPT)`. All ranks resume via `torch.load(CKPT, map_location=device)` (use sharded checkpoints for FSDP/ZeRO).
* **4-GPU traffic-signal scenario (`M3-S12`):** `51,200` images, `4` GPUs, `global = 256` -> `local = 64`, `12,800` imgs/rank, `200` steps/epoch. Crash at Epoch 7 Step 120 resumes cleanly from Rank 0's atomic Epoch 6 checkpoint.

# KL University mid-term scenario playbook (3 x 15 marks)

* **Q1 (CO1, 15M) - VisionPort campus traffic deployment:**
  * **(a) [5M]** `[8, 20, 4, 9, 14, 5] = 60 ms`; 3x faster GPU gives `54 ms` (`1.11x`, Amdahl). GPU B (`2.4M img/$`) beats GPU A (`1.8M img/$`) by +33.3% under `<= 20 ms` GPU SLO.
  * **(b) [6M]** Trace `(H,W,3) -> (B,3,640,640) -> (B,N,6)`; move `20 ms` CPU preprocess + `14 ms` NMS (`56.7%`) to GPU; compile `.plan` directly on GPU B.
  * **(c) [4M]** For `p50=8 ms, p99=190 ms`, profile dynamic-batch queue delay, CPU decode/GC pauses, and PCIe stalls before touching weights.
* **Q2 (CO2, 15M) - 7B serving constraints & autonomous detector compression:**
  * **(a) [5M]** 7B on 16 GB GPU (`2 GB` overhead, `14 GB` free): FP32 `28 GB` OOM, FP16 `14 GB` (`0 GB` KV), **INT8 `7 GB` (`7 GB` KV, default)**. `100` tokens @ `TTFT=200ms, TPOT=20ms` = `2,180 ms` (FP16) vs. `1,190 ms` (INT8). Affine check: `x=0.5 -> Z=128, q=192, x_hat=0.502`.
  * **(b) [6M]** Detector dropping `95% -> 90% < 94%` under Static INT8 PTQ -> structured pruning + QAT with STE (recovers `>= 94%`).
  * **(c) [4M]** `torch.onnx.export(..., dynamo=True, dynamic_shapes=...)` + `verify_onnx_program` -> TensorRT (`Conv+BN+ReLU` fusion + opt profiles); keep `max_queue_delay_microseconds` tiny for vehicle safety; for LLM serving use vLLM continuous batching + PagedAttention.
* **Q3 (CO3, 15M) - 4-GPU reproducible AMP, checkpointing, and DDP training:**
  * **(a) [5M]** `51,200` imgs, `4` GPUs, `global=256`, `micro=16` -> `accum = 4`, `12,800` imgs/rank, `200` steps/epoch. Contrast AMP, accumulation, and checkpointing (`use_reentrant=False`, `preserve_rng_state=True`).
  * **(b) [6M]** Verified AMP loop (`scaler.unscale_(opt)` once before `clip_grad_norm_`, `backward()` outside `autocast`) + `AdamW + Warmup -> Cosine` via 4-step formula.
  * **(c) [4M]** Migrate `DataParallel` -> `DDP` (`DistributedSampler.set_epoch()`, `bucket_cap_mb`, `gradient_as_bucket_view=True`) + Rank-0 atomic `os.replace(tmp, CKPT)`.
