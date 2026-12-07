# Generative AI and AI Platform Engineering (`25CS2207E`) — Mid-Semester Master Study Guide

> **Standalone Study Guarantee:** Self-contained exam preparation guide covering **100% of Modules I–III (CO1–CO3)** for the **Mon, Dec 14, 2026 Mid-Term Examination** (90 minutes · 45 marks · 15 marks per CO · 12% weightage). Verified against course textbooks (*AI Engineering* by Chip Huyen, *Hands-On LLMs* by Alammar & Grootendorst, *Build a Large Language Model From Scratch* by Raschka, *LLM Engineer's Handbook* by Iusztin & Labonne), KLEF SLM Weeks 1–6, Hugging Face `transformers`, Chroma HNSW docs, and MongoDB Vector Search docs.

---

# CO1 · Module I: Generative AI and Tokenization (15 Marks · BTL 1–3)

## 1. Concept Foundation & The AI Hierarchy

Modern AI Platform Engineering treats a **foundation model as a software dependency**—wrapped in tokenization budgets, logging, retries, retrieval, evaluation, and security.

```text
Artificial Intelligence (AI) — Any system exhibiting intelligent behavior
 └── Machine Learning (ML) — Learns statistical patterns from data
      └── Deep Learning (DL) — Multi-layer neural networks learning representations
           ├── Natural Language Processing (NLP) — Understanding & generating language
           └── Generative AI (GenAI) — Models data distributions to create novel outputs
                └── Foundation Models / LLMs — Pretrained general-purpose models across tasks/modalities
```

### Generative vs. Discriminative Tasks

| Dimension | Discriminative AI | Generative AI |
| :--- | :--- | :--- |
| **Core Objective** | Learn decision boundary between labels: $P(y \mid x)$ | Learn underlying data distribution: $P(x)$ or $P(x_t \mid x_{<t})$ |
| **Output Space** | Fixed class label or continuous scalar | Open-ended sequence (text, code, image, audio, video) |
| **Determinism** | Deterministic for fixed weights & input | Probabilistic (samples from next-token distribution) |
| **Example (AI Tutor)** | Route query into 1 of 4 DSA topics (fast, cheap, trivial to test) | Explain recursion step-by-step with a custom Python example |

> **Exam Pitfall:** Never argue *"use an LLM for everything because it's smarter."* Using a generative LLM for fixed 4-way classification is slower, costlier, and harder to evaluate than a lightweight discriminative classifier.

## 2. Modalities, Foundation Models & Next-Token Prediction

* **Foundation Models:** Large models pretrained via self-supervision on broad data that adapt to many downstream tasks without training separate task-specific models from scratch.
* **Modalities:** Text, code, image, audio, video. *Crucial distinction:* Multimodal embedding models like **CLIP** are **not** generative—they align images and text in a shared embedding space and serve as encoders inside multimodal generative models (LLaVA, Flamingo, Gemini, GPT-4o).
* **Autoregressive Next-Token Prediction:**
  1. Given context $x_1, \dots, x_t$, the model outputs raw unnormalized scores (**logits**) $\mathbf{z} \in \mathbb{R}^{|V|}$ across vocabulary $V$.
  2. **Softmax** converts logits to probabilities:
     $$P(x_{t+1} = i \mid x_{\le t}) = \frac{e^{z_i}}{\sum_{j=1}^{|V|} e^{z_j}}$$
  3. One token is selected, appended to the prompt, and the model runs again until `<EOS>` or `max_tokens`.
  * **Why Output Tokens Cost 3×–5× More Than Input Tokens:** Input tokens are processed in parallel during a single **prefill** pass; generating $M$ output tokens requires $M$ sequential **decode** forward passes.

## 3. Models as Software Dependencies (`v0.1` Architecture)

| Model Type | Access & Ops | Weights / Data Visibility | Key Trade-offs |
| :--- | :--- | :--- | :--- |
| **Closed API** *(GPT, Claude, Gemini)* | HTTPS + API key; zero GPU ops | Weights & training data private | Fast start, pay-per-token, vendor lock-in, external data governance (e.g., DPDP) |
| **Open-Weight** *(Llama, Qwen, Gemma, Mistral)* | Self-hosted (Ollama, vLLM) | Weights downloadable; training data usually private | Full data control, predictable GPU cost, customisable; requires GPU ops & license checks |
| **Fully Open** *(OLMo, Pythia)* | Self-hosted | Weights, code, **and** training data public | Maximum auditability & reproducibility |

* **Hybrid Routing Pattern:** Send routine or privacy-sensitive queries to a local open-weight model and hard queries to a hosted frontier API behind one common interface.
* **Why Models Are Unreliable Dependencies:**
  1. **Hallucinations** (fluent output unsupported by facts) — **Two Textbook Hypotheses (Chip Huyen Ch. 2):**
     * *Self-Delusion / Snowballing:* The model cannot separate user-supplied facts from its own previously generated tokens; one early mistake feeds back into context and compounds.
     * *SFT Knowledge Mismatch:* Human annotators write training answers using facts absent from the base model's pretraining, teaching the model to bluff fluently.
     * *Mitigations:* RAG grounding (Module III), explicit abstention instructions, concise output limits, RL penalties for fabrication.
  2. **Knowledge Cutoffs:** Zero awareness of post-training facts or private course material.
  3. **Rate Limits (`RPM`, `TPM`) & Transient Failures:** Providers throttle on Requests/Minute and Tokens/Minute (`HTTP 429`) and suffer outages (`HTTP 5xx`).

### Provider-Agnostic Client & Golden Question Set (`v0.1`)

```python
from typing import Protocol
from dataclasses import dataclass
import hashlib, random, time

@dataclass
class LLMResult:
    text: str
    provider: str
    model: str
    input_tokens: int
    output_tokens: int
    latency_ms: float
    cost_usd: float

class LLMProvider(Protocol):
    def complete(self, messages: list[dict], *, model: str, max_tokens: int, temperature: float) -> LLMResult: ...

def hash_prompt_for_log(prompt: str) -> str:
    # Correlate traces in MongoDB without storing raw learner PII
    return hashlib.sha256(prompt.encode("utf-8")).hexdigest()[:10]

def backoff_with_jitter(attempt: int, base: float = 0.25) -> float:
    # Retry ONLY timeouts, HTTP 429, and HTTP 5xx; fail fast on 400/401/403
    return base * (2 ** attempt) + random.uniform(0, 0.1)
```

* **Error Policy:** Retry **timeouts, HTTP `429`, HTTP `5xx`** using **exponential backoff + jitter** (prevents thundering-herd retries). Fail fast immediately on **`400` / `401` / `403` / context-length exceeded**.
* **Golden Question Set (`eval/golden_set.json`):** A fixed, versioned benchmark of representative questions (with expected facts and source references) established in `v0.1` and re-run after every release (`v0.1 → v1.0`) so quality, latency, and cost improvements are backed by evidence.

## 4. Tokenization Algorithms & Indian-Language Mechanics

Models process integer **token IDs** from a fixed **vocabulary** ($|V| \approx 30\text{k}–200\text{k}$). Subword tokenization keeps frequent words whole and splits rare words into reusable units (`annoyingly` → `["annoy", "ing", "ly"]`).

| Algorithm | Build Direction & Merge Criterion | Space / Subword Marker | `<unk>` Handling | Representative Models |
| :--- | :--- | :--- | :--- | :--- |
| **BPE / Byte-Level BPE** | **Bottom-up:** starts from characters (or **256 raw bytes**); merges the **most frequent** adjacent pair | `Ġ` represents leading space (GPT-2); regex prevents cross-word merges | **Byte-Level BPE never emits `<unk>`** (falls back to 256 raw UTF-8 bytes) | GPT-2 ($|V|=50,257$: 256 bytes + 50k merges + `<\|endoftext\|>`), GPT-4o, Llama, Qwen, Gemma |
| **WordPiece** | **Bottom-up:** merges pair $(a,b)$ maximizing likelihood score $\frac{\text{freq}(ab)}{\text{freq}(a)\cdot\text{freq}(b)}$ | Continuation subwords prefixed with **`##`** (`["play", "##ing"]`) | Maps unknown chars to `[UNK]` | BERT, DistilBERT, mBERT, Electra |
| **SentencePiece** *(Unigram or BPE)* | **Language-agnostic raw stream** (no whitespace pre-split for Japanese/Chinese). **Unigram** is **top-down**: prunes bottom 10–20% subwords causing smallest loss increase | Explicit space marker **`▁`** (U+2581) | Probabilistic Viterbi split; supports byte fallback | T5, mT5, Flan-T5, XLNet, Pegasus |

### Why Telugu & Hindi Cost More Tokens Than English
1. **UTF-8 Byte Inflation:** ASCII English = **1 byte/char**; Telugu and Devanagari (Hindi) = **3 bytes/char** in UTF-8.
2. **Pretraining Corpus Skew:** English words/subwords appear orders of magnitude more often, so BPE learns long whole-word merges for English while Indic words fragment into many short byte/subword pieces.
3. **Language Multiplier:**
   $$\text{Multiplier}_{\text{lang}} = \frac{\text{Tokens}(\text{lang})}{\text{Tokens}(\text{English})}$$
   * **Course GPT-4o Benchmarks:** **Telugu = $1.83\times$**, **Hindi = $1.58\times$** English.
   * **Triple Engineering Penalty:** A $1.83\times$ multiplier increases **API cost by +83%**, consumes **context window 83% faster**, and increases **output generation latency by ~83%**.

## 5. Token Economics & Worked Numericals

$$\text{Input Tokens (System + Retrieved Context + User)} + \text{Output Tokens} \le \text{Context Window}$$
$$\text{Cost}_{\text{call}} = \frac{T_{\text{in}}}{10^6} P_{\text{in}} + \frac{T_{\text{out}}}{10^6} P_{\text{out}}, \qquad \text{Peak TPM} = \text{Peak RPM} \times (T_{\text{in}} + T_{\text{out}})$$

Always pass `max_tokens` on every API call to cap cost, bound latency, and mitigate **OWASP LLM10 (Unbounded Consumption)**.

### Worked Numerical 1.1 — Multilingual Cost & Rate-Limit Budget
*Problem:* 1,000 students make 40 calls/month (500 English at $1.0\times$, 500 Telugu at $1.83\times$). English averages 800 input + 200 output tokens. Pricing: $2.50 / 1M input, $10.00 / 1M output. Check if a 100,000 TPM limit handles 60 Peak RPM in Telugu.
* **English per call:** $\frac{800}{10^6}(2.50) + \frac{200}{10^6}(10.00) = \$0.0020 + \$0.0020 = \$0.0040$. Monthly (20,000 calls) = **$\$80.00$**.
* **Telugu per call:** $T_{\text{in}} = 800 \times 1.83 = 1,464$, $T_{\text{out}} = 200 \times 1.83 = 366 \implies \$0.0040 \times 1.83 = \$0.00732$. Monthly (20,000 calls) = **$\$146.40$**.
* **Total Monthly Cost:** $\$80.00 + \$146.40 = \mathbf{\$226.40}$ (vs $\$160.00$ if Telugu fertility were ignored — a 41.5% overrun).
* **Peak TPM Check:** $60 \times (1,464 + 366) = 60 \times 1,830 = \mathbf{109,800\text{ TPM}} > 100,000\text{ TPM}$ → triggers `HTTP 429`. Fix: raise TPM tier, tighten `max_tokens`, or offload routine queries to local Ollama.

### Worked Numerical 1.2 — Hindi Batch Cost
*Problem:* 1,200 input + 300 output English tokens; pricing $1.00/1M input, $4.00/1M output; Hindi multiplier $1.58\times$. Cost for 10,000 Hindi calls?
* **English per call:** $\frac{1200}{10^6}(1.00) + \frac{300}{10^6}(4.00) = \$0.0012 + \$0.0012 = \$0.0024$.
* **Hindi per call:** $\$0.0024 \times 1.58 = \$0.003792$.
* **10,000 Hindi calls:** $10,000 \times \$0.003792 = \mathbf{\$37.92}$.

## 6. CO1 Memory Anchors & Solved Question Bank

* **Memory Anchor (`B-W-S`):** **B**yte-BPE = `Ġ` + 256 bytes (0 `<unk>`); **W**ordPiece = `##` + likelihood ratio; **S**entencePiece = `▁` + raw stream (Unigram top-down).
* **Q1 (5M — BTL 2): Why do hallucinations occur in LLMs, and why can't fluent prose prove factual truth?**
  * *Marking points:* Autoregressive LLMs predict statistically probable next tokens rather than querying a fact database; cite both Chip Huyen hypotheses (self-delusion/snowballing where generated errors feed back into context + SFT knowledge mismatch encouraging bluffing); state mitigations (RAG grounding, abstention, conciseness).
* **Q2 (5M — BTL 3): Design a resilient provider-agnostic LLM client for a college AI tutor.**
  * *Marking points:* Define `LLMProvider` Protocol/Adapter hiding OpenAI & Ollama SDKs; classify retryable (`429`, `5xx`, timeouts → exponential backoff + jitter) vs non-retryable (`400`, `401`, `403` → fail fast); log tokens/latency/cost to MongoDB with hashed prompt ID (`sha256[:10]`); enforce `max_tokens` against OWASP LLM10; validate releases against a fixed Golden Question Set.

---

# CO2 · Module II: Foundations of Generative Models (15 Marks · BTL 1–4)

## 1. Autoregressive Pipeline, Embeddings & Positional Information

```text
Token IDs [t_1, ..., t_T]
   ├──► Token Embedding Matrix E (|V| × d_model)    ──┐
   └──► Positional Signal P (T × d_model)           ──┴──► (+) ──► X (B × T × d_model)
                                                                       │
                                                          [ N × Transformer Blocks ]
                                                                       │
                                                       Unembedding Head W_out (d_model × |V|)
                                                                       │
                                                       Logits z (|V|) ──► Decoding ──► Next Token
```

* **Why Positional Information is Essential:** Self-attention is permutation-equivariant (order-blind). Adding positional signals (sinusoidal, learned absolute, or **RoPE** rotary embeddings) ensures `"stack pops item"` $\neq$ `"item pops stack"`.
* **Prefill vs. Decode:**
  * **Prefill:** Processes all prompt tokens in parallel, populating the **KV Cache** (all $K, V$ vectors for prompt positions) → compute-bound.
  * **Decode:** Generates 1 token per step using cached $K, V$ + new token $q_t$ → memory-bandwidth bound.

## 2. Attention Mechanisms: Q, K, V, Scaling, Causal Mask & Multi-Head Attention

Given token representations $X \in \mathbb{R}^{T \times d_{\text{model}}}$, project into $Q = XW_Q$ (*what I'm looking for*), $K = XW_K$ (*what I advertise*), $V = XW_V$ (*content I deliver*):

$$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}} + M\right)V$$

1. **Mathematical Reason for $\frac{1}{\sqrt{d_k}}$:** If $q_i, k_i \sim \mathcal{N}(0, 1)$ independently, $\text{Var}(q \cdot k) = d_k$. Dividing by $\sqrt{d_k}$ restores unit variance ($\text{Var} = 1$). Without it, large $d_k$ produces huge dot products that push softmax into saturation (one probability $\to 1$, others $\to 0$), causing **vanishing gradients**.
2. **Causal Mask ($M$):** Sets upper-triangular future entries ($j > i$) to $-\infty$ (`-1e9`) before softmax so $e^{-\infty} = 0$. This single mask distinguishes a **decoder** from an **encoder**.
3. **Attention Entropy:** $H(w) = -\sum_{j=1}^{T} w_j \log w_j$. Low entropy ($H \to 0$) = focused on 1 token; high entropy = diffused across many tokens.
4. **Multi-Head Attention (MHA):** Splits $d_{\text{model}}$ into $h$ parallel heads of dimension $d_k = d_{\text{model}} / h$, allowing simultaneous attention to syntax, coreference, and long-range dependencies:
   $$\text{MultiHead}(Q, K, V) = \text{Concat}(\text{head}_1, \dots, \text{head}_h)\,W_O$$

### Worked Numerical 2.1 — MHA Tensor Shapes & Complexity
*Given:* Batch $B=2$, sequence length $T=20$, $d_{\text{model}}=512$, heads $h=8$.
* Per-head dimension: $d_k = d_v = 512 / 8 = \mathbf{64}$.
* Input $X$: $(2, 20, 512) \xrightarrow{W_Q, W_K, W_V \in \mathbb{R}^{512 \times 512}} Q, K, V: (2, 20, 512)$.
* Split into heads: $(2, 8, 20, 64)$.
* Attention scores $\frac{QK^T}{\sqrt{64}}$: $(2, 8, 20, 64) \times (2, 8, 64, 20) \to \mathbf{(2, 8, 20, 20)}$ — scales **$O(T^2)$** in sequence length $T$!
* Weighted values: $(2, 8, 20, 20) \times (2, 8, 20, 64) \to (2, 8, 20, 64)$.
* Concat & output projection $W_O \in \mathbb{R}^{512 \times 512}$: **$(2, 20, 512)$** (exact shape preserved).

```python
import numpy as np

def scaled_dot_product_attention(Q, K, V, causal=True):
    d_k = Q.shape[-1]
    scores = (Q @ K.T) / np.sqrt(d_k)
    if causal:
        mask = np.triu(np.ones_like(scores), k=1) == 1
        scores = np.where(mask, -1e9, scores)
    scores = scores - np.max(scores, axis=-1, keepdims=True)  # shift-invariant stability
    weights = np.exp(scores) / np.sum(np.exp(scores), axis=-1, keepdims=True)
    return weights @ V, weights
```

## 3. Transformer Block & The Three Model Families

```text
x (B×T×d) ──┬──► LayerNorm ──► Multi-Head Attention (global mixing) ──► (+) ──┬──► LayerNorm ──► FFN/MLP (position-wise) ──► (+) ──► out (B×T×d)
            └─────────────────────── Residual 1 ─────────────────────────┘    └─────────────── Residual 2 ───────────────────┘
```

* **Attention** mixes information *globally across positions*; **FFN/MLP** transforms each token *independently* (stores pattern/factual capacity). **Residuals** preserve gradient highways across deep stacks; **LayerNorm** normalizes across $d_{\text{model}}$ per token (modern LLMs use **Pre-Norm** for training stability).

| Feature | Encoder-Only (**BERT**) | Decoder-Only (**GPT**, Llama) | Encoder–Decoder (**T5**, Flan-T5) |
| :--- | :--- | :--- | :--- |
| **Attention Mask** | Bidirectional (sees full input) | Causal / lower-triangular (past only) | Bidirectional encoder + causal decoder + **cross-attention** ($Q_{\text{dec}}, K_{\text{enc}}, V_{\text{enc}}$) |
| **Pre-training Task** | Masked LM (MLM — fill `[MASK]`) | Causal LM (CLM — next token) | Span corruption / seq2seq denoising |
| **Best Use Case** | RAG embeddings, classification, NER, reranking | Open-ended text/code generation, chat, agents | Translation, summarization, structured rewriting |

## 4. Decoding Strategies: Temperature, Top-$k$ & Top-$p$

**Exact Hugging Face `GenerationMixin._get_logits_processor` Pipeline (Verified via Context7):**
1. Custom `logits_processor` runs first.
2. Sampling warpers run **only when `do_sample=True`**, in strict order:
   `TemperatureLogitsWarper` ($\mathbf{z}' = (\mathbf{z} - \max\mathbf{z})/T$) → `TopHLogitsWarper` → `TopKLogitsWarper` (disabled at `top_k=0`) → `TopPLogitsWarper` (disabled at `top_p=1.0`).
3. Passing `temperature=0.0` with `do_sample=True` raises a `ValueError`; use `do_sample=False` for greedy decoding.

* **Temperature ($T$):** $T < 1$ sharpens peaks (factual/conservative); $T = 1$ unchanged; $T > 1$ flattens distribution (creative/hallucination-prone).
* **Top-$k$ vs. Top-$p$ (Nucleus):** Fixed top-$k$ fails both extremes—when the model is 99% certain of 1 token, $k=50$ admits 49 junk tokens; when 80 tokens are equally valid, $k=10$ prunes valid options. **Top-$p$** adapts dynamically to distribution entropy.

### Worked Numerical 2.2 — Temperature + Top-$p$ Reshaping
Logits: `A: 4.0`, `B: 3.0`, `C: 2.0`, `D: 0.0`.
* **$T = 1.0$:** Shifted logits $[0, -1, -2, -4] \implies e^{z'} = [1.000, 0.368, 0.135, 0.018]$, Sum $= 1.521$.
  $P = [65.7\%, 24.2\%, 8.9\%, 1.2\%]$. With `top_p = 0.90`: $0.657 + 0.242 = 0.899 < 0.90 \implies$ must include $C$ ($0.988 \ge 0.90$) → nucleus is **$\{A, B, C\}$**.
* **$T = 0.5$:** Shifted scaled logits $[0, -2, -4, -8] \implies e^{z'} = [1.000, 0.135, 0.018, 0.0003]$, Sum $= 1.153$.
  $P = [86.7\%, 11.7\%, 1.6\%, 0.03\%]$. With `top_p = 0.90`: $0.867 + 0.117 = 0.984 \ge 0.90 \implies$ nucleus shrinks to **$\{A, B\}$**.

> **Exam Myth Buster:** Setting `temperature = 0` does **not** eliminate hallucinations (the most probable token can still be wrong), nor does it guarantee bitwise determinism on hosted APIs (floating-point batching nondeterminism).

## 5. Scaling, Lifecycle, Alignment, Failure Taxonomy & `ADR-001` (`v0.2`)

* **Chinchilla Scaling Law (DeepMind 2022):** Training-compute optimal ratio is **$D \approx 20 \times N$** (tokens $\approx 20\times$ parameters; e.g., 70B on 1.4T tokens beat 280B on 300B). **Inference-Optimal Shift (Llama):** Production teams deliberately **over-train smaller models** well past $20N$ tokens to minimize serving latency and GPU cost.
* **Three-Stage Training Lifecycle:**
  1. **Pre-training:** Self-supervised next-token prediction on trillions of tokens → fluent base model.
  2. **Supervised Fine-Tuning (SFT):** Curated `(instruction, response)` pairs → conversational assistant.
  3. **Preference Alignment:** **RLHF/PPO** (separate reward model + online RL; high ceiling, complex/unstable), **DPO** (closed-form direct loss on `(chosen, rejected)` pairs; no reward model, lower VRAM, stable), **RLAIF** (AI judge feedback).
* **Failure Taxonomy & `ADR-001` (`v0.2`):** Sweep `(temperature, top_k, top_p)` across the Golden Set, count failures (*Factual Hallucination*, *Repetition Loop*, *Format Violation*, *Truncation*, *Off-Topic Drift*), and document measured defaults (e.g., `temperature=0.2, top_p=0.9, max_tokens=400`, user overrides clamped) in `docs/ADR-001.md` with Context → Options Tested → Decision → Consequences & Revisit Triggers.

## 6. CO2 Memory Anchors & Solved Question Bank

* **Memory Anchors:** **B**ERT = **B**idirectional, **G**PT = **G**enerate (causal), **T**5 = **T**ranslate (enc–dec). Chinchilla = **$20\times$**.
* **Q1 (5M — BTL 2): Explain why scaled dot-product attention divides by $\sqrt{d_k}$ and how the causal mask changes an encoder into a decoder.**
  * *Marking points:* Variance of $q\cdot k$ grows linearly as $d_k$; unscaled dot products saturate softmax causing vanishing gradients; causal mask sets upper triangle ($j > i$) to $-\infty$ before softmax so future attention weights become $0$, preventing information leakage during autoregressive training/decoding.
* **Q2 (10M — BTL 4 Case Study): Your AI tutor generates fluent but fabricated time complexities at `T=1.1, top_k=100` and gets stuck repeating phrases at greedy `T→0` on a small local model. Diagnose both failures and draft an evidence-backed `ADR-001`.**
  * *Marking points:* High $T$/high $k$ flattens tail logits → Factual Hallucination / Drift; greedy decoding on small models triggers Repetition Loops; propose grid sweep (`T ∈ {0.1, 0.2, 0.4, 0.7}`, `top_p ∈ {0.85, 0.9, 0.95}`) on Golden Set, log taxonomy counts, lock conservative factual default (`T=0.2, top_p=0.9, max_tokens=400`), clamp user overrides, and set revisit trigger for `v0.3` RAG.

---

# CO3 · Module III: Embeddings, Vector Stores & The RAG Pattern (15 Marks · BTL 2–6)

## 1. Dense Semantic Embeddings vs. Sparse Lexical Representations

| Dimension | Sparse Lexical (**TF-IDF / BM25**) | Dense Semantic (**Sentence-Transformers**) |
| :--- | :--- | :--- |
| **Vector Structure** | High-dim ($|V| \sim 10^5$), >99% zeros (bag-of-words counts) | Low-dim ($384–1536$ floats), almost all entries non-zero |
| **Similarity Basis** | Exact keyword overlap weighted by IDF & doc length (BM25) | Semantic proximity in vector space (cosine / dot / L2) |
| **Strength** | Exact acronyms, error codes, course IDs (`25CS2207E`), rare terms | Paraphrases, synonyms, conceptual queries, cross-lingual |
| **Failure Mode** | **Lexical mismatch / false keyword hit** | Misses exact identifiers/acronyms not seen during training |
| **Course Example** | Query *"why can binary search overflow"* ranks **Stacks** #1 because of exact token `"overflow"` in `"stack overflow"`! | Correctly ranks **Binary Search** (`(low + high) / 2` integer overflow) #1 by semantic meaning |

* **BM25 Formula Awareness:** Improves TF-IDF with **term-frequency saturation** ($k_1$, diminishing returns for repeating a word 50 times) and **document-length normalization** ($b$).
* **Sentence-Transformers in Practice:** Encoder-only Transformers (e.g., `all-MiniLM-L6-v2` = 384-dim, `all-mpnet-base-v2` = 768-dim) trained via contrastive learning so semantically similar sentences have cosine similarity near $1.0$:
  $$\cos(\mathbf{u}, \mathbf{v}) = \frac{\mathbf{u} \cdot \mathbf{v}}{\|\mathbf{u}\|\,\|\mathbf{v}\|}$$
* **Hybrid Retrieval + RRF:** Production RAG fuses sparse BM25 + dense embeddings (e.g., via **Reciprocal Rank Fusion**, $\text{RRF}(d) = \sum_r \frac{1}{60 + \text{rank}_r(d)}$) to capture both exact keywords and semantic meaning.

## 2. Document Ingestion Pipeline & Measured Chunking

```text
Raw Course Files (PDF/MD/HTML)
  ──► 1. Extract & Clean (strip boilerplate, normalize UTF-8/whitespace, deduplicate)
  ──► 2. Attach Metadata (doc_id, source_url, module, section, language, licence, content_sha)
  ──► 3. Chunk with Overlap (sliding window / recursive headers; e.g., 300–500 tokens, 10–20% overlap)
  ──► 4. Dual Write (Idempotent):
          ├──► MongoDB (System of Record: full docs, chunks, metadata, version hashes)
          └──► Chroma  (Vector Store: dense embeddings + chunk_id + filterable metadata)
```

* **Why Overlap Matters:** Prevents answers or definitions sitting at a chunk boundary from being sliced in half; the overlapping window preserves sentence continuity across adjacent chunks.
* **Chunk-Size Trade-off (Chosen by Measurement, Not Guessing):**
  * **Too small** (e.g., 50 tokens): high precision on single phrases, loses surrounding context/definitions, explodes index size.
  * **Too large** (e.g., 2,000 tokens): embedding vector becomes diluted ("averages" too many topics), wastes context tokens, triggers *Lost-in-the-Middle*.
  * **Small-to-Big Pattern:** Embed small, crisp chunks for high-accuracy retrieval, but store/pass the surrounding parent window from MongoDB into the LLM prompt.

## 3. Two Stores, Two Jobs & ANN Vector Indexing (HNSW vs. IVF)

* **Why Two Stores?**
  * **MongoDB (System of Record):** Stores authoritative source documents, learner profiles, evaluations, audit logs, and content hashes for **idempotent re-ingestion** (re-running ingestion updates changed docs without duplicating vectors).
  * **Chroma (Vector Store):** Specialized ANN index storing embeddings, `chunk_id` pointers back to MongoDB, and metadata filters.
  * **Production Alternatives (Awareness):**
    * **MongoDB Atlas Vector Search:** Unifies operational docs + vector indexes (up to 8,192 dims) via `$vectorSearch` aggregation pipelines (ANN & ENN + hybrid search) without sync drift.
    * **`pgvector` (PostgreSQL):** Stores vectors directly in Postgres columns with **HNSW** or **IVFFlat** indexes—ideal when relational ACID joins and small/medium scale matter.

### Approximate Nearest Neighbor (ANN): HNSW vs. IVF

Exact Nearest Neighbor (ENN) scans all $N$ vectors in $O(N \cdot d)$ — too slow at scale. ANN indexes trade tiny recall loss for orders-of-magnitude latency reduction:

| Index Type | Core Data Structure | Key Tuning Parameters | Recall–Latency Trade-off | Memory & Build Cost |
| :--- | :--- | :--- | :--- | :--- |
| **HNSW** *(Hierarchical Navigable Small World — Chroma default)* | Multi-layer proximity graph (like a 2D skip list: coarse top layers for fast long jumps, dense bottom layer for fine search) | `space` (`cosine`/`l2`/`ip`), `M` / `max_neighbors` (default 16), `ef_construction` (default 100), `ef_search` (default 100) | Higher `ef_search` → higher recall, higher query latency (Chroma benchmark: `ef_search=10` = 5.3 ms misses exact match; `ef_search=100` = 7.5 ms gets exact match) | High RAM (stores full vectors + graph edges); slower build, **fastest high-recall queries** |
| **IVF** *(Inverted File Index — FAISS)* | K-means partitions vectors into `n_lists` Voronoi clusters; query compares against centroids and scans only nearest `nprobe` clusters | `n_lists` (number of clusters), `nprobe` (clusters scanned at query time) | Higher `nprobe` → higher recall, linearly more vectors scanned (course build: `nprobe=1` scanned 3.4% of vectors at 0.974 recall on synthetic clusters; real embeddings need higher `nprobe`) | Lower RAM than HNSW (especially paired with **Product Quantization (PQ)**); requires centroid training |

```python
import chromadb

client = chromadb.PersistentClient(path="./chroma_db")
collection = client.get_or_create_collection(
    name="course_notes_v03",
    configuration={
        "hnsw": {
            "space": "cosine",          # Preferred for normalized text embeddings
            "ef_construction": 200,     # Higher build-time graph quality
            "ef_search": 100,           # Query-time recall vs latency knob
            "max_neighbors": 16         # Graph degree M
        }
    }
)
```

## 4. End-to-End RAG Pipeline, Citations, Refusal & Failure Cases

```text
User Query q
  ──► 1. Embed q (same model used at ingestion!) + optional BM25 lexical search
  ──► 2. Retrieve Top-k chunks from Chroma (apply metadata filters, e.g. course="25CS2207E")
  ──► 3. Evidence Gate (Refusal Check):
          IF top similarity < threshold (e.g., cos_sim < 0.35) OR 0 relevant chunks:
              RETURN safe refusal ("I cannot answer this from the approved course sources.")
  ──► 4. Context Construction: assemble numbered chunks [S1], [S2]... within token budget
  ──► 5. Grounded Generation: system prompt enforces "Answer ONLY from context; cite [S#]"
  ──► 6. Output + Citations + Trace Log (retrieved IDs, scores, latency, cost)
```

### Five Classic RAG Failure Modes (Exam Favorite)
1. **Retrieval Miss:** Correct passage never reaches top-$k$ (bad chunk size, wrong embedding model, lexical/semantic gap, too-low `ef_search`/`nprobe`). *Fix:* Tune chunking, use hybrid BM25 + dense, raise $k$.
2. **Lost-in-the-Middle / Context Overflow:** Relevant chunk is retrieved at rank 7 of 10 and ignored by the LLM, or truncated by context limits. *Fix:* Rerank top candidates, keep $k$ focused (e.g., $k=3–5$).
3. **Unfaithful / Ungrounded Generation:** Correct chunk is in context, yet the LLM hallucinates from parametric memory or cites the wrong chunk. *Fix:* Low temperature (`ADR-001`), strict citation prompt, faithfulness evaluation.
4. **Missing Refusal (Over-Answering):** Question is outside the corpus (e.g., *"Who won IPL 2026?"*), retriever still returns top-$k$ "least-bad" chunks, and the LLM invents an answer instead of refusing. *Fix:* Enforce similarity/distance threshold + explicit abstention rule + out-of-scope test cases in Golden Set.
5. **Dual-Store Sync Drift:** Document updated/deleted in MongoDB without re-indexing or deleting stale chunks in Chroma. *Fix:* Idempotent ingestion keyed by `doc_id` + `content_sha`.

## 5. Retrieval Evaluation: Hit Rate@$k$, MRR & NDCG (Measured on Its Own!)

**Core Principle:** Always evaluate the **retriever independently of the LLM**. If the retriever fails to fetch the right chunk, no prompt engineering can save generation.

1. **Hit Rate@$k$:** Fraction of test queries where at least one relevant chunk appears in the top-$k$ retrieved results (binary — ignores rank position inside top-$k$):
   $$\text{Hit Rate}@k = \frac{1}{|Q|} \sum_{q=1}^{|Q|} \mathbb{I}(\text{relevant chunk in top-}k \text{ for } q)$$
2. **Mean Reciprocal Rank (MRR):** Rewards placing the **first** relevant chunk as high as possible:
   $$\text{MRR} = \frac{1}{|Q|} \sum_{q=1}^{|Q|} \text{RR}_q, \qquad \text{RR}_q = \begin{cases} \frac{1}{\text{rank}_q} & \text{if found in top-}k \\ 0 & \text{otherwise} \end{cases}$$
3. **NDCG@$k$ (Normalized Discounted Cumulative Gain):** Handles **multiple relevant chunks** and **graded relevance** ($\text{rel}_i \in \{0, 1, 2, 3\}$), discounting lower ranks logarithmically:
   $$\text{DCG}@k = \sum_{i=1}^{k} \frac{2^{\text{rel}_i} - 1}{\log_2(i + 1)}, \qquad \text{NDCG}@k = \frac{\text{DCG}@k}{\text{IDCG}@k}$$
   where $\text{IDCG}@k$ is the ideal DCG obtained by sorting the same relevance scores in descending order.

### Worked Numerical 3.1 — Hit Rate@3, MRR & NDCG@3 by Hand
*Given:* A retriever evaluates **4 golden queries** at $k = 3$:
* **Q1:** Relevant chunk retrieved at **rank 1** (`[1, 0, 0]`)
* **Q2:** Relevant chunk retrieved at **rank 3** (`[0, 0, 1]`)
* **Q3:** **No** relevant chunk in top-3 (`[0, 0, 0]`)
* **Q4:** Relevant chunks at **rank 1 and rank 2** (`[1, 1, 0]`)

1. **Hit Rate@3:** Queries with $\ge 1$ hit = Q1, Q2, Q4 (3 of 4) $\implies \text{Hit Rate}@3 = \frac{3}{4} = \mathbf{0.75\;(75\%)}$.
2. **MRR@3:**
   * $\text{RR}_1 = 1/1 = 1.00$
   * $\text{RR}_2 = 1/3 \approx 0.333$
   * $\text{RR}_3 = 0$
   * $\text{RR}_4 = 1/1 = 1.00$ *(MRR only scores the FIRST relevant hit!)*
   * $\text{MRR} = \frac{1.00 + 0.333 + 0 + 1.00}{4} = \frac{2.333}{4} = \mathbf{0.583}$.
3. **NDCG@3 for a graded query** with retrieved relevance `[2, 0, 1]` (ideal ranking `[2, 1, 0]`):
   * Gains $2^{\text{rel}} - 1$: retrieved `[3, 0, 1]`, ideal `[3, 1, 0]`.
   * Discounts $\log_2(i+1)$: rank 1 = $\log_2 2 = 1.000$, rank 2 = $\log_2 3 \approx 1.585$, rank 3 = $\log_2 4 = 2.000$.
   * $\text{DCG}@3 = \frac{3}{1.000} + \frac{0}{1.585} + \frac{1}{2.000} = 3.000 + 0 + 0.500 = \mathbf{3.500}$.
   * $\text{IDCG}@3 = \frac{3}{1.000} + \frac{1}{1.585} + \frac{0}{2.000} = 3.000 + 0.631 + 0 = \mathbf{3.631}$.
   * $\text{NDCG}@3 = \frac{3.500}{3.631} = \mathbf{0.964}$.

## 6. CO3 Memory Anchors & Solved Question Bank

* **Memory Anchors:**
  * *Two Stores:* **MongoDB = Record** (truth/metadata/audit), **Chroma = Search** (vectors/HNSW).
  * *Metrics Ladder:* **Hit Rate** = *"Did we find it?"*, **MRR** = *"How high was the FIRST hit?"*, **NDCG** = *"How well are ALL graded hits ordered?"*
* **Q1 (5M — BTL 2): Compare HNSW and IVF indexing strategies in terms of structure, tuning knobs, and recall–latency trade-offs.**
  * *Marking points:* HNSW = multi-layer small-world graph (`M`, `ef_construction`, `ef_search`; high RAM, fastest high-recall queries); IVF = K-means Voronoi clusters (`n_lists`, `nprobe`; lower RAM, scans `nprobe` clusters); increasing `ef_search` or `nprobe` raises recall at the cost of higher query latency.
* **Q2 (10M — BTL 6 Design): Architect a cited RAG service (`v0.3`) over KLH course material using MongoDB and Chroma that guarantees idempotent ingestion, measures retrieval independently, and refuses unsupported questions.**
  * *Marking points:* (1) Ingestion: clean → metadata (`doc_id`, `content_sha`, `section`, `language`) → measured chunking with overlap → idempotent upsert to MongoDB + Chroma; (2) Hybrid retrieval (BM25 + `sentence-transformers` cosine HNSW) evaluated on Golden Set via Hit Rate@$k$ & MRR to pick chunk size and $k$; (3) Distance/similarity refusal threshold + out-of-scope test suite so unsupported queries return a safe abstention rather than hallucinating; (4) Inline `[source#chunk]` citations verified against MongoDB records.
