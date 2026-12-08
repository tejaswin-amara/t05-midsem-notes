# Generative AI and AI Platform Engineering — Zero-to-Hero Visual Study Guide (CO1–CO3)

> **Who This Guide Is Written For:** Anyone starting from absolute zero. Every single concept from the official KL University Course Handout (**Lecture Sessions 1–15 & Skilling Sessions 1–18**) is explained in plain English first using real-world analogies and visual diagrams, then built up to exam-grade math, verified code, and full **15-mark scenario answers** for the **Mon, Dec 14, 2026 Mid-Term Examination** (90 min · 45 marks · 3 × 15M).

---

## Handout Session-to-Section Coverage Map (100% of Mid-Sem Syllabus)

| Handout Sessions | CO | Official Handout Topics Covered | Where to Study Below |
| :--- | :--- | :--- | :--- |
| **L1–L3** (+ S1–S3) | CO1 | Outside-in project & Golden Question Set (`v0.1`), 12-factor `.env` & data classes, AI → ML → DL → NLP → GenAI, discriminative vs. generative, modalities/CLIP, foundation models & next-token prediction, models as software dependencies (open vs. closed, hallucinations, cutoffs, rate limits, retries, logging) | [CO1 · Sections 1–3](#co1--module-i-generative-ai-and-tokenization-15-marks) |
| **L4–L5** (+ S4–S6) | CO1 | Tokens, IDs, vocabulary; BPE, WordPiece & SentencePiece; English vs. Hinglish, Hindi & Telugu tokenization; token economics, cost budgeting & `max_tokens` (OWASP LLM10) | [CO1 · Sections 4–5](#4-tokenization-how-computers-chop-text-into-numbers) |
| **L6–L8** (+ S7–S9) | CO2 | Autoregressive generation, embeddings & positional signals; Q, K, V, scaled dot-product, causal vs. padding mask, multi-head attention, attention heatmaps & sinks; Transformer block (MHA, FFN, residuals, Pre-Norm LayerNorm, $\approx 12d^2$ params) | [CO2 · Sections 1–3](#co2--module-ii-foundations-of-generative-models-15-marks) |
| **L9–L10** (+ S10–S12) | CO2 | Encoder-only BERT vs. Decoder-only GPT vs. Encoder–Decoder T5; decoding (Temperature, Top-$k$, Top-$p$, Hugging Face warper order); scaling ($C\approx 6ND$, Chinchilla vs. Llama); training & alignment (Pre-train → SFT → RLHF/PPO vs. DPO vs. RLAIF); failure taxonomy & `ADR-001` (`v0.2`) | [CO2 · Sections 4–5](#4-the-three-transformer-families-bert-gpt-t5) |
| **L11–L13** (+ S13–S15) | CO3 | Dense embeddings (`sentence-transformers`) vs. sparse TF-IDF/BM25 + Hybrid RRF; document loading, cleaning, metadata (`content_sha`) & overlapping chunking (small-to-big); MongoDB system of record vs. Chroma vector store; HNSW vs. IVF (+ Atlas Vector Search / `pgvector`) | [CO3 · Sections 1–3](#co3--module-iii-embeddings-vector-stores--the-rag-pattern-15-marks) |
| **L14–L15** (+ S16–S18) | CO3 | End-to-end RAG, context construction, grounded generation, inline citations & 5 failure cases; isolated retrieval evaluation (Hit Rate@$k$, MRR, NDCG@$k$) & unsupported-question refusal (`v0.3`) | [CO3 · Sections 4–5](#4-end-to-end-rag-citations-refusal--the-5-classic-failures) |

---

# CO1 · Module I: Generative AI and Tokenization (15 Marks)

## 1. The Big Picture: What Is Generative AI? (Zero-Knowledge Intuition)

Imagine two assistants in a college office:
* **Assistant A (Discriminative AI)** is a **mail sorter**. You hand them a student email, and they stamp it into one of 4 fixed buckets: `Fees`, `Hostel`, `Exams`, or `Library`. They never write a new paragraph—they just pick a label.
* **Assistant B (Generative AI)** is a **tutor**. You ask them *"Explain binary search in Telugu with a Python example"*, and they **create brand-new text word-by-word** from scratch.

```mermaid
flowchart TD
    AI["Artificial Intelligence (AI)<br/>Any computer doing smart tasks"] --> ML["Machine Learning (ML)<br/>Learns patterns from data instead of fixed if/else rules"]
    ML --> DL["Deep Learning (DL)<br/>Multi-layer neural networks learning deep features"]
    DL --> NLP["Natural Language Processing (NLP)<br/>Working with human text & speech"]
    DL --> GenAI["Generative AI (GenAI)<br/>Creates NEW text, code, images, audio, or video"]
    GenAI --> FM["Foundation Models & LLMs<br/>Pretrained once on massive data, adapted to many tasks"]
```

| Feature | Discriminative AI (The Sorter) | Generative AI (The Creator) |
| :--- | :--- | :--- |
| **What math does it learn?** | A boundary between labels: $P(y \mid x)$ (*"Given input $x$, which label $y$?"*) | The pattern of the data itself: $P(x)$ or $P(x_t \mid x_{<t})$ (*"What comes next?"*) |
| **Output** | One fixed label or number (e.g., `Topic = Sorting`) | Open-ended sequence (paragraph, code, image, audio) |
| **Consistency** | **Deterministic** — same input always gives same label | **Probabilistic** — rolls weighted dice over next words |
| **When to use in AI Tutor** | Routing a question into 1 of 4 syllabus modules (fast, cheap, trivial to test) | Writing a step-by-step explanation or custom practice problem |

> **Exam Trap to Avoid:** Never say *"Just use an LLM for everything."* Using an LLM to classify emails into 4 fixed buckets is slower, costlier, and harder to test than a lightweight classifier. Also remember: **CLIP** (which matches images and text captions using vectors) is a **multimodal embedding model, NOT a generative model**—it cannot draw new pictures or write essays on its own!

## 2. How LLMs Actually Write: Next-Token Prediction

```mermaid
flowchart LR
    P["Prompt:<br/>'Binary search requires a'"] --> M["LLM Forward Pass"]
    M --> L["Raw Scores (Logits z)<br/>sorted: 5.2 | fast: 1.8 | tree: 0.4"]
    L --> S["Softmax turns scores<br/>into probabilities (%)"]
    S --> Pick["Pick next token:<br/>'sorted' (96%)"]
    Pick --> Loop["Append 'sorted' to prompt<br/>and repeat until &lt;EOS&gt;"]
```

1. **Autoregressive Chain Rule:** $P(w_1, w_2, \dots, w_n) = \prod_{t=1}^{n} P(w_t \mid w_{<t})$.
2. **Softmax:** $P(x_{t+1} = i \mid x_{\le t}) = \frac{e^{z_i}}{\sum_{j=1}^{|V|} e^{z_j}}$.
3. **Training Loss & Perplexity:**
   $$\text{Cross-Entropy Loss} = -\log P(\text{correct token}), \qquad \text{Perplexity} = \exp(\text{average loss})$$
4. **Why Output Tokens Cost 3×–5× More Than Input Tokens:** Input tokens execute **in parallel in ONE prefill pass**; generating $M$ output tokens takes **$M$ sequential decode passes** (reloading model weights from HBM every single step!).

## 3. Treating an LLM Like an Unreliable External Software Dependency (`v0.1`)

| Model Type | Examples | What You Control | Key Trade-Offs |
| :--- | :--- | :--- | :--- |
| **Closed API** | GPT-4o, Claude, Gemini | Nothing inside; call via HTTPS + API key | Zero GPU setup, frontier quality; pay-per-token, lock-in, external data governance (DPDP) |
| **Open-Weight** | Llama 3.2, Qwen, Gemma | Download weights & self-host (Ollama, vLLM); training data stays private | Full data privacy, predictable GPU cost; you manage GPUs & licenses |
| **Fully Open** | OLMo, Pythia | Weights + training code + training dataset all public | Maximum auditability & reproducibility |

### Why Do LLMs Hallucinate? (Chip Huyen Ch. 2 — Two Textbook Causes)
1. **Self-Delusion / Snowballing:** During decoding, the model cannot separate user-supplied facts from its own previously generated tokens; an early mistake feeds back as "truth" and snowballs.
2. **SFT Knowledge Mismatch:** Human trainers write fluent answers using facts absent from base pretraining, teaching the model to bluff smoothly instead of abstaining.
* **Production Mitigations:** RAG grounding (Module III), explicit abstention instructions, `max_tokens`, and RL penalties for fabrication.

### Four Engineering Safeguards Built in `v0.1`
1. **Provider-Agnostic Adapter (`LLMProvider` Protocol):** Hides OpenAI/Ollama SDKs behind one interface, enabling **hybrid routing** (routine/private queries → local Ollama; hard queries → frontier API).
2. **Smart Retries vs. Fail-Fast:** Retry **ONLY timeouts, `HTTP 429`, `HTTP 5xx`** with **exponential backoff + jitter** (stops thundering herds); **fail fast** on `400`, `401`, `403`, or context overflow.
3. **12-Factor Secrets & 5 Data Classes:** Keep secrets strictly in `.env` (never in Git/logs). Classes: `Public`, `Internal`, `Personal` (consent + erasable + log only `sha256(prompt)[:10]`), `Sensitive` (never collected), `Secret`.
4. **Golden Question Set (`eval/golden_set.json`):** Fixed benchmark re-run across every release (`v0.1 → v1.0`).

```python
from typing import Protocol
import hashlib, random

class LLMProvider(Protocol):
    def complete(self, messages: list[dict], *, model: str, max_tokens: int, temperature: float) -> dict: ...

def safe_prompt_id(prompt: str) -> str:
    return hashlib.sha256(prompt.encode("utf-8")).hexdigest()[:10]

def backoff_with_jitter(attempt: int, base: float = 0.25) -> float:
    return base * (2 ** attempt) + random.uniform(0, 0.1)  # Retry ONLY 429, 5xx, timeouts
```

## 4. Tokenization: How Computers Chop Text into Numbers

```text
Text:  "annoyingly"  ──►  Subwords: ["annoy", "ing", "ly"]  ──►  Token IDs: [24812, 278, 306]
```

| Algorithm | How It Builds Its Vocabulary | Space / Continuation Marker | Unknown Words (`<unk>`) | Famous Models |
| :--- | :--- | :--- | :--- | :--- |
| **Byte-Level BPE** | **Bottom-up:** starts from **256 raw UTF-8 bytes** and merges the **most frequent** adjacent pair | Leading space **`Ġ`** | **NEVER emits `<unk>`** (byte fallback) | **GPT-2 Small (`124M` tied params**, 12 layers, 12 heads, `d=768`, `FFN=3072`, `ctx=1024`, `$|V|=50,257$`), GPT-4o, Llama, Qwen, Gemma |
| **WordPiece** | **Bottom-up:** merges pair $(a, b)$ maximizing $\frac{\text{freq}(ab)}{\text{freq}(a)\cdot\text{freq}(b)}$ | Continuation **`##`** (`play`, `##ing`) | Emits **`[UNK]`** | BERT, DistilBERT, mBERT |
| **SentencePiece** *(Unigram or BPE)* | **Raw stream** (no whitespace pre-split); **Unigram** prunes **top-down** | Explicit space **`▁`** (U+2581) | Viterbi split + optional byte fallback | T5, mT5, Flan-T5 |

* **Why Telugu ($1.83\times$) & Hindi ($1.58\times$) Cost More Than English:** ASCII English = **1 byte/char** (`~1.3 tok/word`; Romanised **Hinglish** tokenizes similarly); Telugu & Hindi = **3 bytes/char** UTF-8 + agglutinative morphology + English-skewed pretraining corpus. Telugu's $1.83\times$ fertility triggers a **triple penalty**: **+83% API cost**, **83% faster context exhaustion**, **~83% higher decode latency**.

## 5. Token Economics & Step-by-Step Cost Budgeting

$$\text{Input (System + History + RAG + User)} + \text{Output} \le \text{Context Window}, \qquad \text{Cost}_{\text{call}} = \frac{T_{\text{in}}}{10^6} P_{\text{in}} + \frac{T_{\text{out}}}{10^6} P_{\text{out}}$$
$$\text{Peak TPM} = \text{Peak RPM} \times (T_{\text{in}} + T_{\text{out}})$$
Always pass **`max_tokens`** + pre-call budget guard (**OWASP GenAI LLM10: Unbounded Consumption**).

---

# CO2 · Module II: Foundations of Generative Models (15 Marks)

## 1. Inside a Transformer: From Token IDs to Next-Word Logits

```mermaid
flowchart LR
    IDs["1. Token IDs<br/>[15496, 995]"] --> Emb["2. Token Embedding E<br/>+ Positional Signal P<br/>(Shape: B × T × d_model)"]
    Emb --> Blk["3. N × Transformer Blocks<br/>(Attention mixes tokens;<br/>FFN thinks per token)"]
    Blk --> LN["4. Final LayerNorm<br/>+ Unembedding W_out"]
    LN --> Log["Logits z (size |V|)<br/>──► Decoding ──► Next Token"]
```

* **Positional Encoding:** Self-attention is permutation-equivariant (order-blind); sinusoidal, learned, or **RoPE** signals preserve word order (`"dog bites man"` $\neq$ `"man bites dog"`).

## 2. Attention Made Effortless: The Library Search Analogy (Q, K, V)

$$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}} + M\right)V, \qquad \text{MultiHead}(Q,K,V)=\text{Concat}(\text{head}_1,\dots,\text{head}_h)W_O$$

```mermaid
flowchart LR
    Q["Query Q<br/>(What I want)"] --> Dot["Dot Product Q · K^T<br/>(Relevance score for every word)"]
    K["Key K<br/>(What I advertise)"] --> Dot
    Dot --> Scale["Divide by sqrt(d_k)<br/>(Restores unit variance!)"]
    Scale --> Mask["Add Mask M<br/>(-inf on future words)"]
    Mask --> SM["Softmax<br/>(Weights summing to 1)"]
    SM --> Mul["Weighted Sum with Value V"]
    V["Value V<br/>(Content I deliver)"] --> Mul
```

1. **Why $\frac{1}{\sqrt{d_k}}$?** For unit-variance $q, k$, $\text{Var}(q\cdot k) = d_k$. Scaling restores unit variance so softmax does not saturate into **vanishing gradients**.
2. **Causal Mask ($M_{j>i}=-\infty$) vs. Padding Mask:** Causal mask prevents peeking ahead, turning an encoder into a decoder and enabling parallel **teacher forcing** during training. Padding mask ignores `<PAD>` tokens.
3. **Real Attention Heatmaps & Entropy:** Previous-token heads (sub-diagonal) + attention sinks (`[CLS]`/token 0); row entropy $H(w) = -\sum_j w_j \log w_j$.
4. **MHA Shapes ($B=2, T=20, d_{\text{model}}=512, h=8 \implies d_k=64$):** Score matrix **`(2, 8, 20, 20)`** → scales **$O(T^2)$** in sequence length; output stays **`(2, 20, 512)`**.

```python
import numpy as np

def scaled_dot_product_attention(Q, K, V, causal=True):
    scores = (Q @ K.T) / np.sqrt(Q.shape[-1])
    if causal:
        scores = np.where(np.triu(np.ones_like(scores), k=1) == 1, -1e9, scores)
    scores -= np.max(scores, axis=-1, keepdims=True)
    weights = np.exp(scores) / np.sum(np.exp(scores), axis=-1, keepdims=True)
    return weights @ V, weights
```

## 3. Inside One Transformer Block (Pre-Norm Architecture)

```text
Input x ──┬──► LayerNorm ──► Multi-Head Attention (ONLY place tokens talk!) ──► (+) ──┐
          └────────────────────── Residual Shortcut 1 ───────────────────────────┘     │
                                                                                       ▼
Output  ◄── (+) ◄── FFN / MLP (4d GELU or 8/3d SwiGLU: per-token memory) ◄── LN ◄─────┴──┐
             └───────────────────────── Residual Shortcut 2 ──────────────────────────────┘
```

* **Block Parameter Count:** **$\approx 12 d^2$** = **$4d^2$** Attention ($W_Q, W_K, W_V, W_O$) + **$8d^2$** FFN ($4d$ GELU / $\frac{8}{3}d$ SwiGLU). At $d=512$, 1 block $\approx \mathbf{3.15\text{M}}$ params.

## 4. The Three Transformer Families (BERT, GPT, T5)

| Family | Mask / Attention | Pre-training Task | Best Role in an AI Tutor |
| :--- | :--- | :--- | :--- |
| **Encoder-Only (BERT)** | Bidirectional | Masked LM (`[MASK]`) | RAG embeddings (`all-MiniLM-L6-v2`), topic classification, NER |
| **Decoder-Only (GPT, Llama)** | Causal | Causal LM (next token) | Chat, hints, code generation, fast **KV-cache** serving |
| **Encoder–Decoder (T5, Flan-T5)** | Bidir enc + causal dec + **Cross-Attention** | Span corruption | Translation, summarization, structured rewriting |

## 5. Decoding Controls, Scaling Laws, Alignment & `ADR-001`

* **Exact Hugging Face `transformers` Order (`GenerationMixin._get_logits_processor`):** When `do_sample=True`, warpers run strictly in order: **`Temperature → TopH → TopK → TopP → MinP → Typical → Epsilon → Eta`**. Passing `temperature=0.0` with `do_sample=True` raises **`ValueError`** — use `do_sample=False` for greedy decoding!
* **Exam Myth Buster:** `T=0` does **NOT** stop hallucinations and does **NOT** guarantee bitwise determinism on hosted APIs. **Top-$p$** adapts dynamically to entropy where fixed **top-$k$** fails.
* **Scaling & Alignment:** $C \approx 6ND$ FLOPs; Chinchilla $D \approx 20N$ vs. Llama inference-optimal (over-train smaller models). Pre-train → SFT → **RLHF/PPO** vs. **DPO** (closed-form, no reward model) vs. **RLAIF**. Lock defaults in **`ADR-001`** from Golden Set sweep across 5 failure modes.
* **Classroom Review Numericals:**
  1. Logits `[3, 1, 0]`: $T=1.0 \implies [84.4\%, 11.4\%, 4.2\%]$ (`sum 23.804`); $T=0.5 \implies [98.0\%, 1.8\%, 0.2\%]$ (`sum 411.818`).
  2. $q=[1,1], k_1=[1,0], k_2=[0,1], d_k=2 \implies$ scaled `[0.707, 0.707]` $\implies \text{softmax} = \mathbf{[0.5, 0.5]}$.
  3. $P=[0.5, 0.3, 0.1, 0.07, 0.03]$: both `top_k=3` and `top_p=0.85` keep `{0.5, 0.3, 0.1}`.

---

# CO3 · Module III: Embeddings, Vector Stores & The RAG Pattern (15 Marks)

## 1. Sparse Keyword Search (BM25) vs. Dense Semantic Embeddings

| Feature | Sparse Lexical (**TF-IDF / BM25**) | Dense Semantic (**Sentence-Transformers**) |
| :--- | :--- | :--- |
| **How it works** | Exact keyword counts + TF saturation ($k_1$) + doc-length norm ($b$) | Dense float vectors (`all-MiniLM-L6-v2`: **22.7M, 384-d**; `all-mpnet-base-v2`: **109.5M, 768-d**); Cosine Similarity $\cos(u,v)=\frac{u\cdot v}{\|u\|\|v\|}$ |
| **Superpower / Failure** | Wins exact acronyms/IDs; fails lexical mismatch (*"binary search overflow"* → *"stack overflow"* #1!) | Wins conceptual paraphrases; misses rare exact IDs |

* **Hybrid Search + RRF:** $\text{RRF}(d) = \sum_r \frac{1}{60 + \text{rank}_r(d)}$.

## 2. Document Ingestion, Two Stores & Vector Indexing (HNSW vs. IVF)

```mermaid
flowchart TD
    Raw["Raw Notes (PDF / MD / HTML)"] --> Clean["1. Extract & Clean"]
    Clean --> Meta["2. Metadata (doc_id, content_sha, section, language)"]
    Meta --> Chunk["3. Overlapping Chunks (300–500 tok, 10–20% overlap; Small-to-Big)"]
    Chunk --> Mongo["MongoDB (System of Record)<br/>Canonical docs, profiles, audit logs, idempotent content_sha"]
    Chunk --> Chroma["Chroma (Vector Store)<br/>Embeddings + HNSW (explicit space='cosine'!)"]
```

* **ChromaDB HNSW Config (Verified vs. Official Chroma Docs):** `space` (**default is `"l2"` — explicitly set `"cosine"` for text embeddings!**), `max_neighbors` (default `16`, legacy `hnsw:M`), `ef_construction` (`100`), `ef_search` (`100`, legacy `hnsw:search_ef`, **editable post-creation!**).
* **HNSW vs. IVF & Unified Stores:** HNSW = multi-layer graph (high RAM, fastest high-recall); IVF = K-means clusters (`n_lists`, `nprobe`; lower RAM, +PQ). Unified stores (**MongoDB Atlas Vector Search** `$vectorSearch` / PostgreSQL **`pgvector`**) eliminate MongoDB–Chroma sync drift.

```python
import chromadb

client = chromadb.PersistentClient(path="./chroma_db")
collection = client.get_or_create_collection(
    name="course_notes_v03",
    configuration={"hnsw": {"space": "cosine", "ef_construction": 200, "ef_search": 100, "max_neighbors": 16}}
)
```

## 3. End-to-End RAG, Refusal Gate, 5 Failures & Metrics

```mermaid
flowchart LR
    Q["User Query"] --> Ret["1. Hybrid Retrieve<br/>(BM25 + Chroma Top-k)"]
    Ret --> Gate{"2. Evidence Gate<br/>Top sim >= threshold?"}
    Gate -- "No (Out-of-corpus!)" --> Ref["Safe Refusal"]
    Gate -- "Yes" --> Ctx["3. Context [S1], [S2]..."] --> Gen["4. Grounded Answer + Citations"]
```

* **5 Classic RAG Failures:** (1) Retrieval miss, (2) Lost-in-the-middle / truncation, (3) Ungrounded generation, (4) Missing refusal, (5) MongoDB–Chroma sync drift.
* **Isolated Retrieval Metrics:** $\text{Hit Rate}@k$, $\text{MRR} = \frac{1}{|Q|}\sum\frac{1}{\text{rank}_{\text{first}}}$, $\text{DCG}@k = \sum_{i=1}^{k}\frac{2^{\text{rel}_i}-1}{\log_2(i+1)}$, $\text{NDCG}@k = \frac{\text{DCG}@k}{\text{IDCG}@k}$.

---

# KL University Mid-Term Scenario Playbook (3 × 15 Marks · CFAI Rubric)

### Q1 · CO1 Scenario (15M): Bilingual College AI Tutor (*Ravi* in Telugu & *Meera* in English)
* **(a) [6M · BTL3]:** 500 English ($1.0\times$, `800 in + 200 out @ $2.50/$10 per 1M`) = `$0.0040/call` (`$80/mo`); 500 Telugu ($1.83\times$, `1,464 in + 366 out = 1,830 tok`) = `$0.00732/call` (`$146.40/mo`). **Total = `$226.40/mo`** (+41.5% over naive `$160`). Peak 60 RPM Telugu = **`109,800 TPM` > `100,000 TPM`** → `HTTP 429`!
* **(b) [5M · BTL4]:** 3-byte UTF-8 + English-skewed BPE merges cause Telugu's triple penalty. Wrap in `LLMProvider` (retry `429/5xx/timeout` with exp backoff + jitter, fail fast `400/401/403`, `max_tokens` for OWASP LLM10, log `sha256(prompt)[:10]`).
* **(c) [4M · BTL5]:** Hybrid routing (local Ollama for routine/privacy queries; hosted API for hard reasoning), verified on fixed `v0.1` Golden Set.

### Q2 · CO2 Scenario (15M): BloomLens Attention, Decoding Failures & `ADR-001`
* **(a) [5M · BTL3]:** `B=2, T=20, d=512, h=8`: $d_k=64$, score matrix `(2,8,20,20)` $O(T^2)$, 1 block $\approx 12\times 512^2 = \mathbf{3.15\text{M}}$ params. Justify $\sqrt{64}=8$ and causal mask $M_{j>i}=-\infty$.
* **(b) [6M · BTL4]:** Logits `A:4, B:3, C:2, D:0`, `top_p=0.90`:
  * $T=1.0$: shifted `[0,-1,-2,-4]` $\to e^{z'}=[1.000, 0.368, 0.135, 0.018]$ (**sum `1.522`**) $\to P=[65.7\%, 24.2\%, 8.9\%, 1.2\%]$; $65.7+24.2=89.9\%<90\% \implies$ nucleus **`{A, B, C}`**.
  * $T=0.5$: shifted `[0,-2,-4,-8]` $\to e^{z'}=[1.000, 0.135, 0.018, 0.0003]$ (**sum `1.154`**) $\to P=[86.7\%, 11.7\%, 1.6\%, 0.03\%]$; $86.7+11.7=98.4\%\ge 90\% \implies$ nucleus shrinks to **`{A, B}`**.
* **(c) [4M · BTL5]:** Sweep `(T, top_p)` on Golden Set, log 5-category failures, lock `T=0.2, top_p=0.9, max_tokens=400` (clamped overrides) in `ADR-001`, set revisit trigger for `v0.3` RAG.

### Q3 · CO3 Scenario (15M): Cited Course RAG Service (`v0.3`)
* **(a) [5M · BTL3]:** `Q1=[1], Q2=[3], Q3=[none], Q4=[1,2]` at $k=3$: $\text{Hit Rate}@3 = \mathbf{0.75}$; $\text{MRR}@3 = \mathbf{0.583}$; graded `[2,0,1]` → $\text{DCG}@3 = 3.500$, $\text{IDCG}@3 = 3.631 \implies \text{NDCG}@3 = \mathbf{0.964}$.
* **(b) [6M · BTL4]:** Fix BM25 lexical trap with `all-MiniLM-L6-v2` (384-d) + Hybrid RRF; MongoDB (`content_sha`) + Chroma (`space="cosine"`, tune `ef_search`); refusal gate abstains on IPL query; inline `[S#]` citations.
* **(c) [4M · BTL5]:** Contrast MongoDB+Chroma vs. Atlas Vector Search / `pgvector` (no sync drift) and HNSW vs. IVF+PQ.
