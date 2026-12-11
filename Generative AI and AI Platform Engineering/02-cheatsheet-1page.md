# Generative AI and AI Platform Engineering — 1-Page Exam-Morning Cheat Sheet (CO1–CO3)
**Exam:** Mon, Dec 14, 2026 · 10:00–11:30 AM · 45 Marks (3 × 15M Scenarios) · 22-Question Bank Calibrated

---

## CO1 · Generative AI, Tokenization & API Engineering (15M)
* **Hierarchy & CLIP:** AI → ML → DL → NLP/GenAI → Pre-trained → Foundation → LLMs. **CLIP** = embeddings (**NOT** generative). Discriminative $P(y\mid x)$ (fixed label) vs Generative $P(x_t\mid x_{<t})$ (new content).
* **Autoregression & Bigrams:** 4 Consequences: **Sequential Cost** (out 3–5× in), **KV Cache** (RAM for speed), **Exposure Bias** (snowballing), **No Look-Ahead**. Bigram unseen `"cancel a hotel"` = `0.0625 > 0` explains fluent ungrounded text! $\text{Loss}=-\log P$, $\text{PPL}=\exp(\text{avg loss})$.
* **Dependencies, Memory & Prompting:** 7B FP16 = `14 GB` (OOM on 4 GB phone; tight on 16 GB GPU → INT4 `3.5 GB`); 8B on 24 GB GPU = `16 GB` FP16 / `4 GB` INT4 (private!). Failures: Hallucination, Cutoff, Fabricated Citation. Retry **only** `429/5xx/timeout` via `min(cap, base*2^a) + jitter`; fail fast `400/401/403`; hash logs `sha256[:10]`; `max_tokens` (**OWASP LLM10**). Prompting: Zero-Shot < Few-Shot < **System + JSON Schema**.
* **Tokenizers (`B-W-S`):** **Byte-BPE** (`Ġ`, 0 `<unk>`, GPT-2 `124M`, $|V|=50,257$) · **WordPiece** (`##`, `[UNK]`, BERT `110.1M`, merges max $\frac{f(ab)}{f(a)f(b)}$) · **SentencePiece** (`▁`, Unigram top-down, T5 `222.9M`). Fertility: EN `~1.3`, Hinglish ≈ EN, **HI `1.58×`**, **TE `1.83×`** (+83% cost/ctx/latency).
* **Chat Growth & Trimming:** Stateless chat = **$O(k^2)$** (`TripMate` 10 turns `21,500` vs `window=3` `13,100` = **`39.07%`** saved!). `ClaimEase fit_history` drops oldest turns → risk of losing Turn-1 policy/claim ID → use pinned summary! $\text{Max RPM}=\min(\text{RPM cap},\lfloor\text{TPM}/\text{avg tok}\rfloor)$.

---

## CO2 · Foundations of Generative Models (15M)
* **Embeddings & 5 Pos Encodings:** Weight tying saves `38.6M` (`50,257×768`). 5 methods: **Sinusoidal**, **Learned**, **Relative Bias (T5)**, **RoPE (Llama/Qwen)**, **ALiBi (BLOOM)**. Transformers beat RNNs via parallelism + $O(1)$ path length.
* **Attention:** $\text{softmax}(\frac{QK^T}{\sqrt{d_k}}+M)V$ · $\sqrt{d_k}$ stops $\text{Var}=d_k$ saturation · Causal mask enables **teacher forcing** · Scores $(B,h,T,T)$ → **$O(n^2)$** (`24,000²=576M`) · **Block $\approx 12d^2$**; Full tied $\approx Vd + n_{\max}d + L\cdot 12d^2$.
* **3 Families:** **BERT** (`110.1M`, Enc/MLM → classify/emb) · **GPT** (`124M`, Dec/CLM → chat/code) · **T5** (`222.9M`, Enc–Dec → translate/summarize).
* **Decoding:** Greedy · **Beam Search (`B` beams)** (translation/summary, bland for chat) · **HF Exact Sampling Order (`do_sample=True`):** **`Temp → TopH → TopK → TopP → MinP → Typical → Epsilon → Eta`** (`T=0.0` raises `ValueError` → `do_sample=False`). `T=0` is NOT hallucination-free or bitwise-deterministic!
* **Scaling, LoRA & Alignment:** $C\approx 6ND$ · Chinchilla $D\approx 20N$ vs Llama inference-optimal · **LoRA (`W+B·A`)**: `65,536` vs `16.8M` = **`0.4%`** (`d=4096, r=8`); **QLoRA** = LoRA on 4-bit base · **Ladder:** Prompt first → RAG (fresh/private facts) → SFT/LoRA (style/format) → RLHF/PPO vs DPO (safety/refusal; watch reward hacking & sycophancy); lock in **`ADR-001`**.

---

## CO3 · Text Representations, Vector Stores & RAG (15M)
* **Traditional Text & Word2Vec (Q22):** **One-Hot** (orthogonal, dot=`0`), **BoW** & **TF-IDF** ($\text{idf}=\ln(N/\text{df})$) are **order-blind** (`"student teaches teacher"` = `"teacher teaches student"`!). **Word2Vec:** **CBOW** (context → target; faster, frequent words) vs **Skip-gram** (target → context; better on small data & rare words!).
* **Sparse vs Dense & Hybrid:** BM25 wins exact drug/error codes, scores **0** on zero-overlap synonyms (`"hyperglycaemia"`). Dense (`all-MiniLM-L6-v2` 384-d; `all-mpnet-base-v2` 768-d; $\cos=\frac{u\cdot v}{\|u\|\|v\|}$). **Hybrid:** Min-Max `α·dense+(1-α)·sp_norm` OR **RRF** ($\sum\frac{1}{60+\text{rank}}$).
* **Chunking & Stores:** $\text{Chunks}=\lceil\frac{L-C}{C-O}\rceil+1$ (`1000, C=200, O=50` → **7 chunks**; *small-to-big*). **MongoDB** (`content_sha`) + **Chroma** (HNSW `space="cosine"`, **default `"l2"`!**, `max_neighbors=16`, `ef_construction=100`, `ef_search=100` editable). **IVF** (`n_lists, nprobe`, +PQ); **Atlas Vector Search / `pgvector`** avoid sync drift.
* **Refusal, 5 Failures & Metrics:** Gate (`sim < threshold`) + `[S#]` citations. Failures: Retrieval miss · Lost-in-middle · Ungrounded gen · Missing refusal · Sync drift. $\text{Hit}@k$ · $\text{MRR}$ · $\text{NDCG}@k$. **Raise $k$** → ↑Recall/Hit Rate; **Cross-Encoder Reranker** → ↑MRR/NDCG!
