# Generative AI and AI Platform Engineering — 1-Page Exam-Morning Cheat Sheet (CO1–CO3)
**Exam:** Mon, Dec 14, 2026 · 10:00–11:30 AM · 45 Marks (15/CO) · Descriptive

---

## CO1 · Generative AI & Tokenization (15M)
* **Hierarchy:** AI → ML → DL → NLP / GenAI → Foundation Models (LLMs).
* **Discriminative vs Generative:** Discriminative learns $P(y \mid x)$ (fixed label, deterministic, fast/cheap for classification). Generative learns $P(x)$ / $P(x_t \mid x_{<t})$ (open-ended, probabilistic). *CLIP = multimodal embeddings (NOT generative).*
* **Next-Token Softmax:** $P(x_{t+1}=i \mid x_{\le t}) = \frac{e^{z_i}}{\sum_j e^{z_j}}$. Output costs 3–5× input (1 parallel prefill vs $M$ sequential decode passes).
* **Models as Dependencies:**
  * *Closed API* (private weights/data, zero GPU ops) vs *Open-Weight* (downloadable weights, self-hosted, private training data) vs *Fully Open* (weights+code+data).
  * *Hallucination Hypotheses (Huyen Ch. 2):* (1) **Self-delusion/snowballing** (can't distinguish own tokens from user facts), (2) **SFT knowledge mismatch** (labelers teach bluffing).
  * *Adapter (`LLMProvider`)* + Retry **only** `429`/`5xx`/timeout with **exponential backoff + jitter**; fail fast on `400`/`401`/`403`. Hash prompts (`sha256[:10]`) in MongoDB logs.
  * *Golden Question Set (`v0.1`):* Fixed benchmark re-run across `v0.1 → v1.0`.
* **Tokenizers (`B-W-S`):**
  * **BPE / Byte-Level BPE (GPT-2/4o, Llama, Qwen):** Bottom-up, merges most frequent pair; 256 base bytes → **0 `<unk>`**; marker `Ġ`; GPT-2 $|V|=50,257$.
  * **WordPiece (BERT):** Bottom-up, maximizes $\frac{\text{freq}(ab)}{\text{freq}(a)\text{freq}(b)}$; continuation marker `##`; uses `[UNK]`.
  * **SentencePiece (T5/Flan-T5):** Raw stream (no whitespace pre-split); marker `▁`; **Unigram** = top-down pruning.
* **Telugu/Hindi Fertility:** 3-byte UTF-8 + fewer corpus merges → **Telugu $1.83\times$, Hindi $1.58\times$** (GPT-4o) = triple hit on cost, context window, latency.
* **Token Math:** $\text{In}+\text{Out} \le \text{Context}$ · $\text{Cost} = \frac{T_{\text{in}}}{10^6}P_{\text{in}} + \frac{T_{\text{out}}}{10^6}P_{\text{out}}$ · $\text{Peak TPM} = \text{RPM}(T_{\text{in}}+T_{\text{out}})$ · Always set `max_tokens` (**OWASP LLM10**).

---

## CO2 · Foundations of Generative Models (15M)
* **Pipeline:** Token Emb $E$ + Positional Emb $P$ (needed because self-attention is order-blind) → $N\times$ Blocks → Unembedding $W_{\text{out}}$ → Logits.
* **Scaled Dot-Product Attention:**
  $$\text{Attention}(Q,K,V)=\text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}}+M\right)V, \qquad H(w)=-\sum_j w_j\log w_j$$
  * Why $\sqrt{d_k}$? $\text{Var}(q\cdot k)=d_k$ → without scaling, softmax saturates & gradients vanish.
  * **Causal Mask ($M$):** Upper triangle ($j>i$) set to $-\infty$ (`-1e9`) → turns encoder into decoder.
  * **MHA Shapes:** $d_k = d_{\text{model}}/h$; score matrix $(B, h, T, T)$ → **$O(T^2)$** in sequence length; concat + $W_O$ preserves $(B, T, d_{\text{model}})$.
* **Transformer Block (Pre-Norm):** `x + MHA(LN(x))` (global mixing) → `x + FFN(LN(x))` (position-wise capacity). Residuals prevent vanishing gradients.
* **3 Families:** **BERT** (Encoder-only, bidirectional, MLM → embeddings/classification) · **GPT** (Decoder-only, causal, CLM → generation) · **T5** (Encoder–Decoder, cross-attention, span corruption → translation/seq2seq).
* **Decoding Order (`transformers`):** `do_sample=True` → `Temperature` ($(z-\max z)/T$, shift-invariant) → `top_k` → `top_p` (nucleus, adaptive to entropy). `T=0.0` raises `ValueError` (use `do_sample=False`). *Myth:* `T=0` is greedy, NOT hallucination-free or guaranteed deterministic on hosted APIs.
* **Scaling & Alignment:** Chinchilla training-optimal **$D \approx 20N$**; Llama inference-optimal = over-train smaller models. Lifecycle: Pre-train → SFT → **RLHF/PPO** (reward model + RL) vs **DPO** (closed-form, no reward model, lower VRAM) vs **RLAIF**.
* **`ADR-001` (`v0.2`):** Sweep `(T, top_k, top_p)` on Golden Set → count failures (Hallucination, Repetition Loop, Format Violation, Truncation, Drift) → lock clamped defaults with evidence.

---

## CO3 · Embeddings, Vector Stores & RAG (15M)
* **Sparse vs Dense:** **TF-IDF / BM25** (exact keywords/acronyms, term-freq saturation + length norm; fails on lexical mismatch like `"binary search overflow"` → `"stack overflow"`). **Dense** (`all-MiniLM-L6-v2`, cosine sim $\frac{u\cdot v}{\|u\|\|v\|}$) captures meaning. **Hybrid + RRF** combines both.
* **Ingestion:** Extract → Clean → Metadata (`doc_id`, `content_sha`, `section`, `language`) → **Overlapping Chunks** (size chosen by measurement; *small-to-big* decouples retrieval chunk from prompt window).
* **Two Stores, Two Jobs:** **MongoDB** = System of Record (canonical docs, profiles, audit, idempotent re-ingestion) · **Chroma** = Vector Store (HNSW embeddings). Awareness: **Atlas Vector Search** (`$vectorSearch`, $\le 8192$ dims) & **`pgvector`** (HNSW/IVFFlat in Postgres).
* **ANN Indexes:**
  * **HNSW (Chroma):** Multi-layer graph; `space` (`cosine`), `M`/`max_neighbors`, `ef_construction`, `ef_search` (↑`ef_search` = ↑recall, ↑latency; high RAM).
  * **IVF (FAISS):** K-means clusters (`n_lists`, `nprobe`; ↑`nprobe` = ↑recall, scans more clusters; lower RAM, pairs with PQ).
* **RAG Pipeline & Refusal:** Query → Retrieve top-$k$ → **Refusal Gate** (if top sim < threshold, abstain!) → Construct context + `[S#]` citations → Grounded generation.
* **5 RAG Failures:** Retrieval miss · Lost-in-the-middle/truncation · Ungrounded generation · Missing refusal · MongoDB/Chroma sync drift.
* **Retrieval Metrics (Measured Alone!):**
  * **Hit Rate@$k$:** $\frac{\text{\# queries with } \ge 1 \text{ hit in top-}k}{|Q|}$
  * **MRR:** $\frac{1}{|Q|}\sum \frac{1}{\text{rank}_{\text{first hit}}}$ *(0 if miss)*
  * **NDCG@$k$:** $\text{DCG}@k = \sum_{i=1}^{k}\frac{2^{\text{rel}_i}-1}{\log_2(i+1)}$, $\text{NDCG}@k = \frac{\text{DCG}@k}{\text{IDCG}@k}$
