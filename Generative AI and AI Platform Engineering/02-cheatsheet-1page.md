# Generative AI and AI Platform Engineering — 1-Page Exam-Morning Cheat Sheet (CO1–CO3)
**Exam:** Mon, Dec 14, 2026 · 10:00–11:30 AM · 45 Marks (3 × 15M Scenarios) · BTL3–5 Heavy

---

## CO1 · Generative AI & Tokenization (15M)
* **Hierarchy:** AI → ML → DL → NLP / GenAI → Foundation Models (LLMs). **CLIP** = multimodal embeddings (NOT generative).
* **Discriminative vs Generative:** $P(y\mid x)$ fixed deterministic label (fast/cheap for routing) vs $P(x_t\mid x_{<t})$ open-ended probabilistic.
* **Next-Token Math:** $P(i)=\frac{e^{z_i}}{\sum e^{z_j}}$ · $\text{Loss}=-\log P(\text{correct})$ · $\text{PPL}=\exp(\text{avg loss})$. Output costs 3–5× input (1 parallel prefill vs $M$ sequential decode passes).
* **Dependencies & Governance:** Closed API vs Open-Weight (Llama 3.2/Ollama) vs Fully Open. Hallucinations (Huyen Ch.2): **Self-delusion/snowballing** + **SFT knowledge mismatch**. Retry **only** `429/5xx/timeout` (exp backoff + jitter); fail fast `400/401/403`. 12-factor `.env` + 5 data classes (`Public/Internal/Personal/Sensitive/Secret`); hash logs `sha256[:10]`. Golden Set (`v0.1`) re-run every release.
* **Tokenizers (`B-W-S`):** **Byte-BPE** (`Ġ`, 256 bytes, 0 `<unk>`, GPT-2 Small = **124M**, $|V|=50,257$) · **WordPiece** (`##`, $\frac{f(ab)}{f(a)f(b)}$, `[UNK]`, BERT) · **SentencePiece** (`▁`, raw stream, Unigram top-down, T5).
* **Multilingual Fertility:** English ~1.3 tok/word (1B UTF-8); Hinglish ≈ English; **Hindi 1.58×**, **Telugu 1.83×** (3B UTF-8 + morphology + corpus skew → +83% cost/context/latency).
* **Economics:** $\text{In}+\text{Out}\le\text{Ctx}$ · $\text{Cost}=\frac{T_{\text{in}}}{10^6}P_{\text{in}}+\frac{T_{\text{out}}}{10^6}P_{\text{out}}$ · $\text{Peak TPM}=\text{RPM}(T_{\text{in}}+T_{\text{out}})$ · Always set `max_tokens` (**OWASP LLM10: Unbounded Consumption**).

---

## CO2 · Foundations of Generative Models (15M)
* **Pipeline:** Token Emb + Positional Emb (order-blind attention!) → $N\times$ Blocks → Final LN → $W_{\text{out}}$ → Logits.
* **Attention:** $\text{softmax}(\frac{QK^T}{\sqrt{d_k}}+M)V$ · $\sqrt{d_k}$ stops $\text{Var}=d_k$ saturation · Causal mask ($M_{j>i}=-\infty$) enables **teacher forcing** & turns encoder into decoder · Padding mask ignores pads · Watch **previous-token heads** & **attention sinks** (`[CLS]`/tok 0) · Entropy $H=-\sum w_j\log w_j$.
* **Shapes & Params:** $d_k=d/h$; MHA scores $(B,h,T,T)$ → **$O(T^2)$** · **1 Block $\approx 12d^2$ params** ($4d^2$ attn + $8d^2$ FFN: $4d$ GELU / $\frac{8}{3}d$ SwiGLU).
* **3 Families:** **BERT** (Enc, bidir, MLM → embeddings/classify) · **GPT** (Dec, causal, CLM → chat/code, KV-cache) · **T5** (Enc–Dec, cross-attn, span corruption → translate/summarize).
* **Decoding (`transformers` exact order):** `do_sample=True` → **`Temp → TopH → TopK → TopP → MinP → Typical → Epsilon → Eta`** (`T=0.0` raises `ValueError`, use `do_sample=False`). *Myth:* `T=0` is NOT hallucination-free or bitwise-deterministic on hosted APIs.
* **Scaling & Alignment:** $C\approx 6ND$ FLOPs · Chinchilla $D\approx 20N$ vs Llama inference-optimal · Pre-train → SFT → **RLHF/PPO** vs **DPO** (closed-form, no reward model) vs **RLAIF**. Lock defaults via **ADR-001** from Golden Set sweep.

---

## CO3 · Embeddings, Vector Stores & RAG (15M)
* **Sparse vs Dense:** BM25 (exact IDs, $k_1$/$b$; fails `"binary search overflow"` → `"stack overflow"`) vs Dense (`all-MiniLM-L6-v2` **22.7M, 384-d**; `all-mpnet-base-v2` **109.5M, 768-d**; cosine) → **Hybrid + RRF** ($\sum\frac{1}{60+\text{rank}}$).
* **Ingestion & Stores:** Clean → Metadata (`doc_id, content_sha, section, language`) → Overlapping chunks (*small-to-big*). **MongoDB** (system of record, idempotency) + **Chroma** (HNSW vector store). Awareness: **Atlas Vector Search** & **`pgvector`**.
* **ANN:** **HNSW (Chroma):** multi-layer graph; `configuration={"hnsw": {"space": "cosine", "max_neighbors": 16, "ef_construction": 100, "ef_search": 100}}` (**default `space` is `"l2"` — explicitly set `"cosine"`!** `ef_search` editable post-creation). **IVF (FAISS):** K-means `n_lists`, `nprobe`; lower RAM, +PQ.
* **RAG Refusal & 5 Failures:** Refusal gate (`sim < threshold`) + `[S#]` citations. Failures: Retrieval miss · Lost-in-middle · Ungrounded gen · Missing refusal · Mongo–Chroma sync drift.
* **Metrics (Measured Alone!):** $\text{Hit}@k$ · $\text{MRR}=\frac{1}{|Q|}\sum\frac{1}{\text{rank}_{\text{first}}}$ · $\text{DCG}@k=\sum_{i=1}^{k}\frac{2^{\text{rel}_i}-1}{\log_2(i+1)}$, $\text{NDCG}@k=\frac{\text{DCG}@k}{\text{IDCG}@k}$.
