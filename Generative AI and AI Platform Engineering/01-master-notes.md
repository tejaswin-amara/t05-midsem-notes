# Generative AI and AI Platform Engineering — Complete Deep-Dive Study Guide (CO1–CO3)

> **Exam Target:** Monday, Dec 14, 2026 · 10:00–11:30 AM IST · **45 Marks · 90 Minutes** (`Q1 = CO1 · 15M`, `Q2 = CO2 · 15M`, `Q3 = CO3 · 15M`)
>
> **How to Use This Guide:** Every single topic from the KL University Course Handout (**Lecture Sessions 1–15 & Skilling Sessions 1–18**), classroom slides, and all **22 scenarios** in `Question Bank for MidTerm` is explained from first principles—starting with plain-English intuition and real-world analogies, moving into step-by-step mechanics, diagrams, full whiteboard math, verified Python/NumPy/Chroma code, and complete 15-mark scenario playbooks.

---

## Syllabus & Concept Navigation Map

| Module & Handout Sessions | CO | Detailed Topics Covered |
| :--- | :---: | :--- |
| **Module I** (L1–L5 · S1–S6) | **CO1** | AI → ML → DL → NLP → GenAI → Foundation Models → LLMs · Discriminative vs. Generative · CLIP & Modalities · Autoregressive Generation, Bigrams, Softmax, Loss & Perplexity · 4 Consequences of Autoregression · Closed API vs. Open-Weight vs. Fully Open & 7B/8B VRAM Math · Hallucinations, Cutoffs & Fabricated Citations · Resilient `LLMProvider`, Retries + Jitter, PII Hashing & OWASP LLM10 · Prompting Techniques · Tokenization (Byte-BPE, WordPiece, SentencePiece) + Hand Merges · Multilingual Fertility (EN, Hinglish, HI, TE) · Context Window, `fit_history`, $O(k^2)$ Chat Cost & TPM Capacity |
| **Module II** (L6–L10 · S7–S12) | **CO2** | Why Transformers Replaced RNNs/LSTMs · Token Embeddings, Weight Tying & 5 Positional Encoding Methods · Self-Attention (Q, K, V) & Why $\sqrt{d_k}$ Matters · Causal Mask vs. Padding Mask & Teacher Forcing · Multi-Head Attention Shapes & $O(n^2)$ Complexity · Attention Heatmaps, Sinks & Entropy · Transformer Block Architecture (Pre-Norm LN, Residuals, FFN) & Full Parameter Math · BERT vs. GPT vs. T5 · Decoding Strategies (Greedy, Beam Search, Temperature, Top-$k$, Top-$p$, exact HF Warper Order) · Scaling Laws ($C\approx 6ND$, Chinchilla vs. Llama) · Full FT vs. SFT vs. LoRA / QLoRA · Prompting vs. RAG vs. Fine-Tuning · RLHF/PPO vs. DPO vs. RLAIF & `ADR-001` |
| **Module III** (L11–L15 · S13–S18) | **CO3** | Classical Text Representations (One-Hot, BoW, TF-IDF) & Order Blindness · Word2Vec (CBOW vs. Skip-gram) · Dense Semantic Embeddings (`all-MiniLM-L6-v2`, `all-mpnet-base-v2`) vs. Sparse BM25/TF-IDF · Cosine Similarity by Hand · Hybrid Search (Min-Max Blend & Reciprocal Rank Fusion) · Document Ingestion, Cleaning, Metadata & Overlapping Chunking Formula · Small-to-Big Chunking · MongoDB (System of Record) vs. ChromaDB (HNSW Internals & Exact Config) vs. FAISS IVF vs. Atlas Vector Search / `pgvector` · End-to-End RAG, Citations, Refusal Gate & 5 Classic Failures · Isolated Retrieval Evaluation (`Hit Rate@k`, `MRR`, `NDCG@k`) & Cross-Encoder Reranking |

---

# CO1 · Module I: Generative AI, Tokenization & API Engineering (15 Marks)

## 1. The AI Hierarchy & Discriminative vs. Generative AI

### Plain-English Intuition
People often use "AI", "Machine Learning", "Deep Learning", and "Generative AI" interchangeably, but they are nested layers—like Russian dolls, each one narrower and more specialized than the last:

```mermaid
flowchart TD
    AI["1. Artificial Intelligence (AI)<br/>Any computer program performing tasks that normally require human intelligence<br/>(including fixed rule-based chess bots or expert systems)"]
    ML["2. Machine Learning (ML)<br/>Algorithms that learn statistical patterns from data instead of hand-written if/else rules<br/>(e.g., Linear Regression, Random Forests, Spam Filters)"]
    DL["3. Deep Learning (DL)<br/>Multi-layer neural networks that automatically learn hierarchical representations<br/>(e.g., CNNs for images, Transformers for language)"]
    NLP["4a. Natural Language Processing (NLP)<br/>Understanding, analyzing, translating, or generating human text & speech"]
    GenAI["4b. Generative AI (GenAI)<br/>Deep learning models that CREATE brand-new content: text, code, images, audio, video"]
    FM["5. Pre-trained → Foundation Models → LLMs<br/>Pre-trained once on internet-scale data via self-supervision, then adapted to hundreds of tasks"]

    AI --> ML --> DL
    DL --> NLP
    DL --> GenAI --> FM
```

### Pre-trained Model vs. Foundation Model vs. LLM
* **Pre-trained Model:** Any neural network first trained on a large dataset (e.g., ResNet trained on ImageNet) so you don't start from random weights on your small dataset.
* **Foundation Model:** A *massive* pre-trained model trained via self-supervision on broad, diverse data so that **one single model** can be adapted to dozens of unrelated tasks (summarizing, translating, coding, reasoning).
* **Large Language Model (LLM):** A Foundation Model specialized for **language/text** (built on the Transformer architecture), trained primarily to predict text tokens.

### Discriminative AI vs. Generative AI (The ShopEase Store Analogy)
Imagine running an e-commerce site called **ShopEase** with two AI assistants:
* **Assistant A (Discriminative AI — The Mail Sorter):** You hand them a customer review: *"Battery drains in 2 hours, terrible phone."* They don't write anything new; they just stamp it into one fixed bucket: **`Negative`**. Mathematically, discriminative models learn a **decision boundary** separating classes: $P(y \mid x)$ (*"Given input $x$, which class label $y$?"*).
* **Assistant B (Generative AI — The Copywriter):** You say *"Write an empathetic apology email offering a free replacement charger."* They generate a brand-new, coherent paragraph word by word. Mathematically, generative models learn the **underlying data distribution** itself: $P(x)$ or $P(x_t \mid x_{<t})$ (*"Given the words so far, what word comes next?"*).

| Dimension | Discriminative AI | Generative AI |
| :--- | :--- | :--- |
| **Mathematical Objective** | Conditional boundary $P(y \mid x)$ | Joint / autoregressive distribution $P(x) = \prod_t P(x_t \mid x_{<t})$ |
| **Output Type** | Fixed label, category, or number (`Positive`, `Spam`, `Module 2`) | Open-ended novel sequence (prose, code, JSON, image, audio) |
| **Determinism & Testing** | Deterministic (same input → exact same label; trivial unit tests) | Probabilistic (samples from a probability distribution; needs eval suites) |
| **Cost & Latency** | Tiny models, milliseconds, fractions of a cent | Heavy GPU compute, hundreds of milliseconds to seconds |
| **Right Tool When...** | Routing student queries into 4 fixed syllabus categories or classifying sentiment | Explaining binary search in Telugu, writing code hints, summarizing policies |

> **Exam Trap — Never Use an LLM for Everything & Know CLIP:**
> 1. Using an LLM to classify reviews into `Positive/Negative` or route into 4 fixed buckets is **over-engineering**—it is slower, costlier, non-deterministic, and harder to test than a lightweight discriminative classifier.
> 2. **CLIP (Contrastive Language–Image Pre-training)** maps images and text captions into a shared vector space so you can search images by text or do zero-shot image classification. **CLIP is a multimodal embedding model, NOT a generative model**—it cannot draw new images or write essays on its own (though it often acts as the vision encoder inside multimodal LLMs).

---

## 2. How LLMs Actually Write: Autoregression, Bigrams, Softmax, Loss & Perplexity

### The "Guess the Next Piece" Loop
An LLM does **not** compose an entire answer in its head before printing it. It runs a tight loop predicting **one token at a time** (**autoregressive generation**), appending that token to the input, and running the entire model again:

```mermaid
flowchart LR
    Ctx["Input Context<br/>'Binary search requires a'"] --> Net["Neural Network<br/>Forward Pass"]
    Net --> Logits["Raw Scores (Logits z)<br/>sorted: 5.2 | fast: 1.8 | tree: 0.4 | ..."]
    Logits --> SM["Softmax Function<br/>Converts raw scores to % summing to 100%"]
    SM --> Sample["Decoding Rule<br/>Pick 'sorted' (96%)"]
    Sample -->|"Append 'sorted' & repeat until <EOS> or max_tokens"| Ctx
```

### The Exact Math Made Simple
1. **Autoregressive Chain Rule:** The probability of a whole sentence $(w_1, w_2, \dots, w_n)$ is the product of predicting each word given all previous words:
   $$P(w_1, w_2, \dots, w_n) = \prod_{t=1}^{n} P(w_t \mid w_1, \dots, w_{t-1})$$
2. **Softmax (Raw Logits → Probabilities):** The final layer outputs one real number (**logit** $z_i \in (-\infty, +\infty)$) for every token $i$ in the vocabulary $V$ (e.g., 50,257 or 100,000 tokens). Softmax exponentiates them (making every value positive and exaggerating winners) and divides by the total sum so all probabilities sum to `1`:
   $$P(x_{t+1} = i \mid x_{\le t}) = \frac{e^{z_i}}{\sum_{j=1}^{|V|} e^{z_j}}$$
3. **Cross-Entropy Loss (How We Grade the Model During Training):** Look up the probability the model assigned to the *actual* right next token $y$:
   $$\mathcal{L} = -\log P(y \mid x_{<t})$$
   * If the model gave the right word $P = 1.0$ (100% sure), $\mathcal{L} = -\log(1) = \mathbf{0}$ (perfect!).
   * If the model gave the right word $P = 0.01$ (almost missed it), $\mathcal{L} = -\ln(0.01) = \mathbf{4.605}$ (huge penalty!).
4. **Perplexity (PPL):** Just $\text{PPL} = \exp(\text{average cross-entropy loss})$.
   * *Plain-English Intuition:* Perplexity is the model's **"effective confusion factor."** $\text{PPL} = 1$ means zero surprise; $\text{PPL} = 12$ means the model is roughly as uncertain as picking randomly among 12 equally likely words at each step. Lower perplexity = better language model.

### Worked Example — Bigram Probability & Why LLMs Hallucinate Fluently (*TripMate* Q13)
Suppose a tiny bigram model ($P(w_t \mid w_{t-1}) = \frac{\text{count}(w_{t-1}, w_t)}{\text{count}(w_{t-1})}$) trains on 4 sentences:
1. `<s> book a flight </s>`
2. `<s> book a hotel </s>`
3. `<s> cancel a flight </s>`
4. `<s> book a cab </s>`

Let's calculate the probabilities step by step:
* Counts after `<s>`: `book` (3), `cancel` (1), total = 4 → $P(\text{book}\mid\langle s\rangle) = \frac{3}{4} = 0.75$, $P(\text{cancel}\mid\langle s\rangle) = \frac{1}{4} = 0.25$.
* Counts after `book`: `a` (3/3 = 1.0). Counts after `cancel`: `a` (1/1 = 1.0).
* Counts after `a`: `flight` (2), `hotel` (1), `cab` (1), total = 4 → $P(\text{flight}\mid\text{a}) = 0.50$, $P(\text{hotel}\mid\text{a}) = 0.25$.
* Counts after `flight` or `hotel`: `</s>` (1.0).

Now compare two full sentences:
* **Seen in training (`<s> book a flight </s>`):** $0.75 \times 1.0 \times 0.50 \times 1.0 = \mathbf{0.375}$.
* **NEVER seen in training (`<s> cancel a hotel </s>`):** $0.25 \times 1.0 \times 0.25 \times 1.0 = \mathbf{0.0625 > 0}$!

> **Core Takeaway:** Because the model chains locally plausible transitions together, it assigns non-zero probability to sentences that **never existed in its training data**. That is why an LLM can speak with flawless grammar while fabricating facts—fluency is *not* truth!

### Four Practical Consequences of Autoregression (Exam Favorite!)
1. **Sequential Decode Cost (Why Output Tokens Cost 3×–5× Input Tokens):** When you send a 1,000-token prompt, the GPU processes all 1,000 tokens **simultaneously in ONE parallel forward pass (Prefill)**, maximizing GPU compute utilization. When generating a 200-token answer, the model must execute **200 sequential forward passes (Decode)**—reading billions of model weights from GPU HBM memory *200 separate times*!
2. **KV Cache:** To avoid recomputing Key and Value vectors for every previous token at every decode step, inference servers cache past $(K, V)$ tensors in GPU VRAM (**trades memory for huge decode speedups**).
3. **Exposure Bias (Snowballing Errors):** During training, the model always sees true ground-truth prefixes (**teacher forcing**). During inference, it feeds on its *own* past predictions—one early slip feeds back as "fact" and snowballs.
4. **No Look-Ahead / No Backspace:** Once the model commits to emitting a token, it cannot silently erase it and rethink the sentence.

---

## 3. Models as Software Dependencies (`v0.1`), VRAM Math, Failure Modes & Prompting

Treat an LLM like an **external third-party payment API**: it can rate-limit you, time out, return malformed output, change silently after a vendor update, or leak data if misused.

### Closed API vs. Open-Weight vs. Fully Open Models

| Access Model | Representative Examples | What You Control | Key Advantages | Key Trade-Offs |
| :--- | :--- | :--- | :--- | :--- |
| **Closed API** | GPT-4o, Claude, Gemini | API params only; weights & data private | Zero GPU maintenance, frontier reasoning, instant scaling | Per-token bill, vendor lock-in, external data governance (DPDP/HIPAA), silent model updates |
| **Open-Weight** | Llama 3.2, Qwen, Gemma | Download weights & self-host (Ollama, vLLM); training data stays private | Full data residency/privacy, predictable flat GPU cost, pinned versions | You provision GPUs, manage quantization/scaling, and check licenses |
| **Fully Open** | OLMo, Pythia | Weights + training code + training dataset all public | Full auditability & scientific reproducibility | Usually trails frontier models in raw capability |

### GPU / Smartphone Memory Math (MidTerm Q1, Q5, Q11)
$$\text{Weight Memory (Bytes)} = \text{Number of Parameters} \times \text{Bytes per Parameter}$$
*(FP32 = `4 B`, FP16 / BF16 = `2 B`, INT8 = `1 B`, INT4 = `0.5 B`)*

* **7B Model on a 4 GB Smartphone (*KisanMitra* Q11):** At FP16, weights alone require $7\times 10^9 \times 2 = \mathbf{14\text{ GB}}$ (impossible!). Even quantized to INT4 (`3.5 GB`), the mobile OS + activations + KV cache immediately OOM a 4 GB phone → must run on server or use a tiny 1B–2B model.
* **7B Model on a 16 GB Campus GPU (*DSA Tutor* Q1):** FP16 takes **`14 GB`**, leaving just `2 GB` for CUDA overhead, KV cache, and concurrent students → must quantize (INT4 = `3.5 GB` leaves `12.5 GB` for serving) OR use a Closed API / Hybrid Router.
* **8B Model on a 24 GB Hospital/Insurer GPU (*ClaimEase* Q5):** FP16 takes **`16 GB`** (`8 GB` free) and INT4 takes **`4 GB`** (`20 GB` free)—an ideal **on-prem open-weight deployment** when patient/claims data legally cannot leave the organization!
* **Knowledge Cutoff Check:** Neither an open-weight model nor a closed API knows *this semester's brand-new syllabus* because both have a fixed **training cutoff date** → you MUST add **RAG** (Module III)!

### Three Real-World Production Failure Modes (*JanSeva* Q10 + Chip Huyen Ch. 2)
1. **Factual Hallucination** *(e.g., invents a non-existent `"PM Digital Kisan 2.0"` scheme)*:
   * *Why it happens (Chip Huyen Ch. 2):* **(a) Self-delusion / snowballing** (during decoding, the model cannot tell user facts apart from its own generated tokens), and **(b) SFT knowledge mismatch** (human annotators write fluent answers containing facts missing from pretraining, accidentally rewarding the model for bluffing smoothly instead of saying *"I don't know"*).
   * *Mitigation:* Ground with RAG + explicit abstention instruction + low temperature.
2. **Knowledge-Cutoff Error** *(e.g., quotes last year's housing income ceiling after a policy revision)*:
   * *Why it happens:* Model weights froze on the training cutoff date.
   * *Mitigation:* Retrieve live, versioned official documents via RAG (or live database/tool calls).
3. **Fabricated Citation** *(e.g., invents `"G.O. Ms. No. 999"` not present in retrieved context)*:
   * *Why it happens:* The model imitates the visual format of citations without enforcing reference integrity.
   * *Mitigation:* Build a **programmatic post-generation validator** checking every emitted `[S#]` or G.O. number against the exact retrieved MongoDB chunk IDs!

### Prompting Hierarchy (Q11 & Q13)
* **System Prompt vs. User Prompt:** The **System Prompt** sets persistent role, tone, language, and non-negotiable safety guardrails (*"Never prescribe pesticide dosages outside official ICAR guidelines; refuse if unsure"*); the **User Prompt** carries the untrusted live user query.
* **Zero-Shot:** Task instructions only, no examples (fast, cheapest tokens).
* **Few-Shot:** Includes 1–3 concrete `(input → ideal output)` demonstrations to steer formatting or edge cases.
* **System Prompt + Strict Output Format (JSON Schema / Structured Outputs):** Most reliable engineering pattern for converting messy speech like *"Need a Hyd to Goa flight next Friday morning for 2"* into machine-parseable `{from, to, date, time_window, passengers}`!

### Four Engineering Safeguards Built in `v0.1`
1. **Provider-Agnostic Adapter (`LLMProvider` Protocol):** Wrap OpenAI, Gemini, and local Ollama behind one identical Python interface. Enables **hybrid routing**: send routine or privacy-sensitive (DPDP) queries to local Ollama, and hard reasoning queries to a frontier API.
2. **Smart Retries (Capped Exponential Backoff + Jitter) vs. Fail-Fast:**
   * **Retry ONLY transient failures:** **timeouts, `HTTP 429` (rate limit), and `HTTP 5xx` (server errors)**.
   * **Fail fast immediately** on permanent client bugs: **`400` (bad request), `401`/`403` (auth), or context-window overflow** (retrying wastes money and latency).
   * **Formula:** $\text{wait}_a = \min(\text{cap},\; \text{base} \times 2^a) + \text{random\_jitter}$.
   * *Worked Calculation (`base=2 s, cap=30 s, a=0..5`):* Waits = `2, 4, 8, 16, 30, 30` s → total = **`90 s`**.
   * *Why Jitter Is Mandatory:* Without randomness, 500 clients hit by a 429 at `t=0` all wake up at the exact same millisecond (`t=2, 6, 14...`), creating a **thundering herd** that crashes the API again!
3. **12-Factor Secrets & 5 Data Classification Tiers:** Keep API keys strictly in `.env` / secret vaults (never committed to Git or printed in logs). Data tiers: `Public` (course notes) · `Internal` (prompts, `EVAL.md`) · `Personal` (student ID/chat — consent required, erasable; **log only `sha256(prompt)[:10]`**, never raw PII!) · `Sensitive` (health/caste/finances — never collected) · `Secret` (keys).
4. **Golden Question Set (`eval/golden_set.json`) & OWASP LLM10:** Maintain a fixed 20+ question benchmark with verified ground-truth answers and re-run it at every release (`v0.1 → v1.0`). Always pass **`max_tokens`** + pre-call budget guards to block **OWASP GenAI LLM10 (Unbounded Consumption)** (runaway token/bill attacks).

```python
from typing import Protocol
import hashlib, random

class LLMProvider(Protocol):
    def complete(self, messages: list[dict], *, model: str, max_tokens: int, temperature: float) -> dict: ...

def safe_prompt_id(prompt: str) -> str:
    """Correlate request traces without storing raw student PII in logs."""
    return hashlib.sha256(prompt.encode("utf-8")).hexdigest()[:10]

def capped_backoff_with_jitter(attempt: int, base: float = 2.0, cap: float = 30.0) -> float:
    """Retry ONLY HTTP 429, 5xx, and network timeouts; fail fast on 400/401/403."""
    return min(cap, base * (2 ** attempt)) + random.uniform(0, 0.5)
```

---

## 4. Tokenization Explained From Scratch (BPE, WordPiece, SentencePiece & Multilingual Fertility)

### Why Subword Tokenization Exists
Neural networks only perform matrix multiplication on numbers, so text must be broken into pieces (**tokens**) mapped to integer **IDs** in a fixed vocabulary $V$ (typically $30\text{k}–200\text{k}$ entries):
* **Word-level splitting fails:** Vocabulary explodes into millions of words (`unbelievable`, `hyperpersonalisation`), and any typo or new slang becomes `<unk>`.
* **Character-level splitting fails:** Sequences become 5× longer (crushing $O(T^2)$ attention!) and individual letters carry almost no meaning.
* **Subword tokenization (Goldilocks Sweet Spot):** Common words stay 1 token (`"search"`), while rare or compound words split into meaningful building blocks (`"annoyingly"` → `["annoy", "ing", "ly"]`).

### Comparing the Three Major Subword Algorithms (`B-W-S`)

| Algorithm | How It Learns Its Vocabulary | Space / Subword Marker | Unknown Token (`<unk>`) | Famous Models |
| :--- | :--- | :---: | :--- | :--- |
| **Byte-Level BPE** *(Byte Pair Encoding)* | **Bottom-up:** starts with all **256 raw UTF-8 bytes** and repeatedly merges the **most frequent** adjacent pair | Leading space marked as **`Ġ`** (`" cat"` → `"Ġcat"`) | **NEVER emits `<unk>`** (any script/emoji degrades to raw bytes) | **GPT-2 Small (`124M` tied / `137M` untied safetensors, $|V|=50,257$)**, GPT-4o, Llama, Qwen, Gemma |
| **WordPiece** | **Bottom-up:** merges pair $(a,b)$ maximizing likelihood score $\frac{\text{freq}(ab)}{\text{freq}(a)\cdot\text{freq}(b)}$; encodes via **greedy longest-match-first** | Non-initial subwords start with **`##`** (`["play", "##ing"]`) | Replaces unknown characters with **`[UNK]`** | **BERT (`110.1M`)**, DistilBERT, mBERT |
| **SentencePiece** *(Unigram or BPE)* | **Language-agnostic raw stream** (doesn't assume spaces separate words—vital for Japanese/Chinese!). **Unigram** works **top-down**: starts huge and prunes the bottom 10–20% tokens causing least loss increase | Explicit space marker **`▁`** (U+2581) | Probabilistic Viterbi split + optional byte fallback | **T5 (`222.9M`)**, mT5, Flan-T5 |

### Whiteboard Worked Example 1 — BPE Merges by Hand (*DSA Tutor* Q1)
**Corpus with word counts:** `push (5)`, `pushed (3)`, `pushing (4)`, `pop (6)`, `popped (2)`, `popping (3)`.
*Rule:* Start with individual characters; weight every adjacent pair by word frequency; break ties by pair seen first (left to right in table order). Perform **5 merges**:

1. **Merge 1:** Adjacent weighted pair counts:
   * `(p, u)`: $5 + 3 + 4 = \mathbf{12}$ · `(u, s)`: $12$ · `(s, h)`: $12$
   * `(p, o)`: $6 + 2 + 3 = 11$ · `(o, p)`: $11$
   * `(i, n)`: $4 + 3 = 7$ · `(n, g)`: $7$ · `(e, d)`: $3 + 2 = 5$ · `(p, p)`: $2 + 3 = 5$
   * Highest count is `12` (3-way tie) → first seen wins: **`(p, u) → pu` (12)**.
2. **Merge 2:** Now `(pu, s) = 12` and `(s, h) = 12` tie → first seen: **`(pu, s) → pus` (12)**.
3. **Merge 3:** **`(pus, h) → push` (12)**. Corpus becomes: `push`(5), `push e d`(3), `push i n g`(4), `p o p`(6), `p o p p e d`(2), `p o p p i n g`(3).
4. **Merge 4:** `(p, o) = 11` and `(o, p) = 11` tie → first seen: **`(p, o) → po` (11)**.
5. **Merge 5:** **`(po, p) → pop` (11)**.

* **Final Corpus Segmentation:** `push → [push]` · `pushed → [push, e, d]` · `pushing → [push, i, n, g]` · `pop → [pop]` · `popped → [pop, p, e, d]` · `popping → [pop, p, i, n, g]`.
* **Encoding Unseen Words (apply learned merges in exact order: `pu → pus → push`, then `po → pop`):**
  * `pushes` → `p u s h e s` → `pu s h e s` → `pus h e s` → **`["push", "e", "s"]`** (3 tokens)
  * `popper` → `p o p p e r` → `po p p e r` → **`["pop", "p", "e", "r"]`** (4 tokens)
* *(Note on Q19 `play:5, played:3, playing:2, player:4` with `</w>`: `(p,l)=14, (l,a)=14, (a,y)=14` → first merge is `(p,l) → pl (14)`!)*

### Whiteboard Worked Example 2 — WordPiece Encoding & Pair Scoring (*JanSeva* Q10)
**Vocabulary:** `{pension, scheme, ##s, apply, ##ing, ##ed, re, ##apply, ##new, ##al, eligib, ##ility, ##le, [UNK]}`.
* **Greedy Longest-Match-First Encoding:**
  * `schemes` → `["scheme", "##s"]` · `pensions` → `["pension", "##s"]`
  * `reapplying` → `["re", "##apply", "##ing"]` · `renewal` → `["re", "##new", "##al"]`
  * `eligibility` → `["eligib", "##ility"]` · `aadhaar` → **`["[UNK]"]`** *(no matching prefix in vocabulary!)*
* **Why WordPiece Merges Differ From Plain BPE:**
  Given `(e,n): freq(ab)=60, freq(a)=200, freq(b)=150`; `(s,c): freq(ab)=18, freq(a)=30, freq(b)=120`; `(h,e): freq(ab)=50, freq(a)=100, freq(b)=200`:
  * $\text{WP}(e,n) = \frac{60}{200 \times 150} = \mathbf{0.0020}$ (#3)
  * $\text{WP}(s,c) = \frac{18}{30 \times 120} = \mathbf{0.0050}$ (**#1!**)
  * $\text{WP}(h,e) = \frac{50}{100 \times 200} = \mathbf{0.0025}$ (#2)
  * **WordPiece order:** `(s,c) → (h,e) → (e,n)` — the **exact opposite** of plain BPE's raw frequency order (`60 > 50 > 18`)! WordPiece penalizes pairs of super-common letters (`e, n`) that bump into each other by chance, rewarding rarer letters that strongly belong together (`s, c`).

### Why Telugu ($1.83\times$) and Hindi ($1.58\times$) Cost More Than English
Imagine packing identical clothes into suitcases, except English gets vacuum-sealed compression bags while Telugu gets small shoeboxes:
1. **UTF-8 Byte Inflation:** Every English ASCII letter uses **1 byte**; every Telugu or Devanagari (Hindi) character uses **3 bytes** in UTF-8!
2. **English-Skewed Pretraining Corpus & Morphology:** Because English dominates web corpora, BPE learns whole-word merges for English (`~1.3 tokens/word`) and Romanised **Hinglish** (*"Library kahan hai?"*), while agglutinative **Telugu ($1.83\times$)** and **Hindi ($1.58\times$)** fragment into many tiny pieces (**higher fertility** = tokens per word).
3. **The Triple Engineering Penalty (Telugu at $1.83\times$):**
   * **+83% higher API cost** for the exact same conversation.
   * **83% faster context-window exhaustion** (fewer chat turns or RAG chunks fit).
   * **~83% higher decode latency** (nearly double the sequential generation steps!).

---

## 5. Token Economics, History Trimming (`fit_history`), $O(k^2)$ Chat Cost & TPM Planning

### Essential Budget Equations
$$\text{System} + \text{History} + \text{RAG Context} + \text{User Question} + \text{max\_output} \le \text{Context Window}$$
$$\text{Cost}_{\text{req}} = \frac{T_{\text{in}}}{10^6} \times P_{\text{in}} + \frac{T_{\text{out, actual}}}{10^6} \times P_{\text{out}}, \qquad \text{Max Sustainable RPM} = \min\!\left(\text{RPM Limit},\; \left\lfloor \frac{\text{TPM Limit}}{\text{Avg Tokens/Req}} \right\rfloor\right)$$

### Worked Problem A — Context Trimming (`ClaimEase fit_history`, MidTerm Q5)
Window = `4,096`, `system = 500`, `history = [900, 700, 1200, 800, 600]` (oldest → newest), `question = 150`, `max_output = 800`.
1. Fixed overhead = `500 + 150 + 800 = 1,450` tokens → remaining budget for history = `4,096 - 1,450 = 2,646` tokens.
2. Current history sum = `4,200 > 2,646` → drop oldest (`900`) → `3,300 > 2,646` → drop next oldest (`700`) → `2,600 <= 2,646`!
3. **Result:** `kept = [1200, 800, 600]`, `used = 1,450 + 2,600 = 4,050`, **`spare = 46` tokens**.
4. **Actual Cost (actual output = `400`, `$0.40/M in`, `$1.60/M out`):** Input sent = `500 + 2,600 + 150 = 3,250` → $\frac{3250}{10^6}(0.40) + \frac{400}{10^6}(1.60) = \$0.00130 + \$0.00064 = \mathbf{\$0.00194/\text{req}}$ → `20,000 reqs/day` = **`$38.80/day` = `$1,164/30 days`**.
5. **Hidden Risk of Dropping Oldest Turns:** Turn 1 often contains the user's **claim ID, policy number, or constraints**—blindly dropping oldest turns causes amnesia! *Fix:* Keep a pinned **rolling summary / extracted entity block** alongside the recent sliding window.

### Worked Problem B — Quadratic $O(k^2)$ Stateless Multi-Turn Cost (*TripMate* Q13)
Because LLM APIs are **stateless**, every new turn re-sends `system + all prior turns`. For $k = 10$ turns (`i = 1..10`), `system = 500`, `m = 300` tokens per turn:
* **Full History:** $\sum_{i=1}^{10}(500 + 300i) = 5,000 + 300 \times \frac{10 \times 11}{2} = 5,000 + 16,500 = \mathbf{21,500}$ tokens/session (grows quadratically $O(k^2)$!).
* **Sliding Window (`window = 3`):** Turns sent at each step = `[1, 2, 3, 3, 3, 3, 3, 3, 3, 3]` (sum = `27`) → $5,000 + 300(27) = \mathbf{13,100}$ tokens/session!
* **Savings:** $\frac{21,500 - 13,100}{21,500} = \mathbf{39.07\%}$ reduction! Across `2,000 sessions/day @ $0.25/1M`: daily bill drops from **`$10.75/day` → `$6.55/day`**.

### Worked Problem C — Mixed-Language TPM Capacity (*JanSeva* Q10)
Limits: `60 RPM`, `40,000 TPM`. Traffic mix: `60%` English (`800` tok/req) + `40%` Telugu (`2,000` tok/req).
* Weighted avg tokens/req = `0.60(800) + 0.40(2,000) = 480 + 800 = 1,280` tok/req.
* Max sustainable RPM = $\min\left(60,\; \lfloor 40,000 / 1,280 \rfloor\right) = \mathbf{31\text{ RPM}}$.
* Peak demand is `35 RPM` (`35 × 1,280 = 44,800 TPM > 40,000`) → **hits `HTTP 429` throttling!**

---

# CO2 · Module II: Foundations of Generative Models (15 Marks)

## 1. Why Transformers Replaced RNNs, Embeddings, Weight Tying & Positional Encodings

### Why Transformers Won (MidTerm Q12)
Before 2017 (*"Attention Is All You Need"*), language models used **RNNs / LSTMs**, which read text strictly one word at a time from left to right. Transformers solved both fatal RNN bottlenecks:
1. **Massive GPU Parallelism:** RNNs cannot compute step $t$ until step $t-1$ finishes. Transformers process *all* tokens in a prompt simultaneously via matrix multiplication!
2. **$O(1)$ Long-Range Path Length:** In an RNN, word #1's information must squeeze through 500 sequential hidden states to reach word #500 (vanishing gradients!). In Self-Attention, word #500 attends directly to word #1 in **one single hop**!

### The Full Transformer Assembly Line

```mermaid
flowchart LR
    IDs["1. Token IDs<br/>[15496, 995]"] --> Emb["2. Token Embedding E<br/>+ Positional Signal P<br/>(Shape: B × T × d_model)"]
    Emb --> Blk["3. L × Transformer Blocks<br/>(MHA mixes tokens;<br/>FFN thinks per token)"]
    Blk --> LN["4. Final LayerNorm<br/>+ Unembedding W_out"]
    LN --> Log["Logits z (size |V|)<br/>──► Decoding ──► Next Token"]
```

* **Token Embeddings & Weight Tying:** An embedding table $E \in \mathbb{R}^{|V| \times d}$ maps each integer token ID to a dense vector of $d$ coordinates representing its meaning. Initially, `"bank"` has the exact same vector in *"river bank"* and *"bank loan"*—the Transformer blocks turn it into a **contextual embedding**! **Weight Tying** reuses $E^T$ as the final output projection $W_{\text{out}}$, saving **`38.6M` parameters** (`50,257 × 768`) in GPT-2!
* **Why Positional Encoding Is Mandatory:** Self-Attention treats input tokens like an unordered set (**permutation-equivariant**). Without position signals, `"the teacher praised the student"` and `"the student praised the teacher"` produce identical attention scores!

### Five Positional Encoding Methods (Official Lecture Slides)
1. **Sinusoidal (Original Transformer, 2017):** Fixed sine/cosine waves at geometric frequencies (`PE(pos, 0) = sin(pos)`, `PE(pos, 1) = cos(pos)` in Q12/Q14) — zero learned parameters.
2. **Learned Absolute (BERT, GPT-2):** Trainable lookup table of size $n_{\max} \times d$ — cannot easily extrapolate past $n_{\max}$.
3. **Relative Positional Bias (T5):** Adds a learned scalar bias directly to attention scores based on distance $i - j$.
4. **RoPE — Rotary Positional Embeddings (Llama, Mistral, Qwen):** Rotates $Q$ and $K$ vectors by position-dependent angles so dot products naturally encode relative distance $i - j$.
5. **ALiBi (BLOOM, MPT):** Subtracts a fixed linear penalty proportional to $|i - j|$ from attention scores—strong length extrapolation.

---

## 2. Self-Attention Explained Deeply (Library Analogy, Math, Masks & Hand Drills)

### Plain-English Analogy — Searching a Library
Suppose you read HealthFirst's sentence: *"The patient took the medicine because **it** was prescribed."* How does the model know **"it"** refers to **"medicine"** and not **"patient"**?

Every token embedding $x$ is linearly projected into **three distinct roles** using learned matrices $W_Q, W_K, W_V$:
* **Query ($Q = XW_Q$):** *"What information am I looking for right now?"* (Your search slip: `"it"` asks *"I need a prescribable noun!"*)
* **Key ($K = XW_K$):** *"What index label is printed on my book spine?"* (`"medicine"` advertises *"prescribable substance"*)
* **Value ($V = XW_V$):** *"What actual content do I hand over if my spine matches your search slip?"*

$$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}} + M\right)V, \qquad \text{MultiHead}(Q, K, V) = \text{Concat}(\text{head}_1, \dots, \text{head}_h)\,W_O$$

```mermaid
flowchart LR
    Q["Query Q<br/>(What I want)"] --> Dot["Dot Product: Q · K^T<br/>(Compatibility scores)"]
    K["Key K<br/>(What I advertise)"] --> Dot
    Dot --> Scale["Divide by sqrt(d_k)<br/>(Resets variance to 1!)"]
    Scale --> Mask["Add Mask M<br/>(-inf on future / pad)"]
    Mask --> SM["Stable Softmax<br/>(Row weights sum to 1)"]
    SM --> Sum["Weighted Sum × Value V"]
    V["Value V<br/>(Content I deliver)"] --> Sum
```

### Four Exam-Critical Mechanics Inside Attention
1. **Why Divide by $\sqrt{d_k}$? ($d_k = 64$ Numerical Proof — Q2):** Suppose components of $q$ and $k$ are independent with mean `0` and variance `1`. Their dot product $q \cdot k = \sum_{i=1}^{d_k} q_i k_i$ has **variance equal to $d_k$** (standard deviation $\sqrt{d_k}$). At $d_k = 64$, dot products swing with std dev **`8`**! Feeding huge values like `[16, 8]` into softmax yields $\frac{e^{16}}{e^{16}+e^8} = \mathbf{99.97\%}$ on one token and `0.03%` on the rest (**softmax saturation**). In the flat tail of softmax, gradients approach **zero (vanishing gradients)** and training stalls! Dividing by $\sqrt{64} = 8$ resets variance cleanly back to **`1`**.
2. **Causal Mask vs. Padding Mask & Teacher Forcing:**
   * **Causal Mask ($M_{j > i} = -\infty$):** Sets the upper triangle (future positions) to $-\infty$ before softmax so $e^{-\infty} = 0$. This **one mask turns an encoder into a decoder** and enables **teacher forcing**: during training, the model predicts *every* next token in a sentence in parallel in one single forward pass without peeking at the answer! Removing it lets the model cheat during training and collapse at inference.
   * **Padding Mask:** Sets `<PAD>` filler token columns to $-\infty$ when batching sentences of different lengths.
3. **Multi-Head Attention (MHA) Shapes & $O(n^2)$ Complexity:** Instead of one single spotlight, MHA splits $d_{\text{model}}$ into $h$ parallel heads (each width $d_k = d_{\text{model}}/h$) so Head 1 tracks syntax, Head 2 tracks pronouns, and Head 3 tracks long-range entities simultaneously.
   * **Exact Shape Trace ($B=2, T=20, d_{\text{model}}=512, h=8 \implies d_k=64$):** Input `(2, 20, 512)` → Split heads `(2, 8, 20, 64)` → Attention Score Matrix $QK^T$ **`(2, 8, 20, 20)`** *(scales **$O(T^2)$**! For LexiSum's 40-page contract with $n = 24,000$ tokens, ONE head in ONE layer computes $24,000^2 = \mathbf{576,000,000}$ scores!)* → Weighted `V` `(2, 8, 20, 64)` → Concat + $W_O$ → **`(2, 20, 512)`**.
4. **Attention Heatmaps, Attention Sinks & Entropy:** In real models (GPT-2/BERT), rows = query tokens and columns = key tokens. Common learned patterns include **previous-token heads** (bright stripe just below the diagonal) and **attention sinks** (heads dumping idle probability onto token 0 / `[CLS]`). Row entropy $H(w) = -\sum_j w_j \log w_j$ measures spread ($H = 0$ means 100% focus on a single token).

### Whiteboard Worked Attention Drills ($d_k = 2, \sqrt{2} \approx 1.414$)
1. **HealthFirst Q4 (*"it"* attending to `patient`, `medicine`, `prescribed`):** $q=[1,1]$, $K=[[1,0],[2,1],[0,1]]$, $V=[[1,0],[0,1],[1,1]]$:
   * Raw scores $q \cdot k$: `[1, 3, 1]` → Scaled ($\div 1.414$): `[0.707, 2.121, 0.707]`
   * Exponentials: $e^{0.707}=2.028$, $e^{2.121}=8.342$, $e^{0.707}=2.028$ (Sum = `12.398`)
   * Weights: **`[0.164, 0.673, 0.164]`** (`"medicine"` captures **67.3%**!)
   * Output: $0.164[1,0] + 0.673[0,1] + 0.164[1,1] = \mathbf{[0.328,\; 0.837]}$.
2. **LexiSum Q6 (*"rent"* attending to `tenant`, `pays`, `rent`):** $q=[1,2]$, $K=[[1,0],[0,1],[1,1]]$, $V=[[2,0],[0,2],[1,1]]$:
   * Raw scores: `[1, 2, 3]` → Scaled: `[0.707, 1.414, 2.121]` → Exp: `[2.028, 4.113, 8.342]` (Sum = `14.483`)
   * Weights: **`[0.140, 0.284, 0.576]`** (`"tenant"` lowest at 14.0%) → Output: **`[0.856, 1.144]`**.
3. **Q18 ($q=[1,0], K=[[1,0],[0,1]], V=[[2,0],[0,2]]$):** Raw `[1, 0]` → Scaled `[0.707, 0]` → Exp `[2.028, 1.000]` (Sum `3.028`) → Weights **`[0.670, 0.330]`** → Output **`[1.340, 0.660]`**.
4. **Q20 ($q=[1,1], K=[[1,0],[0,1]], V=[[2,1],[1,3]]$):** Raw `[1, 1]` → Equal scaled `[0.707, 0.707]` → Weights **`[0.5, 0.5]`** → Output **`[1.5, 2.0]`**.

```python
import numpy as np

def masked_attention(Q, K, V, causal=True):
    d_k = Q.shape[-1]
    scores = (Q @ K.T) / np.sqrt(d_k)
    if causal:
        scores = np.where(np.triu(np.ones_like(scores, dtype=bool), k=1), -1e9, scores)
    scores -= np.max(scores, axis=-1, keepdims=True)  # Prevents exp() overflow
    weights = np.exp(scores) / np.sum(np.exp(scores), axis=-1, keepdims=True)
    return weights, weights @ V
```

---

## 3. Inside One Transformer Block, Parameter Counting & The 3 Model Families

```text
Input x ──┬──► Pre-Norm LayerNorm ──► Masked Multi-Head Attention (ONLY place tokens talk!) ──► (+) ──┐
          └───────────────────────────── Residual Highway 1 ──────────────────────────────────────┘   │
                                                                                                      ▼
Output  ◄── (+) ◄── FFN / MLP (4d GELU or 8/3d SwiGLU: per-token factual memory) ◄── Pre-Norm LN ◄───┴─┐
             └───────────────────────────── Residual Highway 2 ────────────────────────────────────────┘
```

* **Why Residual Shortcuts (`x + sublayer(x)`)?** Provide an unobstructed highway for gradients to flow backward across 32–100+ stacked layers without vanishing.
* **Why Pre-Norm LayerNorm?** Normalizes each token vector across its $d_{\text{model}}$ features *before* each sublayer, stabilizing deep training far better than original Post-Norm.
* **Parameter Count Formulas (MidTerm Q14 *EduTranslate*):**
  * **1 Transformer Block $\approx 12 d^2$:** **$4 d^2$** in Attention ($W_Q, W_K, W_V, W_O \in \mathbb{R}^{d\times d}$) + **$8 d^2$** in FFN (2-matrix $4d$ GELU: $d\cdot 4d + 4d\cdot d = 8d^2$, or 3-matrix $\frac{8}{3}d$ SwiGLU: $3\cdot \frac{8}{3}d^2 = 8d^2$). At $d=512$, 1 block $\approx \mathbf{3.15\text{M}}$ params.
  * **Full Tied Model (ignoring small biases/LN):** $N \approx V \cdot d + n_{\max} \cdot d + L \cdot 12 d^2$.
  * *Check (`L=4, d=256, V=16,000, n_max=256`):* `16,000×256 (4,096,000) + 256×256 (65,536) + 4×12×256² (3,145,728) =` **`7,307,264` (~7.31M params)**.

### The Three Transformer Architecture Families (Verified HF Hub Specs)

| Family | Analogy | Attention Mechanism | Pre-training Objective | Canonical Model & Params | Best Real-World Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Encoder-Only** | **Reader with a highlighter** (sees full sentence at once) | Bidirectional (all tokens see all tokens) | Masked Language Modeling (`[MASK]`) | **BERT-base (`110.1M`)** | Sentiment/clause classification, NER, dense RAG embeddings (`all-MiniLM-L6-v2`) |
| **Decoder-Only** | **Writer typing left-to-right** | Causal (past tokens only) | Causal Language Modeling (next token) | **GPT-2 (`124M` tied)**, Llama, Claude | Chat, code generation, open-ended reasoning, fast **KV-cache** serving |
| **Encoder–Decoder** | **Translator** (reads full source, then writes target) | Bidirectional encoder + causal decoder + **Cross-Attention** ($Q_{\text{dec}}, K_{\text{enc}}, V_{\text{enc}}$) | Span corruption (fill missing spans) | **T5-base (`222.9M`)**, Flan-T5 | Translation (EN → HI/TE), faithful summarization, structured rewriting |

---

## 4. Decoding Controls, Scaling Laws, LoRA/QLoRA & Alignment

### Choosing the Next Token (Decoding)
1. **Greedy Decoding:** Always picks `argmax` (highest logit). Fast and consistent, **but** can get trapped in repetition loops and misses higher-probability whole sentences.
2. **Beam Search (`B` beams, e.g., `B=2`):** Tracks the top $B$ partial sequences by cumulative log-probability (with length penalty). Excellent for translation and summarization; overly generic/bland for creative chat.
3. **Temperature ($T$):** Divides shifted logits by $T$: $z'_i = (z_i - \max z) / T$.
   * **$T < 1$** (`0.2` for factual FAQ/code): sharpens the tallest peak → safer, more factual.
   * **$T > 1$** (`1.1` for brainstorming): flattens distribution → more surprising, **higher hallucination risk**.
   * *FoodDash Q9 Check (`logits [2.0, 1.0, 0.0]` for `["30", "20", "45"]`):*
     * At $T = 1.0$: $e^2=7.389, e^1=2.718, e^0=1.000$ (sum `11.107`) → **`[66.5%, 24.5%, 9.0%]`**.
     * At $T = 0.5$: scaled `[4, 2, 0]` $\implies e^4=54.598, e^2=7.389, e^0=1.000$ (sum `62.987`) → **`[86.7%, 11.7%, 1.6%]`**.
4. **Top-$k$ vs. Top-$p$ (Nucleus Sampling):** Fixed **Top-$k$** blindly keeps $k$ tokens even when the model is 99% certain of token #1 (admitting $k-1$ junk tokens!). **Top-$p$** keeps the smallest set of top tokens whose cumulative probability reaches $p$ (e.g., `0.90`)—**shrinking automatically when confident and widening when creative!**
5. **Exact Hugging Face `transformers` Warper Order (Verified via DeepWiki `GenerationMixin._get_logits_processor`):**
   * When `do_sample=True`, sampling warpers run strictly in order:
     **`Temperature → TopH → TopK → TopP → MinP → Typical → Epsilon → Eta`** (Temperature skipped at `1.0`; TopK skipped at `0`; TopP skipped at `1.0`).
   * **Important Error:** Passing `temperature=0.0` with `do_sample=True` raises a **`ValueError`** (`TemperatureLogitsWarper` rejects non-positive values) — always set **`do_sample=False`** for greedy decoding!
   * **Exam Myth Buster:** `T = 0` (greedy) does **NOT** eliminate hallucinations (the #1 most probable word can still be wrong!) and does **NOT** guarantee bitwise-identical outputs on hosted GPU APIs (batch-size floating-point variance).

### Scaling Laws, PEFT (LoRA / QLoRA) & Alignment Ladder
* **Compute Scaling:** $C \approx 6 N D$ FLOPs ($N =$ parameters, $D =$ training tokens). **Chinchilla Optimal** ($D \approx 20N$) minimizes *training* cost; **Llama Inference-Optimal** deliberately over-trains smaller models far past $20N$ so serving millions of users is dramatically cheaper and faster.
* **Fine-Tuning & LoRA / QLoRA:** Full Fine-Tuning updates all weights (massive VRAM, catastrophic forgetting risk). **LoRA (Low-Rank Adaptation)** freezes base weights $W \in \mathbb{R}^{d\times d}$ and trains two tiny low-rank matrices $B \in \mathbb{R}^{d\times r}, A \in \mathbb{R}^{r\times d}$ ($r \ll d$):
  $$W_{\text{adapted}} = W + B \cdot A$$
  * *Math Check ($d=4096, r=8$):* Trains only $2 \times 4096 \times 8 = \mathbf{65,536}$ parameters vs. $4096^2 = \mathbf{16.8\text{M}}$ (**just `0.4%`**!). **QLoRA** runs LoRA on top of a 4-bit quantized base model so you can fine-tune a 7B–65B LLM on a single GPU!
* **Prompting vs. RAG vs. Fine-Tuning (Try Cheapest First!):**
  1. **Prompting / Few-Shot (`ADR-001`):** Always try first—zero training cost, instant iteration.
  2. **RAG:** Best when knowledge changes frequently, is private, or **requires verifiable citations**.
  3. **SFT / LoRA:** Best for locking consistent **style, formal tone, or structured output format** (not injecting fast-changing facts!).
  4. **Preference Alignment (`RLHF/PPO` vs. `DPO` vs. `RLAIF`):** Teaches **safety boundaries & refusal** (e.g., stopping LexiSum from giving unauthorized legal advice). **RLHF/PPO** trains a separate Reward Model + online RL with KL penalty (powerful, but complex/VRAM-heavy and prone to **reward hacking** & **sycophancy**). **DPO (Direct Preference Optimization)** trains directly on `(prompt, chosen, rejected)` pairs via a closed-form loss—**no separate reward model**, less VRAM, and far more stable!
* **`ADR-001` (`v0.2`):** Sweep `(T, top_k, top_p)` across the Golden Question Set, count 5 failure types (*Hallucination, Repetition, Format Violation, Truncation, Off-Topic*), lock measured defaults (`T=0.2, top_p=0.9, max_tokens=400`, clamped overrides), and record a revisit trigger for `v0.3` RAG.

---

# CO3 · Module III: Text Representations, Vector Stores & The RAG Pattern (15 Marks)

## 1. Classical Text Representations & Word2Vec (MidTerm Q22)

Imagine analyzing 3 course-feedback sentences:
`D1: "The teaching methodology is excellent."` · `D2: "The teaching methodology needs improvement."` · `D3: "The course content is excellent."`
*(9 unique lowercase vocabulary words: `[the, teaching, methodology, is, excellent, needs, improvement, course, content]`)*

1. **One-Hot Encoding:** Every word becomes a length-$|V|$ vector with a single `1` and all other entries `0` (e.g., `"excellent"` = `[0,0,0,0,1,0,0,0,0]`). *Fatal flaw:* Huge sparse vectors and **every two different words are orthogonal (dot product = `0`)**—`"excellent"` is no closer to `"great"` than to `"table"`!
2. **Bag of Words (BoW):** Counts each vocabulary word per document (`D1 = [1,1,1,1,1,0,0,0,0]`).
3. **TF-IDF (Term Frequency – Inverse Document Frequency):** Multiplies word frequency by rarity $\text{IDF}(t) = \ln(N / \text{df}(t))$ so ultra-common words like `"the"` (`IDF = 0`) fade away while distinctive words stand out.
4. **Two Fatal Limitations of One-Hot / BoW / TF-IDF:**
   * High-dimensional, sparse, and blind to synonyms.
   * **Completely Order-Blind:** `"The student teaches the teacher"` and `"The teacher teaches the student"` have **100% identical BoW and TF-IDF vectors**, even though their meanings are reversed! *(Solved by sequence-aware Transformers with positional encoding.)*

### Word2Vec — Dense Learned Embeddings (CBOW vs. Skip-gram)
Instead of sparse counts, Word2Vec trains a shallow neural network on local context windows (e.g., `"The student learns machine learning"`) so words used in similar contexts land near each other in dense vector space:

```text
CBOW (Continuous Bag of Words):   Context [student, machine] ──► Avg Embedding ──► Softmax ──► Target "learns"
Skip-gram:                        Target  ["learns"]         ──► Embedding     ──► Softmax ──► Context [student, machine]
```

| Dimension | **CBOW** (Context → Target) | **Skip-gram** (Target → Context) |
| :--- | :--- | :--- |
| **Direction** | Predicts center target word from surrounding context words | Predicts surrounding context words from one center word |
| **Speed & Strength** | Faster to train; smooths representations for **frequent words** | Slower, but excels on **smaller datasets & rare words** |

---

## 2. Sparse Search (TF-IDF / BM25) vs. Dense Semantic Embeddings & Hybrid Search

**The Open-Book Exam Analogy:** An ungrounded LLM takes a closed-book exam using fuzzy memory. **RAG (Retrieval-Augmented Generation)** turns it into an **open-book exam**: search your verified notes first, paste the exact relevant passages `[S1], [S2]` into the prompt, and require cited answers!

| Dimension | Sparse Lexical (**TF-IDF / BM25**) | Dense Semantic (**Sentence-Transformers**) |
| :--- | :--- | :--- |
| **How It Works** | Exact keyword matching; BM25 improves TF-IDF with **term-frequency saturation ($k_1$)** (repeating a word 50× stops cheating!) and **document-length normalization ($b$)** | Encodes full chunks into dense float vectors: **`all-MiniLM-L6-v2` (`22.7M` params, `384-d`, BERT)** or **`all-mpnet-base-v2` (`109.5M` params, `768-d`, MPNet)**; compares via Cosine Similarity $\cos(\mathbf{u},\mathbf{v}) = \frac{\mathbf{u}\cdot\mathbf{v}}{\|\mathbf{u}\|\|\mathbf{v}\|}$ |
| **Superpower** | **Exact codes, error numbers, acronyms, drug doses** (`"Paracetamol 500mg"`, `"HTTP 429"`, `"G.O. 112"`) | **Synonyms, paraphrases, conceptual meaning** (`"hyperglycaemia"` matches `"high blood sugar"` with **zero shared words**!) |
| **Classic Failure** | **MediFind Q7:** `"medicine for hyperglycaemia"` scores **`0`** on every chunk! Also `"why can binary search overflow?"` wrongly ranks `"Stack Overflow"` #1! | Can miss rare exact IDs or domain codes absent from pretraining |

### Whiteboard Drills — TF-IDF, Cosine Similarity & Hybrid Search (Q7 & Q15)
1. **TF-IDF & Zero-Overlap Trap (MediFind Q7, $N=4$):** `D1`: fever cough paracetamol · `D2`: diabetes insulin · `D3`: high blood sugar insulin · `D4`: cough syrup.
   * For `Q1 = {insulin, high, sugar}`: $\text{idf}(\text{insulin})=\ln(4/2)=0.693$, $\text{idf}(\text{high})=\text{idf}(\text{sugar})=\ln(4/1)=1.386$ → `D3 = 0.693 + 1.386 + 1.386 = 3.466` (#1) > `D2 = 0.693` > `D1 = D4 = 0`.
   * For `Q2 = "medicine for hyperglycaemia"`: **TF-IDF scores `0` on ALL 4 docs**, while dense cosine (`q2=[0.60, 0.80]`) ranks `D3 = 1.000` (#1) and `D2 = 0.936` (#2)!
2. **Cosine Similarity by Hand (Q15 — `Q=[1,2,3]` vs. `D1=[2,3,4], D2=[1,0,1], D3=[1,2,2]`):**
   * $\|Q\| = \sqrt{1+4+9} = \sqrt{14} \approx 3.742$.
   * `D1`: $\frac{1(2)+2(3)+3(4)}{\sqrt{14}\sqrt{29}} = \frac{20}{20.149} = \mathbf{0.993}$ (**#1**).
   * `D3`: $\frac{1(1)+2(2)+3(2)}{\sqrt{14}\sqrt{9}} = \frac{11}{11.225} = \mathbf{0.980}$ (#2).
   * `D2`: $\frac{1(1)+2(0)+3(1)}{\sqrt{14}\sqrt{2}} = \frac{4}{5.292} = \mathbf{0.756}$ (#3).
3. **Two Ways to Combine Hybrid Scores:**
   * **Min-Max Normalized Blend ($\alpha = 0.6$):** Normalize sparse scores to $[0,1]$ (`(s - lo)/(hi - lo)` → `D1=0, D2=0.200, D3=1.000, D4=0`), then $\text{hybrid} = 0.6\cdot\text{dense} + 0.4\cdot\text{sp\_norm}$ → `D3 = 0.54+0.40 = 0.940` > `D2 = 0.51+0.08 = 0.590` > `D1 = 0.120` > `D4 = 0.060`.
   * **Reciprocal Rank Fusion (RRF — scale-free, rank-only):** $\text{RRF}(d) = \sum_{r} \frac{1}{60 + \text{rank}_r(d)}$.

---

## 3. Ingestion, Chunking Math, Two Stores & Vector Indexing (HNSW vs. IVF)

```mermaid
flowchart TD
    Raw["Raw Docs (PDF / MD / HTML)"] --> Clean["1. Extract & Clean<br/>(Strip headers/footers, normalize UTF-8, dedupe)"]
    Clean --> Meta["2. Attach Metadata<br/>(doc_id, content_sha, dept, year, section, language)"]
    Meta --> Chunk["3. Overlapping Chunks<br/>(300–500 tok, 10–20% overlap; Small-to-Big parent links)"]
    Chunk --> Mongo["MongoDB (System of Record)<br/>Canonical docs, profiles, audit logs,<br/>idempotent re-ingestion via content_sha"]
    Chunk --> Chroma["ChromaDB (Vector Store)<br/>Embeddings + HNSW Index (explicit space='cosine'!)"]
```

* **Overlapping Chunk-Count Formula (Q15):** For document length $L$, chunk size $C$, overlap $O$ (stride $S = C - O$):
  $$\text{Number of Chunks} = \left\lceil \frac{L - C}{C - O} \right\rceil + 1$$
  * *Check (`L=1,000 words, C=200, O=50`, stride `150`):* $\lceil 800 / 150 \rceil + 1 = 6 + 1 = \mathbf{7\text{ chunks}}$.
  * *Why Overlap?* Prevents a crucial fact sitting across a chunk boundary from being cut in half! Too-small chunks lose context and bloat the index; too-large chunks dilute embeddings and waste LLM context. **Small-to-Big:** embed crisp small chunks for razor-sharp retrieval, then pull the larger parent paragraph from MongoDB into the prompt!
* **ChromaDB HNSW Internals (Verified via DeepWiki `chroma-core/chroma`):**
  * Pass settings inside `configuration={"hnsw": {...}}` on `create_collection` / `get_or_create_collection` *(note: `get_or_create_collection` ignores `configuration` if the collection already exists!)*.
  * **Exact Create-Time Defaults:** **`space = "l2"`** (**squared L2 — ALWAYS override to `"cosine"` for text embeddings!**), `max_neighbors = 16` (legacy name `M`), `ef_construction = 100`, `ef_search = 100`.
  * **Post-Creation Mutability:** ONLY `ef_search`, `num_threads`, `batch_size`, `sync_threshold`, and `resize_factor` can be updated after creation—`space`, `ef_construction`, and `max_neighbors` are **immutable once built**!
* **HNSW vs. IVF & Unified Databases:**
  * **HNSW (Chroma default):** Multi-layer proximity graph (think express highway at top layer → local street at bottom layer). Fastest high-recall queries; **high RAM**. Raising `ef_search` increases recall and latency.
  * **IVF (FAISS):** K-means groups vectors into `n_lists` clusters (library shelves); query searches only the nearest `nprobe` clusters. **Lower RAM**, pairs cleanly with **Product Quantization (PQ)**.
  * **Unified Alternatives:** **MongoDB Atlas Vector Search** (`$vectorSearch`, up to 8,192 dims) or PostgreSQL **`pgvector`** (HNSW/IVFFlat) store operational data and vectors together—eliminating dual-store sync drift!

```python
import chromadb

client = chromadb.PersistentClient(path="./chroma_db")
collection = client.get_or_create_collection(
    name="course_notes_v03",
    configuration={"hnsw": {"space": "cosine", "ef_construction": 200, "ef_search": 100, "max_neighbors": 16}}
)
```

---

## 4. End-to-End RAG, Refusal Gate, 5 Classic Failures & Isolated Evaluation

```mermaid
flowchart LR
    Q["User Query"] --> Ret["1. Hybrid Retrieve<br/>(BM25 + Chroma + Metadata Filter)"]
    Ret --> RR["2. Cross-Encoder Reranker<br/>(Lifts relevant chunks to Rank 1!)"]
    RR --> Gate{"3. Evidence Gate<br/>Top sim >= threshold?"}
    Gate -- "No (Out-of-corpus!)" --> Ref["Safe Refusal<br/>'Not in approved notes'"]
    Gate -- "Yes" --> Gen["4. Grounded Answer<br/>+ Verified [S#] Citations + Trace Log"]
```

* **5 Classic RAG Failure Modes:** (1) **Retrieval Miss** (right chunk never reached top-$k$ → fix chunking/hybrid/`ef_search`), (2) **Lost-in-the-Middle / Truncation** (right chunk buried at rank 7 of 10 → rerank & keep $k \in [3, 5]$), (3) **Ungrounded Generation** (right chunk present, LLM still hallucinated → lower $T$, strict citation prompt), (4) **Missing Refusal** (answers *"Who won IPL 2026?"* from memory → similarity threshold gate + abstention test cases), (5) **MongoDB–Chroma Sync Drift** (edited/deleted MongoDB doc leaves stale Chroma vectors → idempotent upsert/delete keyed by `doc_id` + `content_sha`).
* **Evaluating the Retriever Independently (Before Blaming the LLM!):**
  $$\text{Hit Rate}@k = \frac{\text{\# queries with } \ge 1 \text{ hit in top-}k}{|Q|}, \qquad \text{MRR} = \frac{1}{|Q|} \sum_{q=1}^{|Q|} \frac{1}{\text{rank}_{\text{first}}}$$
  $$\text{DCG}@k = \sum_{i=1}^{k} \frac{2^{\text{rel}_i} - 1}{\log_2(i + 1)}, \qquad \text{NDCG}@k = \frac{\text{DCG}@k}{\text{IDCG}@k}$$
  * **Raising $k$ (e.g., $k=5 \to 10$)** improves **Recall / Hit Rate** (catches missed chunks, at the risk of Lost-in-the-Middle & higher token bills).
  * **Adding a Cross-Encoder Reranker** scores `(query, chunk)` pairs jointly to promote relevant chunks from ranks 2–4 up to **rank 1**, sharply improving **MRR & NDCG**!

---

# KL University Mid-Term Scenario Playbook (3 × 15 Marks · CFAI Rubric)

### Q1 · CO1 Scenario (15M): Bilingual College AI Tutor (*Ravi* Telugu $1.83\times$ & *Meera* English $1.0\times$)
*Scenario:* 1,000 students (500 Telugu at $1.83\times$, 500 English at $1.0\times$) send 40 calls/mo. English averages `800 in + 200 out` tokens. Pricing: `$2.50/1M in`, `$10.00/1M out`; limit `100,000 TPM`.
* **(a) [6M · BTL3] Monthly Cost & Peak TPM:**
  * English/call = $\frac{800}{10^6}(2.50) + \frac{200}{10^6}(10.00) = \$0.0040 \implies 20,000\text{ calls} = \mathbf{\$80.00}$.
  * Telugu/call = `1,464 in + 366 out = 1,830 tok` $\implies \$0.0040 \times 1.83 = \$0.00732 \implies 20,000\text{ calls} = \mathbf{\$146.40}$.
  * **Total = `$226.40/mo`** (+41.5% over naive `$160` estimate). Peak 60 RPM Telugu = $60 \times 1,830 = \mathbf{109,800\text{ TPM} > 100,000}$ → **`HTTP 429`!**
* **(b) [5M · BTL4] Root-Cause & Dependency Resilience:** 3-byte UTF-8 + English-skewed BPE merges drive Telugu's triple penalty (+83% cost/context/latency). Wrap calls in `LLMProvider`: retry ONLY `429/5xx/timeout` via capped exponential backoff + jitter; fail fast on `400/401/403`; enforce `max_tokens` (OWASP LLM10); log `sha256(prompt)[:10]`; pair sliding window with a pinned rolling summary so Turn-1 context isn't lost.
* **(c) [4M · BTL5] Hybrid Routing:** Route routine/privacy-sensitive queries to local quantized Ollama (`7B INT4 = 3.5 GB`) and hard reasoning to hosted API; verify quality parity on the fixed `v0.1` Golden Question Set.

### Q2 · CO2 Scenario (15M): BloomLens Attention, Decoding & Alignment (`ADR-001`)
*Scenario:* Transformer (`d_model=512, h=8, B=2, T=20`). Logits `A:4, B:3, C:2, D:0`, `top_p=0.90`.
* **(a) [5M · BTL3] MHA Shapes & Block Params:** $d_k = 64$; score matrix `(2, 8, 20, 20)` scaling $O(T^2)$; 1 block $\approx 12 \times 512^2 = \mathbf{3.15\text{M}}$ params. Prove $\sqrt{64} = 8$ resets $\text{Var}(q\cdot k) = 64 \to 1$ to prevent softmax saturation/vanishing gradients, and causal mask $M_{j>i}=-\infty$ enables parallel teacher forcing without cheating.
* **(b) [6M · BTL4] Decoding Math & Top-$p$ Shrinkage:**
  * $T=1.0$: shifted `[0,-1,-2,-4]` $\to e^{z'} = [1.000, 0.368, 0.135, 0.018]$ (sum **`1.522`**) $\to P = [65.7\%, 24.2\%, 8.9\%, 1.2\%]$; $65.7 + 24.2 = 89.9\% < 90\% \implies$ nucleus **`{A, B, C}`**.
  * $T=0.5$: shifted `[0,-2,-4,-8]` $\to e^{z'} = [1.000, 0.135, 0.018, 0.0003]$ (sum **`1.154`**) $\to P = [86.7\%, 11.7\%, 1.6\%, 0.03\%]$; $86.7 + 11.7 = 98.4\% \ge 90\% \implies$ nucleus shrinks to **`{A, B}`**.
  * Note exact HF order (`Temp → TopH → TopK → TopP → ...`) and why `temperature=0.0` with `do_sample=True` raises `ValueError` (`do_sample=False` for greedy).
* **(c) [4M · BTL5] `ADR-001` & Alignment Ladder:** Sweep `(T, top_p)` on Golden Set, lock clamped defaults (`T=0.2, top_p=0.9, max_tokens=400`), and follow cheapest-first ladder: Prompting → RAG (facts) → SFT/LoRA (`0.4%` params for tone/format) → DPO (safety/refusal).

### Q3 · CO3 Scenario (15M): Cited Course RAG Service (`v0.3`)
*Scenario:* Students ask *"why can binary search overflow?"* (BM25 wrongly returns *"Stack Overflow"* #1) and *"Who won IPL 2026?"*. Four queries at $k=3$ hit at `Q1=[1], Q2=[3], Q3=[none], Q4=[1,2]`, plus a graded query `[2, 0, 1]`.
* **(a) [5M · BTL3] Isolated Retrieval Metrics:** $\text{Hit Rate}@3 = 3/4 = \mathbf{0.75}$; $\text{MRR}@3 = (1 + \frac{1}{3} + 0 + 1)/4 = \mathbf{0.583}$; for `[2, 0, 1]` gains `[3, 0, 1]` vs. ideal `[3, 1, 0]`: $\text{DCG}@3 = \frac{3}{1} + 0 + \frac{1}{2} = 3.500$, $\text{IDCG}@3 = \frac{3}{1} + \frac{1}{1.585} = 3.631 \implies \text{NDCG}@3 = \mathbf{0.964}$.
* **(b) [6M · BTL4] Architecture, Citations & Refusal:** Fix BM25 trap with `all-MiniLM-L6-v2` (384-d) + Hybrid RRF/Min-Max; MongoDB (`content_sha` idempotency) + Chroma (`space="cosine"`, note default `"l2"` & only `ef_search` editable post-creation); similarity threshold refusal gate abstains on IPL query; programmatic `[S#]` citation validator against MongoDB IDs.
* **(c) [4M · BTL5] Trade-Offs:** Contrast MongoDB+Chroma vs. Atlas Vector Search / `pgvector` (no sync drift), HNSW vs. IVF+PQ, and Cross-Encoder Reranker (boosts MRR/NDCG) vs. raising $k$ (boosts Recall/Hit Rate).
