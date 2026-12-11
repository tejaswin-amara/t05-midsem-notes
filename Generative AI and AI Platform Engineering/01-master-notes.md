# Generative AI and AI Platform Engineering — Complete Zero-to-Hero Visual Study Guide (CO1–CO3)

> **Built for Total Clarity & 45/45 Exam Mastery:** Every single topic from the official KL University Course Handout (**Lecture Sessions 1–15 & Skilling Sessions 1–18**), classroom decks (`CO1`, `Module II`, `5_6329888909257877242.pptx`), AND ALL **22 scenarios** in **`Question Bank for MidTerm (1).docx`** is explained from scratch in plain English with everyday analogies, native GitHub **Mermaid & ASCII diagrams**, step-by-step whiteboard numericals (BPE by hand, WordPiece, Bigrams, `fit_history` trimming, $O(T^2)$ chat cost, One-Hot / BoW / TF-IDF / Word2Vec CBOW & Skip-gram, Self-Attention matrices, Beam Search, Temperature/Top-$p$, LoRA, Chunk Count, Cosine Similarity, Hybrid RRF/Min-Max, Hit Rate, MRR, NDCG), verified Python/NumPy/Chroma code, and **3 × 15-mark scenario playbooks** for **Mon, Dec 14, 2026**.

---

## Handout & 22-Question MidTerm Bank Coverage Map

| Handout Sessions | CO | Official Topics & MidTerm Question Bank Patterns (Q1–Q22) |
| :--- | :---: | :--- |
| **L1–L5** *(S1–S6)* | **CO1** | AI → ML → DL → NLP → GenAI → Pre-trained → Foundation → LLMs (Q19) · Discriminative vs. Generative (ShopEase Q3, KisanMitra Q11) · CLIP ≠ Generative · Bigram Chain Rule (RailSaathi Q8, TripMate Q13) · Loss & Perplexity · Autoregression Consequences (**Sequential Cost, KV Cache, Exposure Bias, No Look-Ahead**) · Stateless Multi-Turn $O(T^2)$ Growth (`window=3` savings = `39.07%`, Q13) & **ClaimEase `fit_history` Trimming** (Q5) · Prompting (**Zero-Shot, Few-Shot, System+JSON Format**, Q11/Q13) · Closed API vs. Open-Weight & 7B/8B GPU/Phone Memory Math (Q1, Q5, Q11) · Hallucinations, Cutoffs, Fabricated Citations, Retries (Exp Backoff + Jitter, Q10), PII Hashing & OWASP LLM10 · **BPE by Hand** (Q1 `push/pop`, Q5 `claim`, Q11 `low`, Q19 `play </w>`) · **WordPiece Greedy Longest-Match + Pair Scoring** (JanSeva Q10) · SentencePiece · English vs. Hinglish / Hindi ($1.58\times$) / Telugu ($1.83\times$) Fertility & TPM Capacity Planning |
| **L6–L10** *(S7–S12)* | **CO2** | Embeddings, Weight Tying (`38.6M = 50,257 × 768`) & **5 Positional Encoding Methods** (Sinusoidal, Learned, Relative Bias, RoPE, ALiBi; CityCare Q12, EduTranslate Q14) · Why Transformers Replaced RNNs · Q, K, V Library Analogy & Scaled Dot-Product Attention by Hand (HealthFirst Q4 `"it"`, LexiSum Q6 `"tenant pays rent"`, Q18 `q=[1,0]`, Q20 `q=[1,1]`) · Why $\sqrt{d_k}$ Matters ($d_k=64$, Q2) · Causal Mask vs. Padding Mask & Teacher Forcing · MHA Shapes $(B,h,T,T)$ & $O(n^2)$ Score Count (`24,000² = 576M`) · Transformer Block (`MHA + FFN + Residual + LN`) & Full Model Params (`Vd + n_max·d + L·12d²`, Q14) · BERT (`110.1M`) vs. GPT (`124M`) vs. T5 (`222.9M`) · Decoding (**Greedy, Beam Search `B=2`, Temperature, Top-$k$, Top-$p$, exact HF warper order**, FoodDash Q9 `[2,1,0]`, BloomLens `[4,3,2,0]`) · Scaling ($C\approx 6ND$, Chinchilla vs. Llama) · Full FT vs. SFT vs. **PEFT / LoRA (`W + B·A`, `0.4%`) / QLoRA** · **Prompting vs. RAG vs. Fine-Tuning** · RLHF/PPO vs. DPO vs. RLAIF & `ADR-001` |
| **L11–L15** *(S13–S18)* | **CO3** | **Text Representations (Q22):** One-Hot Encoding, Bag of Words (BoW), TF-IDF & **Word2Vec (CBOW vs. Skip-gram Architectures)** + BoW Order Blindness · Dense Embeddings (`all-MiniLM-L6-v2` 384-d, `all-mpnet-base-v2` 768-d) vs. Sparse TF-IDF/BM25 (MediFind Q7 `"hyperglycaemia"` zero-overlap trap) · Cosine Similarity by Hand (`Q=[1,2,3]`, Q15) · **Hybrid Search** (Min-Max Normalized `α·dense + (1-α)·sparse` & **RRF**) · Document Ingestion, Metadata & **Overlapping Chunk-Count Formula** (`ceil((L-C)/(C-O))+1`, Q15) · Small-to-Big · MongoDB (`content_sha`) vs. Chroma (HNSW `space="cosine"`, default `"l2"`) vs. IVF vs. Atlas Vector Search / `pgvector` · End-to-End RAG Diagram (Q16), Citations, Refusal & 5 Failures · Isolated Retrieval Metrics (`Hit Rate@k`, `MRR`, `NDCG@k`, Q7/Q17) & Cross-Encoder Reranker vs. Raising $k$ |

---

# CO1 · Module I: Generative AI, Tokenization & API Engineering (15 Marks)

## 1. AI Hierarchy & Discriminative vs. Generative (ShopEase Q3 & Q19)

```mermaid
flowchart TD
    AI["Artificial Intelligence (AI)<br/>Any computer performing intelligent tasks"] --> ML["Machine Learning (ML)<br/>Learns statistical patterns from data"]
    ML --> DL["Deep Learning (DL)<br/>Multi-layer neural networks learning deep features"]
    DL --> NLP["Natural Language Processing (NLP)<br/>Working with human language"]
    DL --> GenAI["Generative AI (GenAI)<br/>Creates NEW text, code, images, audio, video"]
    GenAI --> FM["Pre-trained → Foundation Models → LLMs<br/>Pretrained once broadly; adapted to many tasks"]
```

* **Discriminative vs. Generative (ShopEase Q3):**
  * **Discriminative ($P(y\mid x)$ — Fixed Label):** Classifying a customer review as `Positive` / `Negative` or routing a query into 4 syllabus topics (fast, cheap, deterministic, easy to test).
  * **Generative ($P(x_t\mid x_{<t})$ — New Content):** Writing a new mobile phone product description or drafting a polite reply to an angry refund email.
* **Relationship (`Pre-trained → Foundation → LLM`, Q19):** Every LLM is a language-specialized **Foundation Model** (large self-supervised multi-task model), which is itself a **Pre-trained Model** (trained first on massive unlabeled data before downstream adaptation).
* **CLIP Distinction:** CLIP aligns images and text in a shared embedding space—it is **NOT generative** on its own.

---

## 2. Autoregressive Generation, Bigrams, Loss & Four Consequences

```mermaid
flowchart LR
    P["Context Tokens<br/>w_1 ... w_t"] --> M["Model Forward Pass"]
    M --> Z["Logits z (size |V|)"] --> SM["Softmax<br/>P(i) = exp(z_i)/sum exp(z_j)"] --> Pick["Decode next token w_{t+1}"]
    Pick -->|"Append & repeat until <EOS> or max_tokens"| P
```

* **Four Consequences of Autoregression (Official Slides):**
  1. **Sequential Cost:** $M$ output tokens require $M$ sequential forward passes (**output costs 3–5× input**, which runs in 1 parallel prefill pass!).
  2. **KV Cache:** Stores past Keys & Values so earlier prompt tokens aren't recomputed every decode step (**trades VRAM for speed**).
  3. **Exposure Bias:** Trained on ground-truth prefixes (teacher forcing), yet generates from its *own* past tokens—early errors snowball!
  4. **No Look-Ahead:** Once a token is emitted, the model cannot go back and revise it.
* **Bigram Chain Rule (MidTerm Q13 *TripMate*):** Corpus: `<s> book a flight </s>`, `<s> book a hotel </s>`, `<s> cancel a flight </s>`, `<s> book a cab </s>`.
  * Seen: $P(\text{"}\langle s\rangle\text{ book a flight }\langle/s\rangle\text{"}) = \frac{3}{4} \times 1 \times \frac{2}{4} \times 1 = \mathbf{0.375}$.
  * **Never-seen:** $P(\text{"}\langle s\rangle\text{ cancel a hotel }\langle/s\rangle\text{"}) = \frac{1}{4} \times 1 \times \frac{1}{4} \times 1 = \mathbf{0.0625 > 0}$! *Lesson:* Locally valid transitions yield fluent text with **zero factual grounding**!
* **Loss & Perplexity:** $\text{Loss} = -\log P(\text{correct token})$, $\text{Perplexity} = \exp(\text{average loss})$.

---

## 3. Dependencies (`v0.1`), GPU Memory Math, Prompting & Resilient Retries

* **Model Access & Memory Arithmetic (Q1, Q5, Q11):**
  * **Weights Memory = Parameters × Bytes/Param:** FP16 = `2 B`, INT4 = `0.5 B`.
  * **7B on 4 GB phone (Q11):** FP16 = `14 GB` (impossible); even INT4 = `3.5 GB` leaves no room for OS + KV cache + activations.
  * **7B on 16 GB campus GPU (Q1):** FP16 = `14 GB` (barely fits, only `2 GB` for KV cache → quantize to INT4 `3.5 GB` or use Closed API).
  * **8B on 24 GB hospital/insurer GPU (Q5 *ClaimEase*):** FP16 = `16 GB` (`8 GB` free) or INT4 = `4 GB` (`20 GB` free) — **recommended** when medical records require strict on-prem privacy!
  * **Knowledge Cutoff:** Neither closed nor open-weight models know *this semester's revised syllabus* without **RAG**!
* **Three Production Failure Classes (Q10 *JanSeva* + Chip Huyen Ch. 2):**
  1. **Factual Hallucination** (*"PM Digital Kisan 2.0"*): Self-delusion/snowballing + SFT knowledge mismatch → fix with RAG + abstention prompt.
  2. **Knowledge-Cutoff Error** (*last year's income limit*): Frozen weights → fix with RAG over live docs.
  3. **Fabricated Citation** (*`"G.O. Ms. No. 999"` not in context*): Unverified style imitation → fix with programmatic citation validator against retrieved MongoDB IDs + low $T$.
* **Prompting Techniques (Q11 *KisanMitra* & Q13 *TripMate*):**
  * **System Prompt** (sets persistent role, language, safety rules like *"never prescribe pesticide doses beyond ICAR guidelines"*) vs. **User Prompt** (the live query).
  * **Zero-Shot** (instructions only) · **Few-Shot** (1–3 input→output examples) · **System Prompt + Strict Output Format (JSON Schema)** — **most reliable** for converting `"Need a Hyd to Goa flight next Friday morning for 2"` into `{from, to, date, time_window, passengers}`!
* **Resilient `LLMProvider` Adapter:** Retry **ONLY timeouts, `HTTP 429`, `HTTP 5xx`** using **capped exponential backoff + jitter** (`wait = min(cap, base × 2^a) + jitter`; e.g., `base=2, cap=30, a=0..5 → 2, 4, 8, 16, 30, 30 = 90 s`; jitter stops thundering herds!). Fail fast on `400/401/403`. Keep secrets in `.env` (12-factor), hash logs `sha256(prompt)[:10]` for PII protection, and enforce `max_tokens` (**OWASP LLM10: Unbounded Consumption**).

---

## 4. Tokenization Step-by-Step (BPE, WordPiece, SentencePiece & Fertility)

| Algorithm | Vocabulary Strategy | Marker | `<unk>` | Models |
| :--- | :--- | :---: | :--- | :--- |
| **Byte-Level BPE** | **Bottom-up:** 256 raw UTF-8 bytes → merge **most frequent** adjacent pair | Leading space **`Ġ`** | **Zero `<unk>`** | **GPT-2 Small (`124M` tied, $|V|=50,257$)**, GPT-4o, Llama, Qwen, Gemma |
| **WordPiece** | **Bottom-up:** merge pair maximizing $\frac{\text{freq}(ab)}{\text{freq}(a)\cdot\text{freq}(b)}$; greedy longest-match-first | Continuation **`##`** | Emits **`[UNK]`** | **BERT (`110.1M`)**, DistilBERT, mBERT |
| **SentencePiece** | **Raw stream** (no whitespace pre-split); **Unigram** prunes **top-down** | Space **`▁`** (U+2581) | Viterbi + byte fallback | **T5 (`222.9M`)**, mT5, Flan-T5 |

* **Whiteboard BPE (Q1 *DSA Tutor* — `push:5, pushed:3, pushing:4, pop:6, popped:2, popping:3`):**
  * 5 merges (tie → first seen): `(p,u)→pu (12)` · `(pu,s)→pus (12)` · `(pus,h)→push (12)` · `(p,o)→po (11)` · `(po,p)→pop (11)`.
  * Unseen encodings: `pushes → ["push","e","s"]` · `popper → ["pop","p","e","r"]`!
  * *(Q19 `play:5, played:3, playing:2, player:4` with `</w>`: top pairs `(p,l)=14, (l,a)=14, (a,y)=14` → first merge `(p,l)→pl (14)`!)*
* **Whiteboard WordPiece (Q10 *JanSeva*):** `reapplying → ["re","##apply","##ing"]`, `aadhaar → ["[UNK]"]`. Scores: `(s,c) = 18/(30×120) = 0.0050` (#1) > `(h,e) = 50/(100×200) = 0.0025` (#2) > `(e,n) = 60/(200×150) = 0.0020` (#3) — **reverses plain BPE's raw-frequency order (`60 > 50 > 18`)!**
* **Multilingual Fertility:** English `~1.3 tok/word` (1B ASCII) & Romanised Hinglish tokenize compactly; **Hindi (`1.58×`)** & **Telugu (`1.83×`)** suffer 3-byte UTF-8 + agglutinative morphology + English corpus skew → **+83% cost, 83% faster context exhaustion, ~83% higher decode latency**.

---

## 5. Token Economics, History Trimming (`fit_history`) & $O(T^2)$ Chat Cost

* **ClaimEase `fit_history` Trace (MidTerm Q5):** Window `4,096`, `system=500`, `history=[900, 700, 1200, 800, 600]`, `question=150`, `max_output=800`.
  * Fixed = `500 + 150 + 800 = 1,450` (max history = `2,646`). Drop oldest `900` (`3,300 > 2,646`), drop `700` (`2,600 <= 2,646`) → **`kept = [1200, 800, 600]`**, **`used = 4,050`**, **`spare = 46`**!
  * Actual input = `3,250`, output = `400` @ `$0.40/$1.60 per M` → **`$0.00194/req`**, **`$38.80/day`**, **`$1,164/30 days`**. *Risk:* dropping Turn 1 loses claim ID/policy rules → fix with pinned summary/entity state!
* **TripMate Quadratic Growth (MidTerm Q13 — `k=10, m=300, system=500`, `for i in range(1, k+1)`):**
  * Full history: $\sum_{i=1}^{10}(500 + 300i) = 5,000 + 300\frac{10\times 11}{2} = \mathbf{21,500}$ tokens ($O(k^2)$!).
  * `window = 3`: turns sent `[1,2,3,3,3,3,3,3,3,3]` (sum `27`) → `5,000 + 8,100 = 13,100` tokens (**`39.07%` saving!**). Daily cost (2,000 sessions @ `$0.25/M`): **`$10.75/day` → `$6.55/day`**!
* **Max Sustainable RPM (Q10):** $\min(\text{RPM cap}, \lfloor \text{TPM} / \text{avg tok}\rfloor)$ → 60% EN (`800`) + 40% TE (`2,000`) = `1,280 tok/req` → `floor(40,000 / 1,280) = 31 RPM` (**cannot handle 35 RPM peak → HTTP 429!**).

---

# CO2 · Module II: Foundations of Generative Models (15 Marks)

## 1. Embeddings, Weight Tying & Five Positional Encoding Methods

* **Embeddings & Weight Tying:** Token ID selects one row of matrix $E \in \mathbb{R}^{|V|\times d}$ (context-free; Transformer layers make it contextual so `"river bank" ≠ "bank loan"`). **Weight tying** reuses $E^T$ as the output unembedding matrix—saving **`38.6M` parameters** (`50,257 × 768`) in GPT-2!
* **Why Transformers Replaced RNNs:** Parallel prompt processing + **$O(1)$ path length** between distant words (no decaying hidden state!).
* **5 Positional Encoding Methods (Official Slides):**
  1. **Sinusoidal** (fixed `sin`/`cos` waves — original Transformer; Q12/Q14 `PE(pos,0)=sin(pos), PE(pos,1)=cos(pos)`).
  2. **Learned Absolute** (trainable vector/position — BERT, GPT-2).
  3. **Relative Bias** (learned distance bias — T5).
  4. **RoPE** (rotates $q, k$ by position angle — Llama, Mistral, Qwen).
  5. **ALiBi** (subtracts linear distance penalty from scores — BLOOM, MPT).

---

## 2. Self-Attention, Whiteboard Drills & Masked NumPy Code

$$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}} + M\right)V, \qquad \text{MultiHead}(Q,K,V) = \text{Concat}(\text{head}_1,\dots,\text{head}_h)\,W_O$$

* **Q, K, V Library Analogy:** **Query ($Q=XW_Q$)** = your search slip (*"what I need"*) · **Key ($K=XW_K$)** = book spine label (*"what I advertise"*) · **Value ($V=XW_V$)** = content inside the book!
* **Why $\frac{1}{\sqrt{d_k}}$ ($d_k = 64$, Q2)?** Unit-variance $q, k$ yield $\text{Var}(q\cdot k) = 64$ (std `8`); large scores push softmax to `99.97%` (**saturation**) → **vanishing gradients** freeze training. Scaling restores unit variance!
* **Causal Mask ($M_{j>i}=-\infty$) vs. Padding Mask:** Causal mask enables parallel **teacher forcing** without peeking at future words (turns encoder into decoder). MHA score matrix shape **`(B, h, T, T)`** → **$O(n^2)$** (`24,000² = 576M` scores per layer/head in LexiSum Q6!). Real heatmaps show **previous-token heads** & **attention sinks** (`[CLS]`/tok 0); entropy $H=-\sum w_j\log w_j$.
* **Three Verified Question-Bank Attention Numericals ($d_k = 2, \sqrt{2} = 1.414$):**
  1. **HealthFirst Q4 (`"it"` $q=[1,1]$, `patient/medicine/prescribed` $K=[[1,0],[2,1],[0,1]], V=[[1,0],[0,1],[1,1]]$):** Raw `[1, 3, 1]` → Scaled `[0.707, 2.121, 0.707]` → Exp `[2.028, 8.342, 2.028]` (sum `12.398`) → Weights **`[0.164, 0.673, 0.164]`** (`medicine` wins **67.3%**!) → Output **`[0.328, 0.837]`**.
  2. **LexiSum Q6 (`"rent"` $q=[1,2]$, `tenant/pays/rent` $K=[[1,0],[0,1],[1,1]], V=[[2,0],[0,2],[1,1]]$):** Raw `[1, 2, 3]` → Scaled `[0.707, 1.414, 2.121]` → Exp `[2.028, 4.113, 8.342]` (sum `14.483`) → Weights **`[0.140, 0.284, 0.576]`** → Output **`[0.856, 1.144]`** (`tenant` lowest at 14.0%).
  3. **Q18 ($q=[1,0], k_1=[1,0], k_2=[0,1], v_1=[2,0], v_2=[0,2]$):** Raw `[1, 0]` → Scaled `[0.707, 0]` → Exp `[2.028, 1.000]` (sum `3.028`) → Weights **`[0.670, 0.330]`** → Output **`[1.340, 0.660]`**. *(Q20 $q=[1,1], v_1=[2,1], v_2=[1,3] \to$ Weights `[0.5, 0.5]`, Output **`[1.5, 2.0]`**.)*

```python
import numpy as np

def masked_attention(Q, K, V, causal=True):
    scores = (Q @ K.T) / np.sqrt(Q.shape[-1])
    if causal:
        scores = np.where(np.triu(np.ones_like(scores, dtype=bool), k=1), -1e9, scores)
    scores -= np.max(scores, axis=-1, keepdims=True)  # Shift-invariant stability
    W = np.exp(scores) / np.sum(np.exp(scores), axis=-1, keepdims=True)
    return W, W @ V
```

---

## 3. Transformer Block, Parameter Math, Three Families & Decoding

```text
x ──┬──► LN ──► Masked MHA (4d²: global token mixing) ──► (+) ──┬──► LN ──► FFN (8d²: 4d GELU / 8/3d SwiGLU) ──► (+)
    └──────────────────── Residual 1 ───────────────────────────┘    └──────────────── Residual 2 ─────────────────┘
```

* **Full Tied Model Params (Q14 *EduTranslate*):** $N \approx Vd + n_{\max}d + L\cdot 12d^2$ (`L=4, d=256, V=16000, n_max=256` → **`7,307,264` ~ 7.31M**).
* **3 Families (Verified HF Hub Specs):** **BERT (`110.1M`, Encoder, Bidirectional, MLM)** → classify/embeddings · **GPT-2 (`124M`, Decoder, Causal, CLM)** → chat/code, KV-cache · **T5 (`222.9M`, Enc–Dec, Cross-Attn, Span Corruption)** → translate/summarize.
* **Decoding Controls:**
  * **Greedy** (picks `argmax` — fast, can loop).
  * **Beam Search (`B` beams, e.g., `B=2`):** Tracks top $B$ partial sequences by sum of log-probs (+ length penalty) — great for translation/summarization, bland for creative chat (`The 0.6 / A 0.4 → A cat 0.20, The cat 0.18`).
  * **Hugging Face Exact Sampling Order (`do_sample=True`):** **`Temperature → TopH → TopK → TopP → MinP → Typical → Epsilon → Eta`** (`T=0.0` raises `ValueError` → use `do_sample=False`). `T=0` is **NOT** hallucination-free or bitwise-deterministic on hosted APIs!
  * **Task Defaults:** Code/math `T=0–0.2` · Q&A/summary `T=0.3–0.7` · Creative `T=0.8–1.2, top_p=0.9–0.95`. FoodDash `[2,1,0]`: `T=1 → [66.5%, 24.5%, 9.0%]`; `T=0.5 → [86.7%, 11.7%, 1.6%]`.

---

## 4. Scaling Laws, LoRA/QLoRA, Alignment & Prompting vs. RAG vs. FT

* **Compute & Scaling:** $C \approx 6ND$ FLOPs · Chinchilla $D \approx 20N$ vs. Llama inference-optimal (over-train smaller models).
* **Fine-Tuning & PEFT (Official Slides):** Full FT (updates all weights, high VRAM, forgetting risk) · SFT (instruction pairs, loss on response tokens) · **LoRA (`W_adapted = W + B·A`, $B: d\times r,\; A: r\times d,\; r\ll d$):** for $d=4096, r=8$, trains **`65,536`** params vs. **`16.8M`** (**`0.4%`**!). **QLoRA** runs LoRA atop a 4-bit quantized base model on 1 GPU!
* **Prompting vs. RAG vs. Fine-Tuning Decision Table:**

| Approach | Best When | Key Limitation |
| :--- | :--- | :--- |
| **Prompting / Few-Shot** | Quick, cheap **first attempt** (`ADR-001`) | Context-window & wording sensitivity |
| **RAG** | Fresh or private facts; **citations required** | Depends on retrieval recall/ranking |
| **Fine-Tuning (SFT / LoRA)** | Consistent style, format, formal tone, narrow task | Poor for injecting fast-changing facts |

* **Alignment:** Pre-train → SFT (fixes format/formal lecture tone, Q14) → **RLHF/PPO** (reward model + KL penalty; watch **reward hacking** & **sycophancy**) vs. **DPO** (direct preference loss, no reward model) vs. **RLAIF / Constitutional AI** (fixes safety/refusal boundaries, Q6).

---

# CO3 · Module III: Text Representations, Vector Stores & RAG (15 Marks)

## 1. One-Hot, BoW, TF-IDF & Word2Vec (CBOW vs. Skip-gram — MidTerm Q22!)

Suppose feedback docs are: `D1: "The teaching methodology is excellent."` · `D2: "The teaching methodology needs improvement."` · `D3: "The course content is excellent."` (9 unique vocab words: `[the, teaching, methodology, is, excellent, needs, improvement, course, content]`):
* **One-Hot Encoding** (`"excellent"` = `[0,0,0,0,1,0,0,0,0]`): Sparse length-$|V|$ vector; every pair of distinct words has dot product `0` (zero semantic similarity!).
* **Bag of Words (BoW):** Document word-count vector (`D1=[1,1,1,1,1,0,0,0,0]`). **TF-IDF** weights counts by $\text{IDF}=\ln(N/\text{df})$ to down-weight common words like `"the"`.
* **Two Limitations of One-Hot / BoW / TF-IDF:** (1) High-dimensional & sparse with zero synonym awareness; (2) **Completely order-blind** — `"The student teaches the teacher"` and `"The teacher teaches the student"` produce **identical** BoW and TF-IDF vectors! *(Fix: sequence-aware Transformer with positional encoding.)*
* **Word2Vec (Dense Semantic Embeddings — `"The student learns machine learning"`):**
  ```text
  CBOW (Context → Target):      [student, machine] ──► Hidden (avg emb) ──► Softmax ──► "learns"
  Skip-gram (Target → Context): ["learns"]         ──► Hidden (emb)     ──► Softmax ──► [student, machine]
  ```
  * **Fundamental Difference:** **CBOW** predicts the center target word from surrounding context (faster, smooths frequent words); **Skip-gram** predicts surrounding context from one target word (slower, excels on small corpora & **rare words**!).

---

## 2. Sparse BM25 vs. Dense Embeddings, Hybrid Search & Chunking Math

* **Dense Sentence-Transformers:** `all-MiniLM-L6-v2` (**22.7M, 384-d**) · `all-mpnet-base-v2` (**109.5M, 768-d**). Cosine Similarity: $\cos(\mathbf{u},\mathbf{v}) = \frac{\mathbf{u}\cdot\mathbf{v}}{\|\mathbf{u}\|\|\mathbf{v}\|}$.
  * **MediFind Q7 Trap:** On `"medicine for hyperglycaemia"`, **TF-IDF scores `0` on every chunk**, whereas dense cosine scores `D3 = 1.000` (#1) and `D2 = 0.936` (#2)! Conversely, sparse BM25 is essential for exact drug doses/ICD codes/G.O. numbers!
  * **Two Hybrid Blends:** Min-Max weighted `α·dense + (1-α)·sp_norm` (Q7 `α=0.6`: `D3=0.940 > D2=0.590 > D1=0.120 > D4=0.060`) OR **RRF** $\sum_r \frac{1}{60+\text{rank}_r(d)}$.
  * **Q15 Cosine Check (`Q=[1,2,3]`):** `D1=[2,3,4] → 0.993` (#1) > `D3=[1,2,2] → 0.980` (#2) > `D2=[1,0,1] → 0.756` (#3).
* **Overlapping Chunk-Count Formula (Q15):** $\text{Chunks} = \lceil \frac{L - C}{C - O} \rceil + 1$ (`L=1000, C=200, O=50` → **`7` chunks**; overlap protects facts on chunk boundaries; **Small-to-Big** embeds crisp small chunks and passes parent context).

## 3. Two Stores, HNSW vs. IVF, End-to-End RAG & Evaluation

```mermaid
flowchart LR
    Docs["Docs → Clean → Metadata (doc_id, content_sha)<br/>→ Overlapping Chunks"] --> Stores["MongoDB (System of Record)<br/>+ Chroma (HNSW space='cosine'!)"]
    Stores --> Ret["Hybrid Retrieve + Metadata Filter<br/>+ Optional Cross-Encoder Reranker"]
    Ret --> Gate{"Top sim >= threshold?"}
    Gate -- "No" --> Ref["Safe Refusal"]
    Gate -- "Yes" --> Gen["Grounded LLM Answer + [S#] Citations"]
```

* **Chroma HNSW Config:** `configuration={"hnsw": {"space": "cosine", "ef_construction": 200, "ef_search": 100, "max_neighbors": 16}}` (**default `space` is `"l2"`, ALWAYS set `"cosine"`**; `ef_search` editable post-creation!). Compare vs. **FAISS IVF** (`n_lists`, `nprobe`, +PQ, lower RAM) and unified **Atlas Vector Search** / **`pgvector`** (no dual-store sync drift).
* **5 Classic RAG Failures:** Retrieval miss · Lost-in-middle · Ungrounded gen · Missing refusal · MongoDB–Chroma sync drift.
* **Isolated Retrieval Metrics (Q7 & Q17):** $\text{Hit}@k$, $\text{MRR}=\frac{1}{|Q|}\sum\frac{1}{\text{rank}_{\text{first}}}$, $\text{DCG}@k=\sum_{i=1}^{k}\frac{2^{\text{rel}_i}-1}{\log_2(i+1)}$, $\text{NDCG}@k=\frac{\text{DCG}@k}{\text{IDCG}@k}$.
  * **Raising $k$** boosts **Recall / Hit Rate** (risks Lost-in-Middle & token bloat); **Cross-Encoder Reranker** scores `(query, chunk)` jointly to boost **MRR & NDCG**!

---

# KL University Mid-Term Scenario Playbook (3 × 15 Marks · CFAI Rubric)

### Q1 · CO1 (15M): Bilingual AI Tutor (*Ravi* Telugu $1.83\times$ & *Meera* English $1.0\times$)
* **(a) [6M · BTL3]:** 500 EN (`800+200 @ $2.50/$10 per M` = `$0.0040/call → $80/mo`) + 500 TE (`1,464+366 = 1,830 tok` = `$0.00732/call → $146.40/mo`) = **`$226.40/mo`** (+41.5% over naive `$160`). Peak 60 RPM TE = **`109,800 TPM > 100k`** → `HTTP 429`!
* **(b) [5M · BTL4]:** 3-byte UTF-8 + English-skewed BPE merges drive triple penalty. `LLMProvider` retries `429/5xx/timeout` via capped exp backoff + jitter, fails fast `400/401/403`, sets `max_tokens` (OWASP LLM10), logs `sha256(prompt)[:10]`, and trims chat via rolling summary (avoids `fit_history` Turn-1 loss).
* **(c) [4M · BTL5]:** Hybrid routing (local INT4 Ollama `3.5 GB` for routine/privacy queries; hosted API for complex reasoning), validated on fixed `v0.1` Golden Set.

### Q2 · CO2 (15M): BloomLens Attention, Decoding & Alignment (`ADR-001`)
* **(a) [5M · BTL3]:** `B=2, T=20, d=512, h=8`: $d_k=64$, score matrix `(2,8,20,20)` $O(T^2)$, 1 block $\approx 3.15\text{M}$ params. Justify $\sqrt{64}=8$ and causal mask $M_{j>i}=-\infty$.
* **(b) [6M · BTL4]:** Logits `A:4, B:3, C:2, D:0`, `top_p=0.90`: $T=1.0$ sum `1.522` → `[65.7%, 24.2%, 8.9%, 1.2%]` → nucleus **`{A, B, C}`**; $T=0.5$ sum `1.154` → `[86.7%, 11.7%, 1.6%, 0.03%]` → shrinks to **`{A, B}`**.
* **(c) [4M · BTL5]:** Sweep `(T, top_p)` on Golden Set, lock `ADR-001` (`T=0.2, top_p=0.9, max_tokens=400`); follow ladder: Prompt first → SFT/LoRA (`0.4%` params) for tone/format → DPO for safety/refusal.

### Q3 · CO3 (15M): Cited Course RAG Service (`v0.3`)
* **(a) [5M · BTL3]:** `Q1=[1], Q2=[3], Q3=[none], Q4=[1,2]` at $k=3$: $\text{Hit}@3 = \mathbf{0.75}$, $\text{MRR}@3 = \mathbf{0.583}$; graded `[2,0,1]` → $\text{DCG}@3=3.500 / \text{IDCG}@3=3.631 = \mathbf{0.964}$.
* **(b) [6M · BTL4]:** Fix BM25 zero-overlap trap with `all-MiniLM-L6-v2` (384-d) + Hybrid RRF/Min-Max; MongoDB (`content_sha`) + Chroma (`space="cosine"`); refusal gate abstains out-of-corpus; inline `[S#]` citation validator.
* **(c) [4M · BTL5]:** Contrast MongoDB+Chroma vs. Atlas Vector Search/`pgvector`, HNSW vs. IVF+PQ, and Cross-Encoder Reranker (lifts MRR/NDCG) vs. raising $k$ (lifts Recall/Hit Rate).
