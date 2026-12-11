# Deep Learning with Accelerated Computing (CO1 to CO3)

Exam: Thursday, Dec 17, 2026, 10:00 to 11:30 AM IST. Format: 45 marks in 90 minutes, split into three 15-mark scenario questions (Q1 = CO1, Q2 = CO2, Q3 = CO3). Scope: Lecture Sessions 1 to 12 (`M1-S1` through `M3-S12`), Skilling Sessions 1 to 24, and *Drishti* SLM.

## Handout and lecture slide coverage map

| Sessions | CO | Topics covered |
| :--- | :---: | :--- |
| M1-S1 to S4 | CO1 | DLAC profiling rule, VisionPort 8-stage serving stack and tensor shapes at each stage, confidence thresholding and NMS, six codebase modules and COCO JSON, why `.pt`, `.onnx`, and `.plan` files are not interchangeable, training vs. inference, GPU economics (`H100`, `A100`, `L40S`, `RTX 4090`) and throughput/$, Amdahl's Law, tail latency (`p50=8ms`, `p99=190ms`), DLAC vs. NLPL/GALE vs. EATM |
| M2-S5 to S8 | CO2 | Inference-cost equation (latency, throughput, VRAM, power), seven core formulas and LLM serving math (`TTFT + (N-1)*TPOT`, `1/TPOT`, energy `Wh`/`inf/J`, Little's Law concurrency), three deployment constraint numericals (7B on 16 GB GPU -> INT8 default, 100-token `<3s`, `1M x 300` in 8h = `10,417 tok/s`), affine quantization `(S, Z, q, x_hat)`, per-channel vs. per-tensor, Dynamic vs. Static PTQ vs. QAT (STE), structured vs. unstructured pruning (`2:4` Tensor Cores), knowledge distillation and five official recipes, `torch.onnx.export(..., dynamo=True)` and `verify_onnx_program`, TensorRT four pillars and optimization profiles, static vs. Triton dynamic batching vs. vLLM continuous batching |
| M3-S9 to S12 | CO3 | PyTorch autograd (`requires_grad`, dynamic DAG, `grad_fn`, `MSELoss=5.6667`, `zero_grad`, `detach()`, `no_grad()`, `inference_mode()`, custom `autograd.Function`), SGD+Momentum, AdamW (decoupled weight decay), Lion (1 state), LR schedules (warmup, step, cosine, one-cycle, Reduce-on-Plateau), six classroom scenarios and 4-step exam formula, 3-way GPU memory toolkit (AMP vs. gradient accumulation vs. gradient checkpointing `use_reentrant=False`), exact AMP + `unscale_()` clipping loop, PyTorch DDP 6-step workflow (`init_process_group`, `LOCAL_RANK`, `DistributedSampler.set_epoch()`, `bucket_cap_mb`, `gradient_as_bucket_view=True`) vs. `DataParallel`, 4-GPU traffic-signal scenario (`51,200` images, `200` steps/epoch), full vs. sharded checkpointing and atomic `os.replace(tmp, CKPT)` |

# CO1: Module M1 - The deep learning system as a whole (15 marks)

## 1. VisionPort serving stack and tensor shapes

DLAC follows one engineering law: **a speedup you did not profile is a rumour**. VisionPort detects cars, auto-rickshaws, and pedestrians in Indian traffic images across an eight-stage pipeline:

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

| Stage | Operation | Format / tensor shape |
| :--- | :--- | :--- |
| 1. HTTP request | Compressed camera upload | Binary JPEG bytes |
| 2. Decode and letterbox | Decompress pixels and pad aspect ratio to square | `uint8` `(H, W, 3)` -> `(640, 640, 3)` (HWC) |
| 3. Normalize and transpose | Divide by `255.0`, reorder channels first for GPU kernels | `float32`/`float16` `(3, 640, 640)` (CHW) |
| 4. Triton dynamic batch | Pack $B$ concurrent images and copy CPU -> GPU (H2D) | `(B, 3, 640, 640)` (NCHW) |
| 5. TensorRT engine | Fused forward pass on Tensor Cores | `(B, N_boxes, 6)` (`config.pbtxt`: `dims: [-1, 6]`) |
| 6. Postprocessing | Copy GPU -> CPU (D2H), drop `< 0.50`, run NMS | JSON list of `{class, confidence, [x, y, w, h]}` |

* **Confidence thresholding and NMS:** On candidate scores `[0.95, 0.49, 0.50, 0.12]` with threshold `0.50`, keeping `>= 0.50` retains `0.95` and `0.50`. **Non-Maximum Suppression (NMS)** then keeps the top-scoring box per object and deletes overlapping same-class duplicates above an IoU cutoff (such as `0.45`).

## 2. Six codebase modules, COCO JSON, and model artifacts

VisionPort separates cleanly into six modules: data pipeline, model architecture, training loop, evaluation harness (`mAP@0.5`), optimization script (`PyTorch -> ONNX -> TensorRT`), and Triton `config.pbtxt`. Its dataset uses **COCO JSON**, which stores three top-level lists: `images` (`image_id`), `categories` (`category_id`), and `annotations` (`[x, y, width, height]` bounding boxes).

Three model files appear in the lifecycle, and none can replace the others:

| Artifact | Contents | Purpose and limits |
| :--- | :--- | :--- |
| PyTorch checkpoint (`.pt`) | Weights, optimizer state, LR scheduler, epoch | Required for training and resuming; slow for live serving |
| ONNX graph (`.onnx`) | Framework-independent math graph and weights | Portable across runtimes, but untuned for a specific GPU |
| TensorRT engine (`.plan`) | Fused CUDA kernels auto-tuned for one exact GPU model | Fastest inference; cannot train, and an L40S `.plan` will not run on an H100 |

## 3. Training vs. inference, GPU economics, and Amdahl's Law

* **Training vs. inference:** Training runs forward, backward, and optimizer updates, holding weights, gradients, optimizer states (2x for AdamW), and saved activations in VRAM while optimizing samples/sec. Inference runs forward only under `torch.inference_mode()`, optimizing `p99` tail latency, throughput per dollar, and power. Changing input resolution or pixel normalization during training without updating Triton preprocessing causes silent accuracy drops.
* **GPU economics:** $\text{Throughput/\$} = \frac{\text{Throughput (img/s)} \times 3,600}{\text{Hourly Cost (\$/hr)}}$. Pick in four steps: VRAM fit -> `p99` latency SLO -> highest throughput/$ -> cheapest passing GPU. In Classroom M1-S3, GPU A (`1,500 img/s @ $3.00/hr` = `1.8M img/$`) loses to GPU B (`600 img/s @ $0.90/hr` = **`2.4M img/$`**, +33.3% more value per dollar). Reference hardware: `H100` (80 GB, giant LLM training), `A100` (40/80 GB, enterprise training), **`L40S` (48 GB, high throughput/$ for CV and GenAI serving)**, `RTX 4090` (24 GB, lab prototyping).
* **Amdahl's Law and tail latency:** On a 60 ms pipeline `[8, 20, 4, 9, 14, 5]`, speeding up the `9 ms` GPU step 3x (`9 -> 3 ms`) trims total time only to `54 ms` (`1.11x`) because `20 ms` CPU preprocessing and `14 ms` postprocessing consume `56.7%` of total latency. When `p50 = 8 ms` and `p99 = 190 ms`, profile dynamic-batch queue wait, CPU decode/GC pauses, and PCIe transfer stalls before touching model weights.
* **Course boundaries:** DLAC covers CV/DL depth, CUDA, TensorRT/Triton, and training scale. NLPL/GALE covers LLMs, tokenization, RAG, and PEFT. EATM covers TinyML on microcontrollers (ESP32, STM32).

# CO2: Module M2 - Inference optimization (15 marks)

## 1. Inference-cost equation, core formulas, and LLM serving math (`M2-S5`)

Every deployment trades off four coupled variables: latency (ms), throughput (req/s), GPU memory (VRAM), and power (W). Forcing batch size to 1 minimizes latency while starving Tensor Cores and hurting throughput/$.

| Metric | Formula | Practice check (`M2-S5`) |
| :--- | :--- | :--- |
| Total latency and throughput | $\sum \text{stage times}$; $\text{Inputs} / \text{Time}$ | `8 + 15 + 5 = 28 ms`; `600 / 12 s = 50 img/s` |
| Weight memory and % cut | $\text{Params} \times (\text{Bits}/8)$; $\frac{\text{Orig}-\text{New}}{\text{Orig}}\times 100$ | `50M x 32 / 8 = 200 MB`; `800 -> 200 MB = 75%` |
| Energy and efficiency | $\text{Power} \times \text{Time}$; $\text{Inferences} / \text{Energy}$ | `250 W x 4 h = 1 kWh`; `10,000 / 100 J = 100 inf/J` |
| End-to-end LLM latency | $\text{TTFT} + (N - 1) \times \text{TPOT}$ | `200 ms + 99 x 20 ms = 2,180 ms` (FP16) |
| Speed and concurrency | $1 / \text{TPOT}$; $\text{Throughput} \times \text{Latency}$ | Batch decode = `(B x tok/step) / step_time` |

Autoregressive decoding is memory-bandwidth bound, so cutting precision (`FP32 4 B -> FP16/BF16 2 B -> INT8 1 B -> INT4 0.5 B`) roughly doubles decode speed per halving (with real INT4 gains reduced by dequantization overhead). Follow the 4-step precision method (Memory -> Latency/Throughput -> Accuracy -> Lowest passing precision):

1. **7B on 16 GB GPU (2 GB CUDA overhead, 14 GB free):** FP32 (`28 GB`) OOMs. FP16 (`14 GB`) leaves `0 GB` for KV cache and fails. **INT8 (`7 GB`, leaving `7 GB` KV cache) is the sensible default.** INT4 (`3.5 GB`, `10.5 GB` KV) is chosen only when higher concurrency is needed and accuracy passes.
2. **100 tokens under `3 s` (`TTFT = 200 ms`, FP16 `TPOT = 20 ms`):** FP16 takes `2,180 ms` (passes), INT8 (`~10 ms`) takes `1,190 ms`, INT4 (`~5 ms`) takes `695 ms`.
3. **1,000,000 requests x 300 tokens in 8 hours:** Required throughput = $\frac{3 \times 10^8}{8 \times 3,600} = \mathbf{10,417\text{ tok/s}}$. If FP16 gives `4,000 tok/s` and INT8 gives `8,000 tok/s`, both miss the target and need larger batches, more GPUs, or verified INT4.

## 2. Affine quantization, PTQ vs. QAT (STE), pruning, and distillation (`M2-S6` to `S7`)

Quantization maps floating-point range $[\alpha, \beta]$ onto integer ticks $[q_{\min}, q_{\max}]$ to shrink VRAM 4x and run on INT8 Tensor Cores:

$$S = \frac{\beta - \alpha}{q_{\max} - q_{\min}}, \quad Z = \text{round}\!\left(q_{\min} - \frac{\alpha}{S}\right), \quad q = \text{clamp}\!\left(\text{round}\!\left(\frac{x}{S}\right) + Z,\; q_{\min},\; q_{\max}\right), \quad \hat{x} = S(q - Z)$$

* **Worked UINT8 example:** Map $x = 0.5$ from `[-1.0, 1.0]` to `[0, 255]`. $S = 2 / 255 = 0.007843$, $Z = \text{round}(127.5) = \mathbf{128}$ (round-half-to-even), $q = \text{round}(63.75) + 128 = \mathbf{192}$, and dequantized $\hat{x} = 0.007843 \times (192 - 128) = \mathbf{0.502}$ (`0.002` error).
* **Per-channel vs. per-tensor:** Per-tensor shares one `(S, Z)` across an entire layer, so one outlier filter in `[-100, 100]` crushes 63 normal filters in `[-0.5, 0.5]` to zero. Per-channel gives each output filter its own `(S_c, Z_c)` ruler.

```mermaid
flowchart TD
    Start["Trained FP32 Model"] --> PTQ["Try PTQ first (no retraining)"]
    PTQ --> Dyn["Dynamic PTQ<br/>Activations scaled on-the-fly (FC/RNN)"]
    PTQ --> Stat["Static PTQ<br/>Calibration dataset fixes activation (S, Z) and cache (CNNs)"]
    Stat --> Gate{"Meets accuracy target<br/>(e.g. >= 94%)?"}
    Gate -- "Yes" --> TRT["Export to TensorRT INT8"]
    Gate -- "No (95% -> 90%)" --> QAT["QAT: Fake-quantize nodes during fine-tuning<br/>+ STE sets d(x_hat)/dx = 1 inside clamp bounds"]
```

* **Why QAT uses the Straight-Through Estimator (STE):** `round()` has zero derivative almost everywhere, which kills backpropagation. STE applies rounding normally in the forward pass (**fake quantization**) and treats it as identity ($\frac{\partial \hat{x}}{\partial x} = 1$ inside clamp bounds) in the backward pass so weights adapt to rounding error.
* **Pruning and distillation:** **Structured pruning** deletes entire filters or heads for immediate GPU GEMM speedup. **Unstructured pruning** zeroes scattered weights, so 90% sparsity does not produce 10x speedup on dense GPUs without **NVIDIA 2:4 sparse Tensor Cores** (2 zeros per 4 contiguous values, up to 2x speedup). **Knowledge distillation** trains a small student on softened teacher logits ($T > 1$):
  $$\mathcal{L}_{\text{distill}} = \alpha\,\mathcal{L}_{\text{CE}}(y, \sigma(z_s)) + (1 - \alpha)\,T^2\,\text{KL}\!\left(\sigma(z_t / T)\;\|\;\sigma(z_s / T)\right)$$
* **Five official compression recipes (`M2-S7`):** Mobile classification -> quantization + distillation; Autonomous vehicle detection -> structured pruning + FP16/INT8 + fine-tuning; Medical imaging -> mild structured pruning + distillation; IoT agriculture -> distillation + INT8; LLM deployment -> INT8/INT4 quantization.

## 3. ONNX (`dynamo=True`), TensorRT, and Triton batching (`M2-S8`)

```mermaid
flowchart LR
    PT["PyTorch (.pt)"] --> ONNX["torch.onnx.export(..., dynamo=True, dynamic_shapes=...)<br/>+ verify_onnx_program() parity check"]
    ONNX --> TRT["TensorRT Builder (trtexec + Opt Profiles)<br/>1. Layer Fusion (Conv+BN+ReLU)<br/>2. Precision Opt . 3. Auto-Tuning . 4. Memory Reuse"]
    TRT --> Plan["GPU Engine (.plan)"] --> Serve["Triton / ORT / vLLM"]
```

* **ONNX export and TensorRT fusion:** Modern PyTorch exports with `torch.onnx.export(model, args, dynamo=True, dynamic_shapes=...)` and checks numerical parity via `torch.onnx.verification.verify_onnx_program(...)`. TensorRT fuses `Conv + BatchNorm + ReLU` into one kernel so intermediates stay in registers/SRAM instead of reading and writing HBM three times. Dynamic batch sizes require optimization profiles (`min / opt / max`).
* **Batching modes (verified against `triton-inference-server/server`):** **Static batching** uses a fixed batch $B$. In **Triton dynamic batching**, `max_batch_size` is a capacity ceiling rather than a target Triton waits to fill; `preferred_batch_size` triggers immediate dispatch once queued requests reach a listed size (requests larger than the largest preferred size also dispatch immediately); `max_queue_delay_microseconds` bounds the extra wait when no preferred size is met. For TensorRT models, omit `preferred_batch_size` unless using multiple optimization profiles. **vLLM continuous batching** swaps finished LLM sequences out at every single decode token step.

# CO3: Module M3 - Training deep networks (15 marks)

## 1. PyTorch autograd, optimizers, and LR schedules (`M3-S9` to `S10`)

* **Autograd (`M3-S9`):** Operations on `requires_grad=True` tensors build a dynamic DAG (`define-by-run`) where outputs store `grad_fn`. Calling `loss.backward()` traverses the DAG via the chain rule and accumulates (`+=`) into `.grad`, so always call `optimizer.zero_grad(set_to_none=True)`. Worked `MSELoss`: `y_true = [10.0, 20.0, 30.0]`, `y_pred = [12.0, 18.0, 33.0]` -> errors `[+2, -2, +3]` -> `(4 + 4 + 9) / 3 = 5.6667`. Contexts: `detach()` severs a tensor from the graph, `torch.no_grad()` disables tracking, `torch.inference_mode()` is fastest for serving, and custom gradients (such as STE) subclass `torch.autograd.Function`.
* **Optimizers (`M3-S10`):** **SGD + Momentum** ($v_t = 0.9 v_{t-1} + g_t$, 1 state) generalizes well on vision CNNs. **AdamW** tracks first and second moments (`m, v`, 2 states) and applies **decoupled weight decay** ($\theta \leftarrow \theta - \eta\lambda\theta$) directly to weights rather than scaling L2 inside $\sqrt{\hat{v}_t}$. **Lion** uses the sign of momentum with decoupled decay (1 state, half AdamW's optimizer VRAM).
* **Six classroom scenarios and 4-step exam formula (`M3-S10`):** Fruit CNN first experiment -> `AdamW + Step/Cosine`; established vision CNN -> `SGD+Mom + Step`; pretrained Transformer fine-tuning -> `AdamW + Warmup -> Linear/Cosine`; oscillating loss -> `Lower LR / Decay`; validation plateau -> `Reduce-on-Plateau`; tight VRAM -> `SGD or Lion + Step/Cosine`. Write answers in four steps: identify scenario -> name optimizer and schedule -> explain mechanism -> tie to convergence, stability, or VRAM.

## 2. Three-way GPU memory toolkit (`M3-S11`) and verified AMP loop

| Technique | Memory target | Mechanism | Trade-off and rule |
| :--- | :--- | :--- | :--- |
| AMP (`torch.amp`) | Precision VRAM | FP16/BF16 forward + FP32 master weights (FP16 5-bit exp needs `GradScaler` against underflow; BF16 8-bit exp needs none) | Often faster via Tensor Cores; call `scaler.unscale_(opt)` once before `clip_grad_norm_` |
| Gradient accumulation | Micro-batch activations | Divide micro-batch loss by $k$, sum `.grad` over $k$ steps, step once ($\text{Eff} = \text{micro} \times \text{accum} \times N_{\text{GPUs}}$) | Keep scale fixed across all $k$ micro-batches |
| Gradient checkpointing | Deep intermediate activations | Discard forward activations and recompute during backward (`checkpoint(fn, x, use_reentrant=False)`) | Adds ~20 to 30% compute to save large amounts of activation VRAM |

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

1. `dist.init_process_group(backend="nccl")` sets up `world_size` processes (`rank = 0 .. world_size-1`).
2. `torch.cuda.set_device(LOCAL_RANK)` assigns one dedicated process per GPU, eliminating Python GIL contention.
3. `DDP(model, device_ids=[local_rank], gradient_as_bucket_view=True)` groups gradients into `bucket_cap_mb` buckets and starts NCCL All-Reduce while backward is still executing. `gradient_as_bucket_view=True` maps `.grad` directly onto bucket memory, saving a full gradient-size VRAM copy (note: `.grad.detach_()` is unsupported).
4. `DistributedSampler(dataset, shuffle=True)` shards data without overlap; call `sampler.set_epoch(epoch)` every epoch so shuffling varies.
5. Local forward/backward plus All-Reduce averages gradients identically across every rank.
6. **Atomic checkpointing (Rank 0 only):** Save `{epoch, model.module.state_dict(), optimizer, scheduler, scaler, RNG}` to `tmp`, then call `os.replace(tmp, CKPT)` so crashes never leave half-written files. All ranks resume via `torch.load(CKPT, map_location=device)` (use sharded checkpoints for FSDP/ZeRO models).

* **4-GPU traffic-signal scenario (`M3-S12`):** `51,200` images, `4` GPUs, `global_batch = 256` -> `local_batch = 64`, `12,800` images/rank/epoch, `200` steps/epoch. If a node fails at Epoch 7 Step 120, relaunching `torchrun` reloads Rank 0's atomic Epoch 6 checkpoint onto all 4 GPUs cleanly.

# KL University mid-term scenario playbook (3 x 15 marks)

### Q1 (CO1, 15M): VisionPort campus traffic deployment
* **(a) [5M]** `[8, 20, 4, 9, 14, 5] = 60 ms`. Speeding up the `9 ms` GPU 3x gives `54 ms` (`1.11x`, Amdahl's Law). GPU B (`2.4M img/$`) beats GPU A (`1.8M img/$`) by +33.3% while meeting `<= 20 ms` GPU SLO.
* **(b) [6M]** Trace `(H,W,3) -> (B,3,640,640) -> (B,N,6)`. Move `20 ms` CPU preprocess and `14 ms` NMS (`56.7%`) to GPU, and compile `.plan` directly on GPU B.
* **(c) [4M]** For `p50=8 ms, p99=190 ms`, profile dynamic-batch queue delay, CPU decode/GC pauses, and PCIe stalls before changing weights.

### Q2 (CO2, 15M): 7B serving constraints and autonomous detector compression
* **(a) [5M]** 7B on 16 GB GPU (`2 GB` overhead, `14 GB` free): FP32 `28 GB` OOM, FP16 `14 GB` (`0 GB` KV), **INT8 `7 GB` (`7 GB` KV, default)**. `100` tokens at `TTFT=200ms, TPOT=20ms` = `2,180 ms` (FP16) vs. `1,190 ms` (INT8). Affine check: `x=0.5 -> Z=128, q=192, x_hat=0.502`.
* **(b) [6M]** Detector dropping `95% -> 90% < 94%` under Static INT8 PTQ -> structured pruning (immediate GEMM speedup) + QAT with STE (recovers `>= 94%`).
* **(c) [4M]** `torch.onnx.export(..., dynamo=True, dynamic_shapes=...)` + `verify_onnx_program` -> TensorRT (`Conv+BN+ReLU` fusion + opt profiles); keep `max_queue_delay_microseconds` tiny for vehicle safety.

### Q3 (CO3, 15M): 4-GPU reproducible AMP, checkpointing, and DDP training
* **(a) [5M]** `51,200` images, `4` GPUs, `global=256`, `micro=16` -> `accum = 256 / (16 x 4) = 4`, `12,800` imgs/rank, `200` steps/epoch. Contrast AMP, gradient accumulation, and gradient checkpointing (`use_reentrant=False`).
* **(b) [6M]** Provide the verified AMP loop (`scaler.unscale_(opt)` once before `clip_grad_norm_`, `backward()` outside `autocast`) and justify `AdamW + Warmup -> Cosine` via the 4-step formula.
* **(c) [4M]** Migrate `DataParallel` -> `DDP` (`DistributedSampler.set_epoch()`, `bucket_cap_mb`, `gradient_as_bucket_view=True`) + Rank-0 atomic `os.replace(tmp, CKPT)`.
