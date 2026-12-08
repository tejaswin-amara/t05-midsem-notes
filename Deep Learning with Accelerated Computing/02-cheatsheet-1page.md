# Deep Learning with Accelerated Computing — 1-Page Exam-Morning Cheat Sheet (CO1–CO3)
**Exam:** Thu, Dec 17, 2026 · 10:00–11:30 AM · 45 Marks (3 × 15M Scenarios) · BTL3–5 Heavy

---

## CO1 · The Deep Learning System as a Whole (15M)
* **DLAC Covenant:** *"A speedup you did not profile is a rumour."*
* **VisionPort Stack & Shapes:** `JPEG → API Gateway → Preprocess (decode, letterbox (640,640,3) HWC → normalize float CHW) → Triton (Dynamic Batch (B,3,640,640), config.pbtxt dims:[-1,6]) → TensorRT (.plan, GPU-specific!) → GPU (Grid/Block/Thread) → Postprocess (Threshold ≥0.50 + NMS) → JSON Boxes`.
* **6 Codebase Pieces & COCO JSON:** Data pipeline (`images`, `categories`, `annotations [x,y,w,h]`) · Architecture · Training loop · Eval harness (mAP) · Opt script · Triton `config.pbtxt`.
* **3 Artifacts NOT Interchangeable:** **`.pt`** (training checkpoint + optimizer — resumable, slow serving) · **`.onnx`** (portable math graph, not GPU-tuned) · **`.plan`** (TensorRT fused GPU engine — fastest, cannot train, tied to 1 exact GPU architecture!).
* **Training vs Inference:** Training = Fwd+Bwd+Opt+Activations (high VRAM, large batch, throughput). Inference = Fwd only (`inference_mode()`, low VRAM, **`p99`**, **Throughput/$**, power).
* **GPU Economics:** $\text{Throughput/\$} = \frac{\text{img/s}\times 3600}{\text{\$/hr}}$ · H100 (80G FP8) · A100 (40/80G TF32/BF16) · **L40S** (48G FP8 — CV inference value king) · 4090 (24G). GPU B (`2.4M img/$`) beats GPU A (`1.8M img/$`) by +33.3%!
* **Amdahl's Law:** Speeding up a 9 ms GPU stage 3× inside a 60 ms pipeline only yields 54 ms (1.11×) if 20 ms CPU preprocess + 14 ms NMS dominate! Check queue/CPU/PCIe for `p50=8ms, p99=190ms`.
* **Boundaries:** **DLAC** (CV/CUDA/TRT/Triton/scale) · **NLPL/GALE** (LLMs/RAG/PEFT) · **EATM** (TinyML MCUs).

---

## CO2 · Inference Optimisation (15M)
* **Cost Equation:** Balance **Latency · Throughput · GPU Memory · Power**.
* **Precision:** FP32 (`4B`, 1×, 7B=28G) → FP16/BF16 (`2B`, 2×, 14G) → INT8 (`1B`, 4×, 7G) → INT4 (`0.5B`, 8×, 3.5G). Affine: $q=\text{clamp}(\text{round}(x/S)+Z)$, $\hat{x}=S(q-Z)$ (`x=0.5` on `[-1,1]` UINT8 → `Z=round(127.5)=128, q=192, x_hat=0.502`). **Per-channel** beats **per-tensor** (isolates outlier filters).
* **PTQ vs QAT:** **Dynamic PTQ** (on-the-fly activations, FC/RNN) vs **Static PTQ** (calibration set & cache, CNN INT8). If PTQ misses accuracy (`95%→90% < 94%`), use **QAT** (fake-quantize + **STE** passes grad $\approx 1$ through `round()`).
* **Pruning & Distillation:** **Structured** (drop filters/heads → immediate GPU speedup) vs **Unstructured** (needs **2:4 sparse Tensor Cores**). **Distillation:** CE + $T^2\cdot\text{KL}$ soft teacher labels.
* **5 Official Compression Recipes:** Mobile → Quant+Distill · Autonomous Vehicle → Structured Pruning+Quant+FT · Medical → Mild Struct Prune+Distill · IoT Agri → Distill+INT8 · LLM → Quant.
* **TensorRT & Triton:** `PyTorch → ONNX (parity check!) → TensorRT` (`trtexec`): **4 Pillars** = Layer Fusion (`Conv+BN+ReLU` → 1 kernel), Precision Opt, Kernel Auto-Selection, Memory Opt.
  * **Batching:** **Static** · **Triton Dynamic** (auto-enabled for TRT when `max_batch_size>1` & no scheduler set; `max_queue_delay_microseconds` = upper bound; skip `preferred_batch_size` unless multi-profile TRT!) · **vLLM Continuous** (iteration-level).

---

## CO3 · Training Deep Networks (15M)
* **Autograd & Contexts:** Dynamic DAG (`grad_fn`), gradients **accumulate (`+=`)** → `zero_grad(set_to_none=True)`. `detach()` severs graph; `no_grad()` saves VRAM; `inference_mode()` fastest for serving; custom ops = `torch.autograd.Function`.
* **Optimizers & LR:** **SGD+Mom** (1 state, CNNs) · **AdamW** (2 states, **decoupled weight decay**) · **Lion** (1 state, sign-based, half AdamW VRAM). LR: **Warmup → Cosine** or **One-Cycle**.
* **AMP & Clipping Order:** FP16 (5-bit exp → needs **`GradScaler`** + FP32 master weights) vs BF16 (8-bit exp → no scaling). **Exact Order:** `autocast` fwd → `loss/accum` → `scaler.scale(loss).backward()` (outside autocast) → **`scaler.unscale_(opt)` ONCE BEFORE `clip_grad_norm_`** → `scaler.step(opt)` → `scaler.update()` → `zero_grad()`.
* **Effective Batch:** $\text{micro} \times \text{accum} \times N_{\text{GPUs}}$.
* **DDP vs DP & Checkpointing:** **DP** = 1 proc (GIL + GPU-0 bottleneck, replicates model every pass). **DDP** = 1 proc/GPU (`torchrun`), overlapped NCCL **All-Reduce** (`gradient_as_bucket_view=True` saves full gradient-size peak VRAM!). Checkpoints: `model + opt + sched + scaler + step + RNG` (**full** vs **sharded**).
