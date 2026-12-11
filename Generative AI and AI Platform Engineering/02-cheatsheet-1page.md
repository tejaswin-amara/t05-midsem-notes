# Generative AI and AI Platform Engineering — 1-Page Exam-Morning Cheat Sheet (CO1–CO3)
**Exam:** Mon, Dec 14, 2026 · 10:00–11:30 AM · 45 Marks (3 × 15M Scenarios) · MidTerm Question Bank Calibrated

---

## CO1 · Generative AI, Tokenization & API Engineering (15M)
* **Hierarchy:** AI → ML → DL → NLP / GenAI → Pre-trained → Foundation Models → LLMs. **CLIP** = multimodal embeddings (**NOT** generative).
* **Discriminative vs Generative:** $P(y\mid x)$ fixed label (review sentiment, topic router) vs $P(x_t\mid x_{<t})$ open-ended (product copy, polite email reply).
* **Next-Token & Bigram:** $P(w_2\mid w_1)=\frac{c(w_1 w_2)}{c(w_1)}$ (unseen `"cancel a hotel"` > 0 explains fluent ungrounded text!) · Softmax $P(i)=\frac{e^{z_i}}{\sum e^{z_j}}$ · $\text{Loss}=-\log P$ · $\text{PPL}=\exp(\text{avg loss})$. Output = 3–5× input (1 parallel prefill vs $M$ sequential decode passes).
* **Dependencies & 7B Memory:** 7B @ FP16 (`2 B/param`) = **14 GB** weights alone (OOM on 4 GB phone; tight on 16 GB GPU → INT4 `3.5 GB`). Neither closed nor open knows new syllabus (cutoff → RAG!). Failures: Hallucination (self-delusion + SFT mismatch), Cutoff, Fabricated Citation. Retry **only** `429/5xx/timeout` via `min(cap, base*2^a) + jitter`; fail fast `400/401/403`. Hash logs `sha256[:10]`; set `max_tokens` (**OWASP LLM10**).
* **Tokenizers (`B-W-S`):**
  * **Byte-BPE** (`Ġ`, 256 bytes, 0 `<unk>`, GPT-2 Small **124M**, $|V|=50,257$): merges highest raw weighted pair.
  * **WordPiece** (`##`, `[UNK]`, BERT): greedy longest-match-first; merges highest $\frac{\text{freq}(ab)}{\text{freq}(a)\text{freq}(b)}$!
  * **SentencePiece** (`▁`, raw stream, Unigram top-down, T5).
* **Multilingual Fertility & Economics:** English ~1.3 tok/word (1B ASCII); Hinglish ≈ English; **Hindi 1.58×**, **Telugu 1.83×** (3B UTF-8 + morphology → +83% cost/ctx/latency). Stateless chat input grows **$O(T^2)$**! $\text{Cost}=\frac{T_{\text{in}}}{10^6}P_{\text{in}}+\frac{T_{\text{out,act}}}{10^6}P_{\text{out}}$ · $\text{Max RPM}=\min(\text{RPM cap},\lfloor\text{TPM}/\text{avg tok}\rfloor)$.

---

## CO2 · Foundations of Generative Models (15M)
* **Why Transformers Beat RNNs:** Parallel training + $O(1)$ long-range path length. **Positional Encoding** (`sin`/`cos`, learned, RoPE) needed because self-attention is order-blind.
* **Attention:** $\text{softmax}(\frac{QK^T}{\sqrt{d_k}}+M)V$ · $\sqrt{d_k}$ stops $\text{Var}=d_k$ softmax saturation · Causal mask ($M_{j>i}=-\infty$) enables **teacher forcing** · Padding mask ignores pads · Previous-token heads & attention sinks · Entropy $H=-\sum w_j\log w_j$.
* **Shapes & Full Params:** $d_k=d/h$; MHA scores $(B,h,T,T)$ → **$O(n^2)$** (`24,000² = 576M`!). 1 Block $\approx 12d^2$ ($4d^2$ attn + $8d^2$ FFN); Full Model (tied) $\approx Vd + n_{\max}d + L\cdot 12d^2$.
* **3 Families:** **BERT** (Enc/MLM → classify/embeddings) · **GPT** (Dec/CLM → replies/code, KV-cache) · **T5** (Enc–Dec/cross-attn → translate/summarize).
* **Decoding (`transformers` exact order):** `do_sample=True` → **`Temp → TopH → TopK → TopP → MinP → Typical → Epsilon → Eta`** (`T=0.0` raises `ValueError` → `do_sample=False`). Lower $T$ sharpens peak (`[2,1,0]`: `66.5%→86.7%`); `T=0` is NOT hallucination-free or bitwise-deterministic on hosted APIs.
* **Scaling & Alignment:** $C\approx 6ND$ · Chinchilla $D\approx 20N$ vs Llama inference-optimal · Try **Prompting first**, then **SFT** (format/formal tone), then **RLHF/PPO vs DPO** (safety/refusal boundaries); lock defaults in **`ADR-001`**.

---

## CO3 · Embeddings, Vector Stores & RAG (15M)
* **Sparse vs Dense:** **TF-IDF** ($\text{idf}=\ln(N/\text{df})$) / **BM25** wins exact IDs/drug codes, scores **0** on zero-overlap synonyms (*"hyperglycaemia"* vs *"high blood sugar"*). **Dense** (`all-MiniLM-L6-v2` 22.7M/384-d; `all-mpnet-base-v2` 109.5M/768-d; $\cos=\frac{u\cdot v}{\|u\|\|v\|}$) captures meaning. **Hybrid:** Min-Max blend $\alpha\cdot\text{dense}+(1-\alpha)\cdot\text{sp\_norm}$ OR **RRF** ($\sum\frac{1}{60+\text{rank}}$).
* **Chunking & Stores:** $\text{Chunks}=\lceil\frac{L-C}{C-O}\rceil+1$ (`1000` words, `C=200, O=50` → **7 chunks**; *small-to-big*). **MongoDB** (`content_sha` idempotency) + **Chroma** (HNSW `space="cosine"`, **default `"l2"`!**, `max_neighbors=16`, `ef_construction=100`, `ef_search=100` editable). **IVF** (`n_lists`, `nprobe`, +PQ); **Atlas Vector Search** / **`pgvector`** avoid sync drift.
* **RAG Refusal, 5 Failures & Metrics:** Refusal gate (`sim < threshold`) + `[S#]` citations. Failures: Retrieval miss · Lost-in-middle · Ungrounded gen · Missing refusal · Sync drift. $\text{Hit}@k$ · $\text{MRR}=\frac{1}{|Q|}\sum\frac{1}{\text{rank}_{\text{first}}}$ · $\text{DCG}@k=\sum_{i=1}^{k}\frac{2^{\text{rel}_i}-1}{\log_2(i+1)}$, $\text{NDCG}@k=\frac{\text{DCG}@k}{\text{IDCG}@k}$. **Raise $k$** → ↑Recall/Hit Rate; **Cross-Encoder Reranker** → ↑MRR/NDCG!
