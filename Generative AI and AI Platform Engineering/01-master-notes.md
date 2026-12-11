# Generative AI and AI Platform Engineering — Complete Zero-to-Hero Visual Study Guide (CO1–CO3)

> **Built for Total Clarity & 45/45 Exam Mastery:** Every topic from the official KL University Course Handout (**Lecture Sessions 1–15 & Skilling Sessions 1–18**) AND the official **`Question Bank for MidTerm (1).docx`** (all 21 scenarios) is explained from scratch in plain English with everyday analogies, native GitHub **Mermaid & ASCII diagrams**, step-by-step whiteboard numericals (BPE by hand, WordPiece scoring, Bigram probability, Attention matrices, TF-IDF + Hybrid Search, Chunk Count, Cosine Similarity, Hit Rate, MRR, NDCG), verified Python/NumPy/Chroma code, and full **15-mark scenario playbooks** for **Mon, Dec 14, 2026**.

---

## Handout & Mid-Term Question Bank Coverage Map

| Handout Sessions | CO | Core Topics & Mid-Term Question Bank Patterns Covered |
| :--- | :---: | :--- |
| **L1–L5** *(S1–S6)* | **CO1** | AI → ML → DL → NLP → GenAI → Foundation Models · Discriminative vs. Generative (ShopEase) · CLIP ≠ Generative · Bigram Next-Word Chain Rule (RailSaathi, TripMate) · Loss & Perplexity · Prefill vs. Decode (3–5× output cost) · Stateless Multi-Turn $O(T^2)$ Token Growth & Context Overflow (ClaimEase, DSA Tutor) · Open-Weight vs. Closed API & 7B Memory Math · Hallucinations, Cutoffs, Retries (Exp Backoff + Jitter), PII Hashing & OWASP LLM10 · **BPE Merges by Hand** (`push/pop`, `claim`, `low`, `play`) · **WordPiece Greedy Longest-Match + Pair Scoring** (JanSeva) · SentencePiece · English vs. Hinglish / Hindi ($1.58\times$) / Telugu ($1.83\times$) Fertility & TPM Capacity Planning |
| **L6–L10** *(S7–S12)* | **CO2** | Autoregressive Pipeline, Embeddings & Sinusoidal/Learned/RoPE Positional Encoding (CityCare, EduTranslate) · Why Transformers Replaced RNNs/LSTMs · Q, K, V Library Analogy & Scaled Dot-Product Attention by Hand (`stack pops top`, HealthFirst `"it"`, LexiSum `"tenant pays rent"`, `q=[1,0]`, `q=[1,1]`) · Why $\sqrt{d_k}$ Matters ($d_k=64$) · Causal Mask vs. Padding Mask & Teacher Forcing · Multi-Head Attention Shapes $(B,h,T,T)$ & $O(n^2)$ Score Count (`24,000² = 576M`) · Transformer Block (`MHA + FFN + Residual + Pre-Norm LN`) & Full Model Parameter Count (`V·d + n_max·d + L·12d²`) · BERT vs. GPT vs. T5 · Decoding (`Temperature`, `Top-k`, `Top-p`, exact HF warper order, FoodDash logits `[2,1,0]`, BloomLens `[4,3,2,0]`) · Scaling ($C\approx 6ND$, Chinchilla vs. Llama) · Pre-train → SFT → RLHF/DPO & `ADR-001` |
| **L11–L15** *(S13–S18)* | **CO3** | Dense Embeddings vs. Sparse TF-IDF/BM25 (MediFind `"hyperglycaemia"` zero-overlap trap & `"binary search overflow"`) · Cosine Similarity by Hand (`Q=[1,2,3]` vs. `D1, D2, D3`) · **Hybrid Search** (Min-Max Normalized `α·dense + (1-α)·sparse` & **RRF**) · Document Ingestion, Metadata & **Overlapping Chunk-Count Formula** (`ceil((L-C)/(C-O))+1`) · Small-to-Big Chunking · MongoDB (System of Record, `content_sha`) vs. Chroma (HNSW `space="cosine"`, default `"l2"`) vs. IVF vs. Atlas Vector Search / `pgvector` · End-to-End RAG Diagram, Citations, Unsupported-Question Refusal & 5 Classic Failures · Isolated Retrieval Evaluation (`Hit Rate@k`, `MRR`, `NDCG@k`) · Cross-Encoder Reranker vs. Raising $k$ |

---

# CO1 · Module I: Generative AI, Tokenization & API Engineering (15 Marks)

## 1. The Big Picture: AI Hierarchy & Discriminative vs. Generative

Think of two assistants working at an online store (**ShopEase**):
* **Assistant A (Discriminative AI — The Sorter):** Reads a customer review and stamps it `Positive` or `Negative`. It learns a **decision boundary** between fixed classes: $P(y \mid x)$. It is fast, cheap, deterministic, and easy to test.
* **Assistant B (Generative AI — The Writer):** Reads *"Draft a polite reply to an angry refund email"* or *"Write a product description for a new phone"* and **generates brand-new text token-by-token**. It learns the **data distribution** itself: $P(x)$ or $P(x_t \mid x_{<t})$.

```mermaid
flowchart TD
    AI["Artificial Intelligence (AI)<br/>Any computer performing intelligent tasks"] --> ML["Machine Learning (ML)<br/>Learns statistical patterns from data"]
    ML --> DL["Deep Learning (DL)<br/>Multi-layer neural networks learning deep features"]
    DL --> NLP["Natural Language Processing (NLP)<br/>Understanding & generating human language"]
    DL --> GenAI["Generative AI (GenAI)<br/>Generates NEW text, code, images, audio, video"]
    GenAI --> FM["Pre-trained → Foundation Models → LLMs<br/>Pretrained once on broad data; adapted to many tasks"]
```

* **Relationship Between Pre-trained Model, Foundation Model & LLM (MidTerm Q19):**
  * A **Pre-trained Model** is any model trained first on a large dataset before downstream use.
  * A **Foundation Model** is a *large-scale* pre-trained model trained via self-supervision on broad data that adapts across many tasks (text, vision, audio).
  * A **Large Language Model (LLM)** is a *text/language-specialized* Foundation Model (usually a deep Transformer) trained to predict tokens.
* **CLIP Distinction:** Multimodal embedding models like **CLIP** align images and text into one shared vector space for search/classification—they are **NOT generative** on their own, though they act as vision encoders inside multimodal LLMs.

---

## 2. How LLMs Generate Text: Bigrams, Chain Rule, Softmax & Perplexity

An LLM does **not** plan an entire essay in secret and type it out. It predicts **one token at a time** based on everything before it (**autoregressive generation**):

```mermaid
flowchart LR
    P["Context Tokens<br/>w_1 ... w_t"] --> M["Model Forward Pass"]
    M --> Z["Logits z (raw scores<br/>for every token in V)"]
    Z --> SM["Softmax<br/>P(i) = exp(z_i) / sum exp(z_j)"]
    SM --> Pick["Decode / Sample<br/>next token w_{t+1}"]
    Pick -->|"Append & repeat until <EOS> or max_tokens"| P
```

### Bigram Probability & Chain Rule (Worked Example — MidTerm Q13 *TripMate*)
Suppose a tiny chatbot trains on 4 sentences:
`<s> book a flight </s>` · `<s> book a hotel </s>` · `<s> cancel a flight </s>` · `<s> book a cab </s>`

Using $P(w_2 \mid w_1) = \frac{\text{count}(w_1\,w_2)}{\text{count}(w_1)}$ and the **Chain Rule** $P(w_1,\dots,w_n) = \prod_{t=1}^{n} P(w_t \mid w_{<t})$:
1. $P(\text{book}\mid\langle s\rangle) = \frac{3}{4} = 0.75$ · $P(\text{a}\mid\text{book}) = \frac{3}{3} = 1.0$ · $P(\text{flight}\mid\text{a}) = \frac{2}{4} = 0.50$ · $P(\langle/s\rangle\mid\text{flight}) = \frac{2}{2} = 1.0$.
2. **Seen sentence:** $P(\text{"}\langle s\rangle\text{ book a flight }\langle/s\rangle\text{"}) = 0.75 \times 1.0 \times 0.50 \times 1.0 = \mathbf{0.375}$.
3. **NEVER-seen sentence (`<s> cancel a hotel </s>`):**
   $P(\text{cancel}\mid\langle s\rangle) = \frac{1}{4} = 0.25$ · $P(\text{a}\mid\text{cancel}) = \frac{1}{1} = 1.0$ · $P(\text{hotel}\mid\text{a}) = \frac{1}{4} = 0.25$ · $P(\langle/s\rangle\mid\text{hotel}) = \frac{1}{1} = 1.0$.
   Total probability $= 0.25 \times 1.0 \times 0.25 \times 1.0 = \mathbf{0.0625 > 0}$!
   > **Deep Insight:** Even though `"cancel a hotel"` NEVER appeared in training, combining locally valid pairs gives it a positive probability! That is the exact mathematical root of why LLMs produce **grammatically fluent text that is NOT grounded in facts**!

* **Cross-Entropy Loss & Perplexity:**
  $$\text{Loss} = -\log P(\text{correct token}), \qquad \text{Perplexity} = \exp(\text{average loss})$$
  *Intuition:* Perplexity = effective "branching factor" of the model's confusion (`PPL = 1` means 100% certain; `PPL = 10` means as unsure as rolling a 10-sided die).
* **Why Output Tokens Cost 3×–5× Input Tokens:** Reading 1,000 input tokens happens **in parallel in ONE GPU prefill pass** (populating the KV Cache); generating 200 output tokens requires **200 sequential decode passes**, reloading all model weights from GPU HBM every single token!

---

## 3. Models as Software Dependencies (`v0.1`), Memory Math & Failure Taxonomy

| Model Type | Examples | Hardware & Data Control | Trade-Offs |
| :--- | :--- | :--- | :--- |
| **Closed API** | GPT-4o, Claude, Gemini | Zero GPU ops; weights & training data private | Instant launch, frontier quality, pay-per-token; lock-in & external data governance (DPDP) |
| **Open-Weight** | Llama 3.2, Qwen, Gemma | Download weights, self-host (Ollama/vLLM); training data private | Full privacy, predictable GPU cost; you manage GPUs, quantization & licenses |
| **Fully Open** | OLMo, Pythia | Weights, code **and** training dataset public | Maximum auditability & scientific reproducibility |

### Quick GPU/Phone Memory Check (MidTerm Q1 & Q11)
* **Rule:** At FP16/BF16 (**2 bytes/param**), a **7-billion-parameter (7B)** model needs **$7 \times 10^9 \times 2\text{ B} = \mathbf{14\text{ GB}}$** for **weights alone**!
  * On a **4 GB smartphone** (KisanMitra Q11): **Impossible** at FP16 (`14 GB > 4 GB`)—and even at INT4 (`3.5 GB`), OS + KV cache + activations exceed 4 GB RAM!
  * On a **single 16 GB campus GPU** (DSA Tutor Q1): Barely fits weights (`14 GB`), leaving only `2 GB` for KV cache & concurrent batches for 600 students → must quantize (INT4 `3.5 GB`) or use Closed API / Hybrid Routing!
  * **Will either model know this semester's revised syllabus?** **NO!** Both suffer from a **knowledge cutoff** → you MUST add **RAG** (Module III)!

### Classifying Three Real Production Failures (MidTerm Q10 *JanSeva* + Chip Huyen Ch. 2)
1. **Factual Hallucination** (*invents non-existent "PM Digital Kisan 2.0"*): Caused by **self-delusion / snowballing** (model mistakes its own previous tokens for facts) and **SFT knowledge mismatch** (annotators unintentionally teach bluffing). *Fix:* RAG grounding + strict abstention prompt.
2. **Knowledge-Cutoff Error** (*quotes last year's housing income limit*): Training data froze before the policy changed. *Fix:* RAG over live official documents (or web/tool lookup).
3. **Fabricated Citation** (*invents `"G.O. Ms. No. 999"` not in retrieved context*): Model mimics citation style without verifying IDs. *Fix:* Programmatic citation validator checking every `[S#]` / G.O. number against retrieved MongoDB chunk IDs + low temperature.

### Resilient Provider-Agnostic Client (`v0.1`)
* **Retry Policy:** Retry **ONLY** transient failures (**timeouts, `HTTP 429`, `HTTP 5xx`**) with **capped exponential backoff + random jitter**:
  $$\text{wait}_a = \min(\text{cap},\; \text{base} \times 2^a) + \text{jitter}$$
  * *Worked Example (Q10 `base=2 s, cap=30 s, a=0..5`):* `2, 4, 8, 16, 30, 30` s → total = **`90 s`**.
  * *Why Jitter?* Without random jitter, 500 users throttled at `t=0` all retry together at `t=2, 6, 14...` (**thundering herd**), re-crashing the API!
  * **Fail Fast** on permanent bugs (`400`, `401`, `403`, context overflow).
* **12-Factor Secrets & 5 Data Classes:** Secrets live strictly in `.env` (never Git/logs). Classes: `Public`, `Internal`, `Personal` (needs consent, erasable, log only **`sha256(prompt)[:10]`** instead of raw student PII), `Sensitive` (never collected), `Secret`.
* **Golden Question Set (`eval/golden_set.json`):** Fixed 20+ question benchmark re-run across `v0.1 → v1.0`.

```python
from typing import Protocol
import hashlib, random

class LLMProvider(Protocol):
    def complete(self, messages: list[dict], *, model: str, max_tokens: int, temperature: float) -> dict: ...

def safe_prompt_id(prompt: str) -> str:
    return hashlib.sha256(prompt.encode("utf-8")).hexdigest()[:10]

def backoff_waits(n: int, base: float = 2.0, cap: float = 30.0) -> list[float]:
    return [min(cap, base * (2 ** a)) + random.uniform(0, 0.5) for a in range(n)]
```

---

## 4. Tokenization Explained Step-by-Step (BPE, WordPiece, SentencePiece & Fertility)

Computers multiply numbers, not letters. **Subword tokenizers** keep common words intact (`"push"` = 1 token) and break rare words into reusable roots/suffixes (`"annoyingly"` → `["annoy", "ing", "ly"]`), mapping each token to an integer ID in vocabulary $V$.

| Algorithm | How It Builds Vocabulary | Marker | Unknown Words | Famous Models |
| :--- | :--- | :---: | :--- | :--- |
| **Byte-Level BPE** | **Bottom-up:** starts from **256 raw UTF-8 bytes**; merges the **most frequent** adjacent pair | Leading space **`Ġ`** | **Zero `<unk>`** (falls back to raw bytes) | **GPT-2 Small (`124M` tied params**, $|V|=50,257$), GPT-4o, Llama, Qwen, Gemma |
| **WordPiece** | **Bottom-up:** merges pair maximizing likelihood ratio $\frac{\text{freq}(ab)}{\text{freq}(a)\cdot\text{freq}(b)}$ | Continuation **`##`** (`play`, `##ing`) | Emits **`[UNK]`** | BERT, DistilBERT, mBERT |
| **SentencePiece** *(Unigram / BPE)* | **Language-agnostic raw stream** (no whitespace pre-split for Japanese/Chinese); **Unigram** prunes **top-down** | Explicit space **`▁`** (U+2581) | Viterbi split + optional byte fallback | T5, mT5, Flan-T5 |

### Whiteboard Drill 1 — BPE Merges by Hand (MidTerm Q1 *DSA Tutor*)
**Corpus:** `push (5), pushed (3), pushing (4), pop (6), popped (2), popping (3)`. Start with single characters; break ties by pair seen first (left to right in table order):
1. **Merge 1:** Adjacent weighted counts: `(p,u)=5+3+4=12`, `(u,s)=12`, `(s,h)=12`, `(p,o)=6+2+3=11`, `(o,p)=11`, `(i,n)=4+3=7`, `(n,g)=7`, `(e,d)=3+2=5`, `(p,p)=5`. Tie at `12` → first seen: **`(p, u) → pu` (12)**.
2. **Merge 2:** `(pu, s)=12`, `(s, h)=12` → tie at `12`, first seen: **`(pu, s) → pus` (12)**.
3. **Merge 3:** **`(pus, h) → push` (12)**. Corpus is now: `push`(5), `push e d`(3), `push i n g`(4), `p o p`(6), `p o p p e d`(2), `p o p p i n g`(3).
4. **Merge 4:** `(p, o)=11`, `(o, p)=11` → tie at `11`, first seen: **`(p, o) → po` (11)**.
5. **Merge 5:** **`(po, p) → pop` (11)**.
* **Final Segmentation:** `push → [push]` · `pushed → [push, e, d]` · `pushing → [push, i, n, g]` · `pop → [pop]` · `popped → [pop, p, e, d]` · `popping → [pop, p, i, n, g]`.
* **Encoding Unseen Words (apply merges in exact learned order `pu → pus → push`, `po → pop`):**
  * `pushes` → **`["push", "e", "s"]`** · `popper` → **`["pop", "p", "e", "r"]`**!

### Whiteboard Drill 2 — WordPiece Encoding & Pair Scoring (MidTerm Q10 *JanSeva*)
**Vocab:** `pension, scheme, ##s, apply, ##ing, ##ed, re, ##apply, ##new, ##al, eligib, ##ility, ##le, [UNK]`.
* **Greedy Longest-Match-First Encoding:** `schemes → ["scheme", "##s"]` · `pensions → ["pension", "##s"]` · `reapplying → ["re", "##apply", "##ing"]` · `renewal → ["re", "##new", "##al"]` · `eligibility → ["eligib", "##ility"]` · `aadhaar → ["[UNK]"]` *(no prefix in vocab!)*.
* **WordPiece Score vs. Plain BPE:** Given `(e,n): ab=60, a=200, b=150`; `(s,c): ab=18, a=30, b=120`; `(h,e): ab=50, a=100, b=200`:
  * $\text{WP}(e,n) = \frac{60}{200\times 150} = 0.0020$ · $\text{WP}(s,c) = \frac{18}{30\times 120} = \mathbf{0.0050}$ (#1!) · $\text{WP}(h,e) = \frac{50}{100\times 200} = 0.0025$ (#2!).
  * **WordPiece order:** `(s,c) → (h,e) → (e,n)` vs. **Plain BPE order (raw count):** `(e,n)[60] → (h,e)[50] → (s,c)[18]`! *Why?* WordPiece penalizes frequent letters (`e, n`) that appear together by coincidence and rewards tightly coupled pairs (`s, c`).

### Why Telugu ($1.83\times$) & Hindi ($1.58\times$) Cost More Tokens Than English
1. **UTF-8 Bytes:** English ASCII = **1 byte/char** (`~1.3 tokens/word`; Romanised **Hinglish** behaves close to English); Hindi & Telugu = **3 bytes/char** UTF-8!
2. **Corpus Skew + Morphology:** English-heavy pretraining yields whole-word merges for English, while agglutinative Indic words shatter into many tiny pieces (**higher fertility** = tokens per word).
3. **Triple Engineering Penalty ($1.83\times$):** **+83% API cost**, **83% faster context exhaustion**, **~83% higher decode latency**.

---

## 5. Token Economics, Context Overflow & Capacity Planning

$$\text{Input (System + History + RAG + Question)} + \text{max\_output} \le \text{Context Window}$$
$$\text{Cost}_{\text{req}} = \frac{T_{\text{in}}}{10^6} P_{\text{in}} + \frac{T_{\text{out, actual}}}{10^6} P_{\text{out}}, \qquad \text{Max Sustainable RPM} = \min\!\left(\text{RPM Limit},\; \left\lfloor\frac{\text{TPM Limit}}{\text{Avg Tokens/Req}}\right\rfloor\right)$$

* **Always pass `max_tokens`** to bound cost/latency and prevent **OWASP GenAI LLM10 (Unbounded Consumption)**.
* **Worked Context & Cost Check (MidTerm Q1):** Context `8,192`; Input = `450 + 2,600 + 4×180 (720) + 120 = 3,890`; Reserved output `900` → total reserved `4,790`, **spare = `3,402` tokens** → `turns_until_overflow(3402, 400) = 3402 // 400 = 8` full turns! Actual output `350` @ `$0.30/M in`, `$2.50/M out` → `$0.001167 + $0.000875 = $0.002042/req` → `4,000/day` = **`$8.17/day` = `$245.04 / 30 days`**!
* **Stateless Multi-Turn $O(T^2)$ Trap (MidTerm Q13):** Because LLM APIs are stateless, every turn resends `system + all previous turns`. With `system=500` and `m=300` per turn over 10 turns, total input tokens = $10(500) + 300(0+1+\dots+9) = 5,000 + 300(45) = \mathbf{18,500}$ tokens/session! *Mitigation:* sliding window (drop oldest turns) or rolling summary!
* **Mixed-Language TPM Check (MidTerm Q10):** Limits `60 RPM`, `40,000 TPM`; 60% English (`800 tok`) + 40% Telugu (`2,000 tok`) → avg = `0.6(800) + 0.4(2000) = 1,280 tok/req` → sustainable RPM = `floor(40,000 / 1,280) = 31 RPM` → **cannot handle 35 RPM peak** (`44,800 TPM > 40,000` → HTTP 429)!

---

# CO2 · Module II: Foundations of Generative Models (15 Marks)

## 1. Why Transformers Replaced RNNs & The Full Pipeline

* **Why Transformers Beat RNNs/LSTMs (MidTerm Q12):**
  1. **Parallelization:** RNNs read word 1, then word 2, then word 3 sequentially (slow on GPUs); Transformers process *all* prompt tokens in parallel!
  2. **Long-Range Dependencies:** RNNs squeeze distant words through a decaying hidden state (vanishing gradients); Self-Attention connects *any* two tokens in **$O(1)$ path length**!

```mermaid
flowchart LR
    IDs["1. Token IDs<br/>[t_1 ... t_T]"] --> Emb["2. Token Embedding E<br/>+ Positional Signal P<br/>(Shape: B × T × d_model)"]
    Emb --> Blk["3. L × Transformer Blocks<br/>(MHA mixes tokens;<br/>FFN processes per token)"]
    Blk --> LN["4. Final LayerNorm<br/>+ Unembedding W_out"]
    LN --> Log["Logits z (size |V|)<br/>──► Decoding ──► Next Token"]
```

* **Positional Encoding (MidTerm Q12 & Q14):** Self-attention is permutation-equivariant (order-blind)—without position vectors, `"the teacher praised the student"` and `"the student praised the teacher"` produce identical attention scores! Adding sinusoidal (`PE(pos, 0) = sin(pos), PE(pos, 1) = cos(pos)`), learned, or **RoPE** signals encodes exact order.

---

## 2. Self-Attention Explained With the Library Analogy & Exact Math

Consider HealthFirst's sentence: *"The patient took the medicine because **it** was prescribed."* How does the model link **"it"** to **"medicine"** instead of **"patient"**?

Every token creates 3 vectors by multiplying its embedding $X$ by learned matrices ($W_Q, W_K, W_V$):
* **Query ($Q = XW_Q$):** *"What am I looking for?"* (Your search slip at a library: `"it"` asks for a prescribed object.)
* **Key ($K = XW_K$):** *"What label is on my book spine?"* (`"medicine"` advertises `"prescribable item"`.)
* **Value ($V = XW_V$):** *"What information inside the book do I hand over?"*

$$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}} + M\right)V, \qquad \text{MultiHead}(Q,K,V) = \text{Concat}(\text{head}_1,\dots,\text{head}_h)\,W_O$$

```mermaid
flowchart LR
    Q["Query Q"] --> Dot["Raw Scores: Q · K^T"]
    K["Key K"] --> Dot
    Dot --> Scale["Divide by sqrt(d_k)<br/>(Prevents softmax saturation!)"]
    Scale --> Mask["Add Mask M<br/>(-inf on future tokens)"]
    Mask --> SM["Stable Softmax<br/>(subtract row max first)"]
    SM --> Sum["Weighted Sum × Value V"]
    V["Value V"] --> Sum
```

### Whiteboard Drill 3 — Self-Attention Row by Hand (MidTerm Q6 *LexiSum*: `"tenant pays rent"`, $d_k = 2$)
Given `tenant`: $q=[1,0], k=[1,0], v=[2,0]$ · `pays`: $q=[0,1], k=[0,1], v=[0,2]$ · `rent`: $q=[1,2], k=[1,1], v=[1,1]$ ($\sqrt{2}=1.414$, $e^{0.707}=2.028$, $e^{1.414}=4.113$, $e^{2.121}=8.342$):
1. **Raw scores $q_{\text{rent}}\cdot k$:** `tenant` = $1(1)+2(0) = \mathbf{1}$; `pays` = $1(0)+2(1) = \mathbf{2}$; `rent` = $1(1)+2(1) = \mathbf{3}$.
2. **Scaled scores ($\div 1.414$):** `[0.707, 1.414, 2.121]`.
3. **Softmax weights:** $e^s = [2.028, 4.113, 8.342]$, Sum $= \mathbf{14.483} \implies W = [\mathbf{0.140,\; 0.284,\; 0.576}]$.
4. **Output vector:** $0.140[2,0] + 0.284[0,2] + 0.576[1,1] = [0.280+0.576,\; 0.568+0.576] = \mathbf{[0.856,\; 1.144]}$.
* `"rent"` attends least to `"tenant"` (`14.0%`, lowest dot product `1`).
* **Quadratic Complexity Check:** For a 40-page rental contract (`n = 24,000` tokens), 1 layer/head computes $O(n^2) = 24,000^2 = \mathbf{576,000,000}$ attention scores!

### Four Exam-Critical Attention Details
1. **Why Divide by $\sqrt{d_k}$ ($d_k = 64$ numerical check — MidTerm Q2):** If $q_i, k_i \sim \mathcal{N}(0,1)$, $\text{Var}(q\cdot k) = d_k = 64$ (std dev `8`). Without dividing by $\sqrt{64} = 8$, raw scores like `[16, 8]` give $e^{16}/(e^{16}+e^8) = 99.97\%$ (**softmax saturation**), driving gradients to `~0` (**vanishing gradients**) and freezing training!
2. **Causal Mask vs. Padding Mask:** Causal mask sets future entries ($j > i$) to $-\infty$ (`-1e9`) before softmax so $e^{-\infty}=0$. Enables parallel **teacher forcing** during training without peeking ahead (removing it lets decoders cheat and collapse at inference!). Padding mask blocks `<PAD>` filler tokens.
3. **Real Attention Heatmaps & Entropy:** Previous-token heads (sub-diagonal) + attention sinks (`[CLS]`/token 0); row entropy $H(w) = -\sum w_j \log w_j$.
4. **Why Multi-Head Attention?** Splitting $d_{\text{model}}$ into $h$ parallel heads ($d_k = d_{\text{model}}/h$) lets different heads simultaneously track syntax, pronoun coreference, and long-range facts. Score matrix shape is **$(B, h, T, T)$** → $O(T^2)$.

```python
import numpy as np

def masked_attention(Q, K, V, causal=True):
    d_k = Q.shape[-1]
    scores = (Q @ K.T) / np.sqrt(d_k)
    if causal:
        mask = np.triu(np.ones_like(scores, dtype=bool), k=1)
        scores = np.where(mask, -1e9, scores)
    scores = scores - np.max(scores, axis=-1, keepdims=True)  # Numerically stable softmax
    W = np.exp(scores) / np.sum(np.exp(scores), axis=-1, keepdims=True)
    return W, W @ V
```

---

## 3. Inside a Transformer Block, Full Parameter Math & Three Model Families

```text
Input x ──┬──► LayerNorm ──► Multi-Head Attention (global mixing across tokens) ──► (+) ──┐
          └────────────────────── Residual Shortcut 1 ─────────────────────────────────┘  │
                                                                                          ▼
Output  ◄── (+) ◄── FFN / MLP (4d GELU or 8/3d SwiGLU: per-token factual memory) ◄── LN ◄─┴─┐
             └───────────────────────── Residual Shortcut 2 ───────────────────────────────┘
```

* **Exact Model Parameter Formula (MidTerm Q14 *EduTranslate*):**
  * **1 Block** $\approx \mathbf{12 d^2}$ = $4d^2$ Attention ($W_Q, W_K, W_V, W_O$) + $8d^2$ FFN ($W_1 \in \mathbb{R}^{d\times 4d}, W_2 \in \mathbb{R}^{4d\times d}$).
  * **Full Model (tied weights, ignoring biases):** $N \approx V\cdot d + n_{\max}\cdot d + L \cdot 12 d^2$.
  * *Check (`L=4, d=256, V=16000, n_max=256`):* `16000×256 (4,096,000) + 256×256 (65,536) + 4×12×256² (3,145,728)` = **`7,307,264` (~7.31M params)**!

| Family | Mask / Attention | Pre-training Task | Best Real-World Use Case (FoodDash / LexiSum) |
| :--- | :--- | :--- | :--- |
| **Encoder-Only (BERT)** | Bidirectional | Masked LM (`[MASK]`) | Review sentiment / clause-type classification, RAG embeddings |
| **Decoder-Only (GPT, Llama)** | Causal | Causal LM (next token) | Friendly customer replies, chat, code, KV-cache serving |
| **Encoder–Decoder (T5, Flan-T5)** | Bidir enc + causal dec + **Cross-Attention** | Span corruption | Menu translation (EN → HI/TE), faithful document summarization |

---

## 4. Decoding Controls, Scaling Laws, Alignment & Fixing Model Behaviour

* **Exact Hugging Face `transformers` Order (`do_sample=True`):**
  **`Temperature → TopH → TopK → TopP → MinP → Typical → Epsilon → Eta`** (disabled at `T=1.0, top_k=0, top_p=1.0`). Passing `temperature=0.0` with `do_sample=True` raises **`ValueError`** — use `do_sample=False` for greedy decoding!
* **Temperature Intuition (FoodDash Q9 & HealthFirst Q4):**
  * Low $T$ (`0.2`, factual FAQ like OPD timings): sharpens probabilities onto the safest factual token. High $T$ (`1.2`, creative brainstorming): flattens probabilities, increasing hallucination risk.
  * *Worked FoodDash Logits `[2.0, 1.0, 0.0]` (`["30", "20", "45"]`):*
    * $T=1.0$: $e^2=7.389,\; e^1=2.718,\; e^0=1$ (sum `11.107`) → **`[66.5%, 24.5%, 9.0%]`**.
    * $T=0.5$: scaled `[4, 2, 0]` $\implies e^4=54.598,\; e^2=7.389,\; e^0=1$ (sum `62.987`) → **`[86.7%, 11.7%, 1.6%]`** (top token `"30"` jumps from 66.5% to 86.7%!). Greedy always picks `argmax` → `"30"`.
  * *Myth Buster:* `T=0` is **NOT** hallucination-free and **NOT** bitwise-deterministic on hosted GPU APIs. **Top-$p$** dynamically adapts to distribution entropy where fixed **Top-$k$** fails.
* **Scaling & Three-Stage Alignment Ladder (MidTerm Q6 & Q14 — "What to Try First!"):**
  * Compute $C \approx 6ND$; **Chinchilla** training-optimal $D \approx 20N$ vs. **Llama** inference-optimal (over-train smaller models).
  * **Stage 1: Pre-training** (next-token prediction on web scale → language & world knowledge).
  * **Stage 2: Supervised Fine-Tuning (SFT)** (curated `(instruction, target)` pairs → teaches **format, style, formal lecture tone**).
  * **Stage 3: Preference Alignment (`RLHF/PPO` vs. `DPO`)** (`(prompt, chosen, rejected)` pairs → teaches **safety boundaries & refusal**, e.g., stopping LexiSum from giving unauthorized legal advice!). **DPO** removes RLHF's separate reward model via a closed-form loss (less VRAM, more stable).
  * **Golden Engineering Rule (Try Cheapest First!):** Before any training, **try System Prompt / Few-Shot Prompting first** (`ADR-001` locks measured defaults from a Golden Set sweep!).

---

# CO3 · Module III: Embeddings, Vector Stores & The RAG Pattern (15 Marks)

## 1. Sparse (TF-IDF / BM25) vs. Dense Embeddings & Hybrid Search

**The Open-Book Exam Analogy:** An ungrounded LLM takes a closed-book exam from fuzzy memory. **RAG** turns it into an open-book exam—retrieve exact approved paragraphs, paste them into context `[S1], [S2]`, and require cited answers!

| Dimension | Sparse Lexical (**TF-IDF / BM25**) | Dense Semantic (**Sentence-Transformers**) |
| :--- | :--- | :--- |
| **How It Works** | Exact word counts weighted by rarity $\text{IDF}=\ln(N/\text{df})$; BM25 adds TF saturation ($k_1$) + length norm ($b$) | Encodes meaning into dense float vectors (`all-MiniLM-L6-v2`: **22.7M, 384-d**; `all-mpnet-base-v2`: **109.5M, 768-d**); Cosine Similarity $\cos(\mathbf{u},\mathbf{v}) = \frac{\mathbf{u}\cdot\mathbf{v}}{\|\mathbf{u}\|\|\mathbf{v}\|}$ |
| **Essential Strength** | **Exact identifiers, drug codes, ICD-10 / G.O. numbers, acronyms** (`"Paracetamol 500mg"`, `"HTTP 429"`) | **Synonyms & paraphrases** (`"hyperglycaemia"` matches `"high blood sugar"` even with **0 shared words**!) |
| **Failure Mode** | Lexical mismatch: *"why can binary search overflow?"* hits *"stack overflow"* #1; *"hyperglycaemia"* scores **`0.0`** on all notes! | Can miss rare exact IDs or codes not seen during training |

### Whiteboard Drill 4 — TF-IDF, Cosine Similarity & Hybrid Search (MidTerm Q7 *MediFind* & Q15)
1. **TF-IDF (`Q1 = {insulin, high, sugar}`, $N=4$):**
   * `D1`: fever cough paracetamol · `D2`: diabetes insulin · `D3`: high blood sugar insulin · `D4`: cough syrup.
   * $\text{idf}(\text{insulin}) = \ln(4/2) = 0.693$; $\text{idf}(\text{high}) = \ln(4/1) = 1.386$; $\text{idf}(\text{sugar}) = \ln(4/1) = 1.386$.
   * Scores: `D1=0`, `D2=0.693`, **`D3 = 0.693 + 1.386 + 1.386 = 3.466` (#1)**, `D4=0`.
   * For `Q2 = "medicine for hyperglycaemia"`, **TF-IDF gives `0` to EVERY chunk!** Dense cosine with `q2=[0.60, 0.80]` scores `D3 = 1.000` (#1) and `D2 = 0.936` (#2)!
2. **Two Ways to Combine Hybrid Scores:**
   * **Min-Max Weighted Blend (MediFind Q7, $\alpha = 0.6$):** Normalize sparse to $[0,1]$: `sp_norm = (s - lo) / (hi - lo)` → `D1=0, D2=0.200, D3=1.000, D4=0`. Then $\text{hybrid} = 0.6\cdot\text{dense} + 0.4\cdot\text{sp\_norm}$: `D3 = 0.54+0.40 = 0.940` > `D2 = 0.51+0.08 = 0.590` > `D1 = 0.120` > `D4 = 0.060`!
   * **Reciprocal Rank Fusion (RRF — rank-only, scale-free):** $\text{RRF}(d) = \sum_{r} \frac{1}{60 + \text{rank}_r(d)}$.
3. **Cosine Similarity by Hand (MidTerm Q15 — `Q=[1,2,3]` vs. `D1=[2,3,4], D2=[1,0,1], D3=[1,2,2]`):**
   * $\|Q\| = \sqrt{1+4+9} = \sqrt{14} \approx 3.742$.
   * `D1`: $Q\cdot D1 = 2+6+12 = 20$, $\|D1\| = \sqrt{29} \approx 5.385 \implies \cos = \frac{20}{20.149} = \mathbf{0.993}$ (**#1!**).
   * `D3`: $Q\cdot D3 = 1+4+6 = 11$, $\|D3\| = \sqrt{9} = 3 \implies \cos = \frac{11}{11.225} = \mathbf{0.980}$ (#2).
   * `D2`: $Q\cdot D2 = 1+0+3 = 4$, $\|D2\| = \sqrt{2} \approx 1.414 \implies \cos = \frac{4}{5.292} = \mathbf{0.756}$ (#3).

---

## 2. Ingestion, Chunking Math, Two Stores & ANN Indexing (HNSW vs. IVF)

```mermaid
flowchart TD
    Raw["Raw Notes (PDF/MD/HTML)"] --> Clean["1. Extract & Clean<br/>(Strip boilerplate, normalize UTF-8, dedupe)"]
    Clean --> Meta["2. Metadata Tagging<br/>(doc_id, content_sha, dept, year, section, language)"]
    Meta --> Chunk["3. Overlapping Chunks<br/>(e.g., 200 words, 50-word overlap; Small-to-Big)"]
    Chunk --> Mongo["MongoDB (System of Record)<br/>Canonical docs, profiles, audit logs,<br/>idempotent re-index via content_sha"]
    Chunk --> Chroma["Chroma (Vector Store)<br/>Embeddings + HNSW (explicit space='cosine'!)"]
```

* **Overlapping Chunk-Count Formula (MidTerm Q15):** For document length $L$, chunk size $C$, overlap $O$ (stride $S = C - O$):
  $$\text{Number of Chunks} = \left\lceil \frac{L - C}{C - O} \right\rceil + 1$$
  * *Check (`L=1000 words, C=200, O=50`, stride `150`):* $\lceil 800 / 150 \rceil + 1 = 6 + 1 = \mathbf{7\text{ chunks}}$ (`1–200, 151–350, 301–500, 451–650, 601–800, 751–950, 901–1000`). *Why overlap?* Keeps facts sitting on a boundary intact!
* **Chroma HNSW vs. FAISS IVF & Unified Vector DBs:**
  * **HNSW (Chroma):** Multi-layer proximity graph (`configuration={"hnsw": {"space": "cosine", "max_neighbors": 16, "ef_construction": 200, "ef_search": 100}}` — **default `space` is `"l2"`, ALWAYS set `"cosine"`**; `ef_search` tunable post-creation; high RAM, fastest high-recall queries).
  * **IVF (FAISS):** K-means Voronoi clusters (`n_lists`, `nprobe`; lower RAM, pairs with **Product Quantization (PQ)**).
  * **Unified Alternatives:** **MongoDB Atlas Vector Search** (`$vectorSearch`) or PostgreSQL **`pgvector`** (HNSW/IVFFlat) eliminate MongoDB–Chroma sync drift.

```python
import chromadb

client = chromadb.PersistentClient(path="./chroma_db")
collection = client.get_or_create_collection(
    name="course_notes_v03",
    configuration={"hnsw": {"space": "cosine", "ef_construction": 200, "ef_search": 100, "max_neighbors": 16}}
)
```

---

## 3. End-to-End RAG, Refusal Gate, 5 Failures & Retrieval Evaluation

```mermaid
flowchart LR
    Q["User Query"] --> Ret["1. Hybrid Retrieve<br/>(BM25 + Chroma + Metadata Filter)"]
    Ret --> RR["2. Optional Cross-Encoder<br/>Reranker (Boosts MRR/NDCG!)"]
    RR --> Gate{"3. Evidence Gate<br/>Top sim >= threshold?"}
    Gate -- "No (Out-of-corpus!)" --> Ref["Safe Refusal"]
    Gate -- "Yes" --> Gen["4. Grounded Answer<br/>+ Inline [S#] Citations + Trace Log"]
```

* **5 Classic RAG Failures:** (1) Retrieval miss, (2) Lost-in-the-middle / truncation, (3) Ungrounded generation, (4) Missing refusal on out-of-scope queries, (5) MongoDB–Chroma sync drift.
* **Isolated Retrieval Metrics & Reranker vs. Raising $k$ (MidTerm Q7 & Q17):**
  $$\text{Hit Rate}@k = \frac{\text{queries with } \ge 1 \text{ hit in top-}k}{|Q|}, \quad \text{MRR} = \frac{1}{|Q|}\sum \frac{1}{\text{rank}_{\text{first}}}, \quad \text{DCG}@k = \sum_{i=1}^{k}\frac{2^{\text{rel}_i}-1}{\log_2(i+1)}, \quad \text{NDCG}@k = \frac{\text{DCG}@k}{\text{IDCG}@k}$$
  * *MediFind Q7 Check (`[1, 2, miss, 1, 4, 2]` at $k=5$):* **Hit@5 = `5/6 = 83.3%`** · **MRR = `(1 + 0.5 + 0 + 1 + 0.25 + 0.5)/6 = 3.25/6 = 0.542`**.
  * *Cross-Encoder Reranker vs. Raising $k$ to 10:* Raising $k$ improves **Recall / Hit Rate** (catches missed chunks, but risks Lost-in-the-Middle & higher token cost); a **Cross-Encoder Reranker** scores `(query, chunk)` pairs jointly to lift relevant chunks from rank 2–4 to **rank 1**, boosting **MRR & NDCG**!

---

# KL University Mid-Term Scenario Playbook (3 × 15 Marks · CFAI Rubric)

### Q1 · CO1 Scenario (15M): Bilingual College AI Tutor (*Ravi* in Telugu & *Meera* in English)
* **(a) [6M · BTL3]:** 500 English ($1.0\times$, `800 in + 200 out @ $2.50/$10 per 1M`) = `$0.0040/call` (`$80/mo`); 500 Telugu ($1.83\times$, `1,464 in + 366 out = 1,830 tok`) = `$0.00732/call` (`$146.40/mo`). **Total = `$226.40/mo`** (+41.5% over naive `$160`). Peak 60 RPM Telugu = **`109,800 TPM > 100,000 TPM`** → `HTTP 429`!
* **(b) [5M · BTL4]:** 3-byte UTF-8 + English-skewed BPE merges drive Telugu's triple penalty. Wrap in `LLMProvider`: retry `429/5xx/timeout` with capped exp backoff + jitter, fail fast `400/401/403`, enforce `max_tokens` (OWASP LLM10), log `sha256(prompt)[:10]`.
* **(c) [4M · BTL5]:** Hybrid routing (local quantized Ollama for routine/DPDP-sensitive queries; hosted API for hard reasoning), validated on fixed `v0.1` Golden Set.

### Q2 · CO2 Scenario (15M): BloomLens Attention, Decoding Failures & `ADR-001`
* **(a) [5M · BTL3]:** `B=2, T=20, d=512, h=8`: $d_k=64$, score matrix `(2,8,20,20)` ($O(T^2)$), 1 block $\approx 12\times 512^2 = \mathbf{3.15\text{M}}$ params. Justify $\sqrt{64}=8$ (prevents softmax saturation) and causal mask $M_{j>i}=-\infty$ (teacher forcing without cheating).
* **(b) [6M · BTL4]:** Logits `A:4, B:3, C:2, D:0`, `top_p=0.90`:
  * $T=1.0$: shifted `[0,-1,-2,-4]` $\to e^{z'}=[1.000, 0.368, 0.135, 0.018]$ (**sum `1.522`**) $\to P=[65.7\%, 24.2\%, 8.9\%, 1.2\%]$; $65.7+24.2=89.9\%<90\% \implies$ nucleus **`{A, B, C}`**.
  * $T=0.5$: shifted `[0,-2,-4,-8]` $\to e^{z'}=[1.000, 0.135, 0.018, 0.0003]$ (**sum `1.154`**) $\to P=[86.7\%, 11.7\%, 1.6\%, 0.03\%]$; $86.7+11.7=98.4\%\ge 90\% \implies$ nucleus shrinks to **`{A, B}`**.
* **(c) [4M · BTL5]:** Sweep `(T, top_p)` on Golden Set, log 5-category failures, lock `T=0.2, top_p=0.9, max_tokens=400` (clamped overrides) in `ADR-001`, set revisit trigger for `v0.3` RAG.

### Q3 · CO3 Scenario (15M): Cited Course RAG Service (`v0.3`)
* **(a) [5M · BTL3]:** `Q1=[1], Q2=[3], Q3=[none], Q4=[1,2]` at $k=3$: $\text{Hit Rate}@3 = \mathbf{0.75}$; $\text{MRR}@3 = \mathbf{0.583}$; graded `[2,0,1]` → $\text{DCG}@3 = 3.500$, $\text{IDCG}@3 = 3.631 \implies \text{NDCG}@3 = \mathbf{0.964}$.
* **(b) [6M · BTL4]:** Fix BM25 lexical trap with `all-MiniLM-L6-v2` (384-d) + Hybrid RRF/Min-Max; MongoDB (`content_sha`) + Chroma (`space="cosine"`, tune `ef_search`); refusal gate abstains on out-of-corpus queries; inline `[S#]` citations verified against MongoDB IDs.
* **(c) [4M · BTL5]:** Contrast MongoDB+Chroma vs. Atlas Vector Search / `pgvector` (no sync drift), HNSW vs. IVF+PQ, and Cross-Encoder Reranker (lifts MRR/NDCG) vs. raising $k$ (lifts Recall/Hit Rate).
