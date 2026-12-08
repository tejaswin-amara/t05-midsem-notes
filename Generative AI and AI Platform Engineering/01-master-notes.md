# Generative AI and AI Platform Engineering — Final Mid-Semester Master Study Guide

> **Standalone Study Guarantee:** Self-contained exam preparation guide covering **100% of Modules I–III (CO1–CO3)** for the **Mon, Dec 14, 2026 Mid-Term Examination** (90 minutes · 45 marks · 3 × 15-mark scenario questions). Verified against *AI Engineering* (Chip Huyen), *Hands-On LLMs*, *Build an LLM From Scratch*, *LLM Engineer's Handbook*, KLEF SLM Weeks 1–6, classroom PPTs, Hugging Face `transformers` source (Context7/DeepWiki), Hugging Face Hub model cards (`all-MiniLM-L6-v2`, `all-mpnet-base-v2`, `gpt2`), and ChromaDB HNSW configuration source (`chroma-core/chroma`).

---

# CO1 · Module I: Generative AI and Tokenization (15 Marks · BTL 1–3)

## 1. AI Hierarchy, Discriminative vs. Generative & Next-Token Prediction

```text
Artificial Intelligence (AI) — Any system exhibiting intelligent behavior
 └── Machine Learning (ML) — Learns statistical patterns from data
      └── Deep Learning (DL) — Multi-layer neural networks learning representations
           ├── Natural Language Processing (NLP) — Understanding & generating language
           └── Generative AI (GenAI) — Models data distributions to create novel outputs
                └── Foundation Models / LLMs — Pretrained general-purpose models across tasks/modalities
```

| Dimension | Discriminative AI | Generative AI |
| :--- | :--- | :--- |
| **Core Objective** | Learn decision boundary: $P(y \mid x)$ | Learn data distribution: $P(x)$ or $P(x_t \mid x_{<t})$ |
| **Output Space** | Fixed class label or scalar | Open-ended sequence (text, code, image, audio, video) |
| **Determinism** | Deterministic for fixed weights & input | Probabilistic (samples from next-token distribution) |
| **AI Tutor Example** | Route query into 1 of 4 DSA topics (fast, cheap, testable) | Explain recursion step-by-step in Telugu with worked code |

* **Modalities & CLIP Distinction:** Multimodal embedding models like **CLIP** are **not** generative—they align image and text embeddings and serve as encoders inside multimodal generative systems.
* **Autoregressive Chain Rule, Softmax, Loss & Perplexity:**
  $$P(w_1, \dots, w_n) = \prod_{t=1}^{n} P(w_t \mid w_{<t}), \qquad P(x_{t+1} = i \mid x_{\le t}) = \frac{e^{z_i}}{\sum_{j=1}^{|V|} e^{z_j}}$$
  $$\text{Cross-Entropy Loss} = -\log P(\text{correct token}), \qquad \text{Perplexity} = \exp(\text{average loss})$$
  * **Why Output Tokens Cost 3×–5× Input Tokens:** Input prompt tokens execute in parallel during one **prefill** pass; generating $M$ output tokens requires $M$ sequential **decode** passes.

## 2. Models as Software Dependencies (`v0.1` Architecture)

| Model Type | Access & Ops | Weights / Data Visibility | Key Trade-offs |
| :--- | :--- | :--- | :--- |
| **Closed API** *(GPT, Claude, Gemini)* | HTTPS + API key; zero GPU ops | Weights & data private | Fast start, pay-per-token, lock-in, DPDP/privacy considerations |
| **Open-Weight** *(Llama 3.2, Qwen, Gemma)* | Self-hosted (Ollama, vLLM) | Weights downloadable; training data usually private | Full data control, predictable GPU cost; requires GPU ops & license checks |
| **Fully Open** *(OLMo, Pythia)* | Self-hosted | Weights, code, **and** training data public | Maximum auditability & reproducibility |

* **Why Models Are Unreliable Dependencies:**
  1. **Hallucinations** (fluent output unsupported by facts) — **Chip Huyen Ch. 2 Hypotheses:** (a) *Self-delusion / snowballing* (model cannot distinguish user facts from its own generated tokens), (b) *SFT knowledge mismatch* (human annotators teach bluffing). Mitigations: RAG grounding, explicit abstention, `max_tokens`, RL penalties.
  2. **Knowledge Cutoffs:** Zero awareness of post-training facts or private course material without tools/RAG.
  3. **Rate Limits (`RPM`, `TPM`) & Transient Failures:** Throttling returns `HTTP 429`; outages return `HTTP 5xx`.
* **Provider-Agnostic Client (`LLMProvider` Protocol):** Decouples app from OpenAI/Ollama SDKs so switching providers requires zero caller changes. Retry **ONLY timeouts, `429`, `5xx`** using **exponential backoff + jitter**; fail fast on **`400` / `401` / `403` / context overflow**. Log provider, model, tokens, latency (`p50`/`p95`), cost, and a truncated prompt hash (`sha256(prompt)[:10]`) to avoid PII leaks.
* **Golden Question Set (`eval/golden_set.json`, `v0.1`):** Fixed benchmark with expected facts & sources re-run on every release (`v0.1 → v1.0`).

```python
from typing import Protocol
import hashlib, random

class LLMProvider(Protocol):
    def complete(self, messages: list[dict], *, model: str, max_tokens: int, temperature: float) -> dict: ...

def prompt_hash(prompt: str) -> str:
    return hashlib.sha256(prompt.encode("utf-8")).hexdigest()[:10]

def retry_delay(attempt: int, base: float = 0.25) -> float:
    return base * (2 ** attempt) + random.uniform(0, 0.1)  # Retry 429/5xx/timeout only
```

## 3. Tokenization Algorithms & English vs. Hindi / Telugu / Hinglish

| Algorithm | Direction & Selection Criterion | Space / Subword Marker | `<unk>` Behavior | Models |
| :--- | :--- | :--- | :--- | :--- |
| **BPE / Byte-Level BPE** | **Bottom-up:** merges **most frequent** adjacent pair from 256 raw bytes | `Ġ` leading space | **Zero `<unk>`** (byte fallback) | GPT-2 (`137M` params, $|V|=50,257$), GPT-4o, Llama, Qwen, Gemma |
| **WordPiece** | **Bottom-up:** maximizes $\frac{\text{freq}(ab)}{\text{freq}(a)\cdot\text{freq}(b)}$ | Continuation `##` (`play`, `##ing`) | Emits `[UNK]` | BERT, DistilBERT, mBERT |
| **SentencePiece** *(Unigram/BPE)* | **Raw text stream** (no whitespace pre-split); **Unigram** prunes **top-down** | Explicit space `▁` (U+2581) | Viterbi split + byte fallback | T5, mT5, Flan-T5 |

* **Multilingual Tokenization Mechanics (Classroom Benchmark):**
  * **English** (*"Where is the library?"*): ~1.3 tokens/word; ASCII = **1 byte/char**; dominant in pretraining.
  * **Hinglish** (*"Library kahan hai?"*): Romanised Latin script tokenizes much closer to English.
  * **Hindi** (*"पुस्तकालय कहाँ है?"*): **3 bytes/char** UTF-8 + fewer merges → **$1.58\times$** English on GPT-4o.
  * **Telugu** (*"గ్రంథాలయం ఎక్కడ ఉంది?"*): **3 bytes/char** UTF-8 + rich agglutinative morphology + scarce pretraining data → **$1.83\times$** English on GPT-4o.
  * **Triple Engineering Penalty ($1.83\times$):** **+83% API cost**, **83% faster context exhaustion**, **~83% higher decode latency**.
* **Token Economics:**
  $$\text{Input} + \text{Output} \le \text{Context Window}, \qquad \text{Cost}_{\text{call}} = \frac{T_{\text{in}}}{10^6} P_{\text{in}} + \frac{T_{\text{out}}}{10^6} P_{\text{out}}, \qquad \text{Peak TPM} = \text{Peak RPM} \times (T_{\text{in}} + T_{\text{out}})$$
  Always enforce `max_tokens` (**OWASP LLM10: Unbounded Consumption** defense) and a pre-call budget guard.

---

# CO2 · Module II: Foundations of Generative Models (15 Marks · BTL 1–4)

## 1. Pipeline, Embeddings, Positional Info & Attention Math

```text
Token IDs [t_1..t_T] ──► Token Emb E + Positional Signal P ──► N × Transformer Blocks ──► Final LN ──► W_out ──► Logits z
```

* **Positional Encoding:** Self-attention is permutation-equivariant (order-blind); sinusoidal, learned, or **RoPE** signals preserve token order.
* **Scaled Dot-Product Attention & Multi-Head Attention:**
  $$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}} + M\right)V, \qquad \text{MultiHead}(Q,K,V)=\text{Concat}(\text{head}_1,\dots,\text{head}_h)W_O$$
  * **Why $\frac{1}{\sqrt{d_k}}$?** For unit-variance $q, k$, $\text{Var}(q\cdot k) = d_k$. Scaling restores unit variance so softmax does not saturate into vanishing gradients.
  * **Causal Mask vs. Padding Mask:** Causal mask sets future entries ($j > i$) to $-\infty$ (`-1e9`) before softmax, turning an encoder into a decoder and enabling parallel **teacher forcing** during training without cheating. Padding mask ignores pad tokens inside a batch.
  * **Real Attention Heatmaps (Classroom Slides):** Rows = queries (attending), Columns = keys (attended to). Recognizable patterns: **previous-token heads** (bright sub-diagonal) and **attention sinks** (dumping idle weight onto `[CLS]`/`[SEP]`/token 0). Row entropy $H(w) = -\sum_j w_j \log w_j$ ($0 =$ focused on 1 token).
  * **MHA Shapes & $O(T^2)$ Cost:** For $(B, T, d_{\text{model}})$ and $h$ heads ($d_k = d_{\text{model}}/h$), score matrix shape is **$(B, h, T, T)$** → quadratic $O(T^2)$ in sequence length!

```python
import numpy as np

def scaled_dot_product_attention(Q, K, V, causal=True):
    scores = (Q @ K.T) / np.sqrt(Q.shape[-1])
    if causal:
        scores = np.where(np.triu(np.ones_like(scores), k=1) == 1, -1e9, scores)
    scores -= np.max(scores, axis=-1, keepdims=True)  # shift-invariant stability
    weights = np.exp(scores) / np.sum(np.exp(scores), axis=-1, keepdims=True)
    return weights @ V, weights
```

## 2. Transformer Block, Parameter Math & Three Families

```text
x ──┬──► LayerNorm ──► Multi-Head Attention (only place tokens exchange info) ──► (+) ──┬──► LayerNorm ──► FFN (4d GELU / 8/3d SwiGLU) ──► (+)
    └──────────────────────────── Residual 1 ──────────────────────────────────────┘    └────────────────── Residual 2 ───────────────────┘
```

* **Block Parameter Count (Classroom Formula):** **$\approx 12 d^2$ parameters per block** = **$4d^2$** in Attention ($W_Q, W_K, W_V, W_O \in \mathbb{R}^{d\times d}$) + **$8d^2$** in FFN (standard 2-matrix $4d$ hidden GELU OR 3-matrix $\frac{8}{3}d$ hidden SwiGLU; ignoring $O(d)$ biases/LN). FFN acts like key-value memory for factual associations; residuals prevent vanishing gradients.

| Family | Mask / Attention | Pre-training Objective | Best Use Case |
| :--- | :--- | :--- | :--- |
| **Encoder-Only (BERT)** | Bidirectional (full context) | Masked LM (`[MASK]`) | RAG embeddings, classification, NER |
| **Decoder-Only (GPT, Llama)** | Causal (lower-triangular) | Next-token CLM | Chat, code, reasoning, efficient KV-cache serving |
| **Encoder–Decoder (T5, Flan-T5)** | Bidirectional enc + causal dec + **cross-attention** | Span corruption | Translation, summarization, seq2seq rewriting |

## 3. Decoding, Scaling, Alignment & Exact Classroom Numericals

* **Hugging Face `GenerationMixin._get_logits_processor` Order (Verified in `transformers/generation/utils.py`):**
  1. Custom `logits_processor` merges first.
  2. When `do_sample=True`, warpers run strictly in order: **`Temperature → TopH → TopK → TopP → MinP → Typical → Epsilon → Eta`** (skipped when at disabled defaults: `temperature=1.0`, `top_k=0`, `top_p=1.0`).
  3. Passing `temperature=0.0` with `do_sample=True` raises `ValueError`; use `do_sample=False` for greedy decoding.
* **Myth Buster:** `T=0` is greedy—it does **not** eliminate hallucinations and is not guaranteed bitwise-deterministic on hosted GPU APIs. **Top-$p$** adapts dynamically to entropy where fixed **top-$k$** fails.
* **Scaling & Alignment:** Training compute **$C \approx 6 N D$** FLOPs; Chinchilla training-optimal **$D \approx 20N$** vs. Llama inference-optimal (over-train smaller models). Lifecycle: Pre-train → SFT → **RLHF/PPO** (reward model + RL) vs. **DPO** (closed-form direct preference loss, no reward model) vs. **RLAIF**.
* **Exact Classroom Review Numericals (Solved):**
  1. **Logits `[3, 1, 0]` at $T=1$ and $T=0.5$:**
     * $T=1$: $e^3=20.086,\; e^1=2.718,\; e^0=1.000$; Sum $= 23.804 \implies P = [\mathbf{84.4\%,\; 11.4\%,\; 4.2\%}]$.
     * $T=0.5$: scaled `[6, 2, 0]` $\implies e^6=403.429,\; e^2=7.389,\; e^0=1.000$; Sum $= 411.818 \implies P = [\mathbf{98.0\%,\; 1.8\%,\; 0.2\%}]$.
  2. **$q=[1,1],\; k_1=[1,0],\; k_2=[0,1],\; d_k=2$:** $q\cdot k_1 = 1,\; q\cdot k_2 = 1$; divide by $\sqrt{2} \to [0.707, 0.707] \implies \text{softmax} = \mathbf{[0.5,\; 0.5]}$.
  3. **Probabilities `[0.5, 0.3, 0.1, 0.07, 0.03]`:**
     * `top_k = 3`: keeps top 3 $\{0.5, 0.3, 0.1\}$ (sum $0.90 \to$ renorm $[55.6\%, 33.3\%, 11.1\%]$).
     * `top_p = 0.85`: $0.50 + 0.30 = 0.80 < 0.85 \implies$ must add 3rd ($0.90 \ge 0.85$) → keeps the same 3 $\{0.5, 0.3, 0.1\}$.

---

# CO3 · Module III: Embeddings, Vector Stores & The RAG Pattern (15 Marks · BTL 2–6)

## 1. Sparse (TF-IDF / BM25) vs. Dense Embeddings & Hybrid RRF

| Dimension | Sparse Lexical (**TF-IDF / BM25**) | Dense Semantic (**Sentence-Transformers**) |
| :--- | :--- | :--- |
| **Structure** | High-dim ($|V| \sim 10^5$), >99% zeros | Low-dim dense floats (`all-MiniLM-L6-v2`: **22.7M params, 384-d**; `all-mpnet-base-v2`: **109.5M params, 768-d**) |
| **Strength** | Exact identifiers, acronyms, error codes; BM25 adds TF saturation ($k_1$) + length norm ($b$) | Paraphrases, conceptual similarity via $\cos(\mathbf{u},\mathbf{v})=\frac{\mathbf{u}\cdot\mathbf{v}}{\|\mathbf{u}\|\|\mathbf{v}\|}$ |
| **Failure Mode** | Lexical mismatch (*"why can binary search overflow"* hits *"stack overflow"* #1!) | Misses rare exact IDs/acronyms |

* **Hybrid Search + RRF:** $\text{RRF}(d) = \sum_r \frac{1}{60 + \text{rank}_r(d)}$ fuses BM25 + dense rankings.

## 2. Ingestion, Two Stores & ANN Indexing (HNSW vs. IVF)

* **Ingestion:** Extract → Clean → Attach Metadata (`doc_id`, `content_sha`, `section`, `language`, `licence`) → Overlapping Chunks (size chosen by measurement; *small-to-big* embeds crisp small chunks while sending parent context from MongoDB).
* **Two Stores, Two Jobs:** **MongoDB** = System of Record (canonical docs, profiles, audit logs, idempotent re-ingestion by `content_sha`) · **Chroma** = Vector Store (HNSW index). Production awareness: **MongoDB Atlas Vector Search** (`$vectorSearch`, $\le 8192$ dims) & **`pgvector`** (HNSW/IVFFlat in Postgres).
* **HNSW vs. IVF (Verified against `chroma-core/chroma`):**
  * **HNSW (Chroma):** Multi-layer proximity graph. Current Python `CreateHNSWConfiguration` keys: `space` (default `"l2"` → **explicitly set `"cosine"` for text embeddings**), `max_neighbors` (default `16`, legacy metadata `hnsw:M`), `ef_construction` (default `100`), `ef_search` (default `100`, legacy metadata `hnsw:search_ef`). Higher `ef_search` → higher recall, higher query latency; high RAM, fastest high-recall queries.
  * **IVF (FAISS):** K-means Voronoi clusters (`n_lists`, `nprobe`). Higher `nprobe` → higher recall, linear latency increase; lower RAM, pairs with Product Quantization (PQ).

```python
import chromadb

client = chromadb.PersistentClient(path="./chroma_db")
collection = client.get_or_create_collection(
    name="course_notes_v03",
    configuration={"hnsw": {"space": "cosine", "ef_construction": 200, "ef_search": 100, "max_neighbors": 16}}
)
```

## 3. End-to-End RAG, Refusal Gate, 5 Failures & Retrieval Metrics

* **Pipeline:** Query → Embed/BM25 → Top-$k$ Chroma + metadata filter → **Refusal Gate** (`top_sim < threshold` → refuse safely!) → Context `[S1], [S2]...` → Grounded generation + inline citations + trace log.
* **5 Classic RAG Failures:** (1) Retrieval miss, (2) Lost-in-the-middle / truncation, (3) Ungrounded generation, (4) Missing refusal on out-of-corpus queries, (5) MongoDB–Chroma sync drift.
* **Isolated Retrieval Metrics:**
  $$\text{Hit Rate}@k = \frac{\text{queries with } \ge 1 \text{ hit in top-}k}{|Q|}, \quad \text{MRR} = \frac{1}{|Q|}\sum \frac{1}{\text{rank}_{\text{first}}}, \quad \text{DCG}@k = \sum_{i=1}^{k}\frac{2^{\text{rel}_i}-1}{\log_2(i+1)}, \quad \text{NDCG}@k = \frac{\text{DCG}@k}{\text{IDCG}@k}$$

---

# KL University Mid-Term Scenario Playbook (3 × 15 Marks · CFAI Blueprint)

### Q1 · CO1 Scenario (15M): Bilingual College AI Tutor (*Ravi* in Telugu & *Meera* in English)
*Scenario:* A university deploys an AI Tutor serving 1,000 students (500 Telugu beginners like Ravi at $1.83\times$ token fertility, 500 English users like Meera at $1.0\times$). Each student sends 40 calls/month. English averages 800 input + 200 output tokens. API pricing: `$2.50 / 1M` input, `$10.00 / 1M` output; rate limit: `100,000 TPM`.
* **(a) [6M · BTL3] Cost & Peak TPM Budget:**
  * English/call: $\frac{800}{10^6}(2.50)+\frac{200}{10^6}(10.00)=\$0.0040 \implies 20,000\text{ calls} = \mathbf{\$80.00}$.
  * Telugu/call: $1,464\text{ in} + 366\text{ out} = 1,830\text{ tok} \implies \$0.0040 \times 1.83 = \$0.00732 \implies 20,000\text{ calls} = \mathbf{\$146.40}$.
  * **Total = $\$226.40$/mo** (+41.5% over naive English estimate of $\$160$).
  * Peak Telugu TPM at 60 RPM: $60 \times 1,830 = \mathbf{109,800\text{ TPM}} > 100,000\text{ TPM}$ → triggers `HTTP 429`.
* **(b) [5M · BTL4] Root-Cause & Dependency Resilience:** Explain 3-byte UTF-8 + English-skewed BPE merges causing Telugu's $1.83\times$ triple penalty (cost, context, decode latency). Design an `LLMProvider` adapter that retries `429/5xx/timeout` via exponential backoff + jitter, fails fast on `400/401/403`, sets `max_tokens` (OWASP LLM10), and logs `sha256(prompt)[:10]` to protect learner PII.
* **(c) [4M · BTL5] Hybrid Routing Recommendation:** Route routine hint/syntax queries to self-hosted local open-weight models (Ollama) and hard reasoning to hosted frontier APIs; verify quality parity on the fixed `v0.1` Golden Question Set.

### Q2 · CO2 Scenario (15M): BloomLens Attention, Decoding Failures & `ADR-001`
*Scenario:* BloomLens uses a Transformer (`d_model=512, h=8, B=2, T=20`) to classify exam questions and generate study hints. At `T=1.1, top_k=100` it invents fake syllabus rules; at greedy decoding on a small local model it enters repetition loops.
* **(a) [5M · BTL3] MHA Shapes & Block Parameters:** $d_k = 512/8 = 64$; per-head score matrix $(2, 8, 20, 20)$ scaling $O(T^2)$; output preserved at $(2, 20, 512)$; 1 block $\approx 12 \times 512^2 = 3,145,728$ params ($\approx 3.15\text{M}$). Explain why $\sqrt{64}=8$ prevents softmax saturation and why causal mask $M_{j>i}=-\infty$ converts an encoder into a decoder.
* **(b) [6M · BTL4] Decoding Diagnosis & Top-$p$ Calculation:** Given logits `A: 4.0, B: 3.0, C: 2.0, D: 0.0` with `top_p=0.90`:
  * **$T=1.0$:** shifted `[0, -1, -2, -4]` $\implies e^{z'}=[1.000, 0.368, 0.135, 0.018]$, Sum $=1.521 \implies P=[65.7\%, 24.2\%, 8.9\%, 1.2\%]$. Since $65.7\%+24.2\%=89.9\% < 90\%$, must include $C$ ($98.8\%\ge 90\%$) → nucleus **`{A, B, C}`**.
  * **$T=0.5$:** shifted `[0, -2, -4, -8]` $\implies e^{z'}=[1.000, 0.135, 0.018, 0.0003]$, Sum $=1.154 \implies P=[86.7\%, 11.7\%, 1.6\%, 0.03\%]$. Since $86.7\%+11.7\%=98.4\% \ge 90\%$, nucleus shrinks to **`{A, B}`**.
  * Explain why `T=1.1, top_k=100` flattens tail logits (Hallucination/Drift), greedy on small models loops, and BERT (encoder) fits classification/embeddings while GPT (decoder) fits hint generation.
* **(c) [4M · BTL5] Evidence-Backed `ADR-001`:** Sweep `(T, top_p)` over Golden Set, log 5-category failure counts, lock conservative defaults (`T=0.2, top_p=0.9, max_tokens=400`, clamped overrides), and set revisit trigger for `v0.3` RAG.

### Q3 · CO3 Scenario (15M): Cited Course RAG Service (`v0.3`)
*Scenario:* Students ask *"why can binary search overflow?"* (BM25 wrongly ranks *"Stack Overflow"* #1) and *"Who won IPL 2026?"* (out-of-corpus). Four golden queries at $k=3$ yield hits at `Q1=[1], Q2=[3], Q3=[none], Q4=[1,2]`, plus one graded query with retrieved relevances `[2, 0, 1]`.
* **(a) [5M · BTL3] Retrieval Evaluation by Hand:** $\text{Hit Rate}@3 = 3/4 = \mathbf{0.75}$; $\text{MRR}@3 = (1 + 1/3 + 0 + 1)/4 = \mathbf{0.583}$; $\text{DCG}@3 = 3/1 + 0/1.585 + 1/2 = 3.500$, $\text{IDCG}@3 = 3/1 + 1/1.585 = 3.631 \implies \text{NDCG}@3 = \mathbf{0.964}$.
* **(b) [6M · BTL4] Architecture & Failure Mitigation:** Explain BM25 lexical trap vs dense `all-MiniLM-L6-v2` (384-d) + Hybrid RRF; design MongoDB (canonical docs + `content_sha` idempotency) + Chroma (HNSW `space="cosine"`, tune `ef_search` for recall vs latency); implement refusal gate (`cos_sim < threshold` → safe abstention on IPL query) + inline `[S#]` citations.
* **(c) [4M · BTL5] Store & Index Trade-off:** Justify when to stay on MongoDB+Chroma vs migrating to Atlas Vector Search / `pgvector` (eliminating dual-store sync drift) and HNSW vs IVF+PQ (RAM vs query latency).
