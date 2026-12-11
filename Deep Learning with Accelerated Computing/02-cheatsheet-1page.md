# Deep Learning with Accelerated Computing: 1-page cheat sheet (CO1 to CO3)

Exam: Thu, Dec 17, 2026, 10:00 to 11:30 AM. 45 marks (3 x 15M scenarios).

## CO1: The deep learning system as a whole (15M)
* **Profiling rule:** A speedup you did not profile is a rumour.
* **VisionPort shapes:** `JPEG -> Gateway -> Preprocess (letterbox (640,640,3) HWC -> float CHW) -> Triton ((B,3,640,640), dims:[-1,6]) -> TensorRT (.plan, GPU-specific) -> GPU -> Postprocess (>=0.50 + NMS) -> JSON`.
* **COCO JSON and artifacts:** `images`, `categories`, `annotations [x,y,w,h]`. `.pt` (train/resume), `.onnx` (portable graph), and `.plan` (GPU-specific fused TRT engine) are not interchangeable.
* **Training vs. inference:** Training runs Fwd + Bwd + Opt + Activations (high VRAM, samples/s). Inference runs Fwd only (`inference_mode()`, `p99`, throughput/$, power).
* **GPU economics and Amdahl:** $\text{Throughput/\$} = \frac{\text{img/s}\times 3600}{\text{\$/hr}}$ (GPU B `2.4M` > GPU A `1.8M img/$`; L40S is high value for CV serving). `[8, 20, 4, 9, 14, 5] = 60 ms` -> 3x faster GPU yields `54 ms` (`1.11x`). For `p50=8ms, p99=190ms`, profile batch queue, CPU decode/GC, and PCIe stalls.
* **Boundaries:** DLAC (CV/CUDA/TRT/Triton/scale), NLPL/GALE (LLMs/RAG/PEFT), EATM (TinyML MCUs).

## CO2: Inference optimization (`M2-S5` to `S8`, 15M)
* **Core and LLM serving formulas (`S5`):** Latency `Output - Input`, Throughput `Inputs / Time`, Weight Mem `Params x Bits / 8`, Energy `Power x Time` (`250 W x 4 h = 1 kWh`), Efficiency `Inferences / Energy` (`100 inf/J`), `% Mem Cut`, **LLM Latency `TTFT + (N-1)*TPOT`** (`200 + 99*20 = 2,180 ms`), `1/TPOT`, Concurrency `Throughput x Latency`, Req tok/s `(1M x 300) / (8 x 3600) = 10,417 tok/s`.
* **7B on 16 GB GPU (2 GB CUDA overhead, 14 GB free):** FP32 `28G` OOM, FP16 `14G` (`0G` KV -> fails), **INT8 `7G` (`7G` KV -> default)**, INT4 `3.5G` (`10.5G` KV). Four steps: Memory -> Latency/Throughput -> Accuracy -> Lowest passing precision.
* **Affine quant and PTQ vs. QAT (`S6`):** $q = \text{clamp}(\text{round}(x/S) + Z)$, $\hat{x} = S(q - Z)$ (`x=0.5` on `[-1,1]` UINT8 -> `Z=128, q=192, x_hat=0.502`). Per-channel beats per-tensor. Dynamic PTQ (FC/RNN) vs. Static PTQ (calibration cache, CNN). Accuracy drop (`95% -> 90% < 94%`) -> QAT (fake-quantize + STE `d_x_hat/dx = 1`).
* **Pruning, distillation, and 5 recipes (`S7`):** Structured (immediate GPU speedup) vs. unstructured (90% sparsity != 10x speedup without 2:4 sparse Tensor Cores). Distillation: $\alpha\text{CE} + (1-\alpha)T^2\text{KL}$. Recipes: Mobile (Quant+Distill), Auto Vehicle (Struct Prune+Quant+FT), Medical (Mild Struct Prune+Distill), IoT Agri (Distill+INT8), LLM (Quant).
* **ONNX, TRT, and Triton (`S8`):** `torch.onnx.export(..., dynamo=True, dynamic_shapes=...)` + `verify_onnx_program` -> TensorRT (Layer Fusion `Conv+BN+ReLU`, Precision, Auto-Tune, Memory Reuse + opt profiles). Triton `max_batch_size` is a ceiling, `preferred_batch_size` dispatches immediately (omit for single-profile TRT), `max_queue_delay_microseconds` bounds extra wait; vLLM continuous batching.

## CO3: Training deep networks (`M3-S9` to `S12`, 15M)
* **Autograd (`S9`):** Dynamic DAG (`grad_fn`), `+=` accumulation -> `zero_grad(set_to_none=True)`. `MSELoss([10,20,30], [12,18,33]) = 5.6667`. `detach()`, `no_grad()`, `inference_mode()`, custom `autograd.Function`.
* **Optimizers and LR (`S10`):** SGD+Mom (`beta=0.9`, 1 state, CNNs), AdamW (2 states + decoupled decay, Transformers), Lion (1 state, half VRAM). Warmup -> Cosine / Step / One-Cycle / Reduce-on-Plateau. 4-step exam formula: scenario -> optimizer + schedule -> mechanism -> outcome.
* **3-way GPU memory toolkit (`S11`):** AMP (FP16 5-bit needs `GradScaler` + FP32 master weights; BF16 8-bit needs none), Gradient Accumulation ($\text{Eff} = \text{micro} \times \text{accum} \times N_{\text{GPUs}}$, `loss/accum`), Gradient Checkpointing (`checkpoint(fn, x, use_reentrant=False)`, ~20 to 30% extra compute). Exact AMP order: `autocast` fwd -> `loss/accum` -> `scaler.scale(loss).backward()` (outside autocast) -> `scaler.unscale_(opt)` once before `clip_grad_norm_` -> `scaler.step(opt)` -> `scaler.update()` -> `zero_grad()`.
* **DDP and atomic checkpoints (`S12`):** DP = 1 process (GIL + GPU-0). DDP = 1 process/GPU (`torchrun`, `init_process_group("nccl")`, `LOCAL_RANK`, `DistributedSampler.set_epoch(epoch)`, `bucket_cap_mb` overlapped All-Reduce, `gradient_as_bucket_view=True` [no `.grad.detach_()`]). 4-GPU traffic signal (`51,200` imgs, `global=256`): `local=64`, `12,800` imgs/rank, `200` steps/epoch. Rank 0 atomic `os.replace(tmp, CKPT)`; reload via `map_location=device`.
