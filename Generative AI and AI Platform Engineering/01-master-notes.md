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

> **Exam Trap to Avoid:** Never say *"Just use an LLM for everything."* Using an LLM to classify emails into 4 fixed buckets is like hiring a novelist to sort envelopes—it is slower, costlier, and harder to test. Also remember: **CLIP** (which matches images and text captions using vectors) is a **multimodal embedding model, NOT a generative model**—it cannot draw new pictures or write essays on its own!

## 2. How LLMs Actually Write: Next-Token Prediction

An LLM does **not** think of a whole essay in advance and then type it out. It plays the world's most sophisticated **"guess the next word-piece"** game, one piece (**token**) at a time:

```mermaid
flowchart LR
    P["Prompt:<br/>'Binary search requires a'"] --> M["LLM Forward Pass"]
    M --> L["Raw Scores (Logits z)<br/>sorted: 5.2 | fast: 1.8 | tree: 0.4"]
    L --> S["Softmax turns scores<br/>into probabilities (%)"]
    S --> Pick["Pick next token:<br/>'sorted' (96%)"]
    Pick --> Loop["Append 'sorted' to prompt<br/>and repeat until &lt;EOS&gt;"]
```

1. **Autoregressive Chain Rule:** The probability of a whole sentence is just the product of guessing each next token given everything written so far:
   $$P(w_1, w_2, \dots, w_n) = \prod_{t=1}^{n} P(w_t \mid w_{<t})$$
2. **Softmax (Turning Raw Scores into Percentages):** The model outputs one raw score (**logit** $z_i$) for every token in its vocabulary $V$. Softmax exponentiates them so bigger scores win and all probabilities sum to $100\%$:
   $$P(x_{t+1} = i \mid x_{\le t}) = \frac{e^{z_i}}{\sum_{j=1}^{|V|} e^{z_j}}$$
3. **Training Loss & Perplexity (How We Grade the Guesser):**
   $$\text{Cross-Entropy Loss} = -\log P(\text{correct token}), \qquad \text{Perplexity} = \exp(\text{average loss})$$
   * *Plain-English Intuition:* If the model was 100% sure of the right next token ($P=1$), loss is $-\log(1)=0$ and perplexity is $1$ (zero confusion). Perplexity of $10$ means the model is roughly as confused as picking randomly among $10$ equally likely words.
4. **Why Output Tokens Cost 3×–5× More Than Input Tokens:**
   * **Prefill (Reading Your Prompt):** All 1,000 input tokens are read **in parallel in ONE single GPU pass** (like scanning a whole page at once).
   * **Decode (Writing the Answer):** Writing 200 output tokens takes **200 sequential GPU passes** (one token at a time, loading the model's weights from GPU memory every single step!).

## 3. Treating an LLM Like an Unreliable External Software Dependency (`v0.1`)

Think of calling an LLM API like calling a flaky third-party payment gateway: it can be slow, rate-limit you, go down, or even lie confidently (**hallucinate**). Good platform engineering wraps it safely.

### Open-Weight vs. Closed API vs. Fully Open Models

| Model Type | Examples | What You Control | Key Trade-Offs |
| :--- | :--- | :--- | :--- |
| **Closed API** | GPT-4o, Claude, Gemini | Nothing inside; call via HTTPS + API key | Zero GPU setup, best frontier quality; pay-per-token, vendor lock-in, external data governance (DPDP) |
| **Open-Weight** | Llama 3.2, Qwen, Gemma | Download weights & self-host (Ollama, vLLM); training data stays private | Full data privacy, predictable GPU cost; you manage GPUs & licenses |
| **Fully Open** | OLMo, Pythia | Weights + training code + training dataset all public | Maximum auditability & scientific reproducibility |

### Why Do LLMs Hallucinate? (Chip Huyen Ch. 2 — Two Textbook Causes)
1. **Self-Delusion / Snowballing:** During decoding, the model cannot tell which words came from *you* (trusted facts) and which words came from *itself* two sentences ago. One tiny early guess gets fed back as "truth" and snowballs into a confident fabricated story.
2. **SFT Knowledge Mismatch:** During fine-tuning, human trainers write fluent answers using facts the base model never learned during pretraining—unintentionally rewarding the model for **bluffing smoothly** instead of saying *"I don't know."*
* **Production Mitigations:** Ground answers with **RAG** (Module III), explicitly tell the prompt to **abstain** when unsure, cap output length (`max_tokens`), and penalize fabrication during alignment.

### Four Engineering Safeguards Built in `v0.1`
1. **Provider-Agnostic Adapter (`LLMProvider` Protocol):** Hide OpenAI and Ollama behind one identical Python interface so swapping models or doing **hybrid routing** (routine/private queries → local Ollama; hard queries → hosted API) never breaks your app.
2. **Smart Retries vs. Fail-Fast:**
   * **Retry** ONLY temporary failures: **timeouts, `HTTP 429` (rate limit), and `HTTP 5xx` (server crash)** using **exponential backoff + random jitter** (jitter prevents 500 students from retrying at the exact same millisecond—the "thundering herd").
   * **Fail fast immediately** on permanent client bugs: **`400` (bad request), `401`/`403` (bad API key), or context-window overflow**.
3. **12-Factor Secrets & Data Classification (Handout Week 1–2):**
   * Store API keys strictly in `.env` / secret managers—**never** in Git, code, or logs.
   * **Data Classes:** `Public` (course notes) · `Internal` (prompt templates, `EVAL.md`) · `Personal` (learner ID/history — needs consent, erasable, **log only truncated hash `sha256(prompt)[:10]`** instead of raw student text!) · `Sensitive` (health, caste, religion, finances — **never collected**) · `Secret` (API keys).
4. **Golden Question Set (`eval/golden_set.json`):** A fixed set of 20+ real questions with verified answers and source links, run at `v0.1` and re-run on every single release (`v0.1 → v1.0`) so you prove improvements with numbers instead of "vibes."

```python
from typing import Protocol
import hashlib, random

class LLMProvider(Protocol):
    def complete(self, messages: list[dict], *, model: str, max_tokens: int, temperature: float) -> dict: ...

def safe_prompt_id(prompt: str) -> str:
    return hashlib.sha256(prompt.encode("utf-8")).hexdigest()[:10]  # Correlate traces without storing PII

def backoff_with_jitter(attempt: int, base: float = 0.25) -> float:
    return base * (2 ** attempt) + random.uniform(0, 0.1)           # Retry ONLY 429, 5xx, timeouts
```

## 4. Tokenization: How Computers Chop Text into Numbers

Computers cannot multiply letters; they only multiply numbers. A **tokenizer** slices text into reusable chunks called **tokens** and looks up each chunk's integer **ID** in a fixed dictionary (**vocabulary** $|V| \approx 30\text{k}–200\text{k}$).

* *Why not split by whole words?* Vocabulary explodes into millions of rare words (`unbelievable`, `hyperpersonalisation`) and fails on typos.
* *Why not split by single characters?* Sequences get painfully long and lose word meaning.
* *Sweet spot — Subword Tokenization:* Common words stay whole (`"search"` = 1 token), while rare words split into meaningful building blocks (`"annoyingly"` → `["annoy", "ing", "ly"]`).

```text
Text:  "annoyingly"  ──►  Subwords: ["annoy", "ing", "ly"]  ──►  Token IDs: [24812, 278, 306]
```

### The Three Major Tokenizers (`B-W-S` Cheat Table)

| Algorithm | How It Builds Its Vocabulary | Space / Continuation Marker | Unknown Words (`<unk>`) | Famous Models |
| :--- | :--- | :--- | :--- | :--- |
| **Byte-Level BPE** *(Byte Pair Encoding)* | **Bottom-up:** starts with all **256 raw UTF-8 bytes** and repeatedly merges the **most frequent** adjacent pair | Leading space marked as **`Ġ`** (e.g., `" cat"` → `"Ġcat"`) | **NEVER emits `<unk>`** (any emoji or script breaks down to raw bytes) | GPT-2 (`137M`, $|V|=50,257$: 256 bytes + 50k merges + `<\|endoftext\|>`), GPT-4o, Llama, Qwen, Gemma |
| **WordPiece** | **Bottom-up:** merges pair $(a, b)$ that maximizes likelihood score $\frac{\text{freq}(ab)}{\text{freq}(a)\cdot\text{freq}(b)}$ (prefers pairs that strongly belong together) | Middle/end subwords start with **`##`** (`["play", "##ing"]`) | Replaces unknown characters with **`[UNK]`** | BERT, DistilBERT, mBERT |
| **SentencePiece** *(Unigram or BPE)* | **Raw stream** (doesn't assume spaces separate words—vital for Japanese/Chinese!). **Unigram** works **top-down**: starts huge and prunes the bottom 10–20% tokens causing least loss increase | Explicit space marker **`▁`** (U+2581) | Probabilistic Viterbi split + optional byte fallback | T5, mT5, Flan-T5 |

### Why Telugu & Hindi Cost More Tokens (and Money!) Than English
Imagine packing identical clothes into suitcases, except English gets vacuum-sealed compression bags while Telugu gets tiny shoeboxes:
1. **UTF-8 Byte Inflation:** Every English ASCII character takes **1 byte**; every Telugu or Devanagari (Hindi) character takes **3 bytes** in UTF-8!
2. **English-Heavy Pretraining Corpus:** Because English dominates internet text, BPE learns long whole-word merges for English (`~1.3 tokens/word`) and Romanised **Hinglish** (*"Library kahan hai?"*), while **Hindi ($1.58\times$)** and agglutinative **Telugu ($1.83\times$)** fragment into many tiny subword pieces on GPT-4o.
3. **The Triple Engineering Penalty (for Telugu at $1.83\times$):**
   * **+83% higher API cost** for the exact same question and answer.
   * **83% faster context-window exhaustion** (fewer chat turns or RAG chunks fit).
   * **~83% higher decode latency** (almost double the sequential generation steps!).

## 5. Token Economics & Step-by-Step Cost Budgeting

$$\text{Input Tokens (System + History + RAG Context + User)} + \text{Output Tokens} \le \text{Context Window}$$
$$\text{Cost}_{\text{call}} = \frac{T_{\text{in}}}{10^6} \times P_{\text{in}} + \frac{T_{\text{out}}}{10^6} \times P_{\text{out}}, \qquad \text{Peak TPM} = \text{Peak RPM} \times (T_{\text{in}} + T_{\text{out}})$$

Always pass **`max_tokens`** on every API call + a pre-call budget guard to stop runaway bills (**OWASP LLM10: Unbounded Consumption**).

---

# CO2 · Module II: Foundations of Generative Models (15 Marks)

## 1. Inside a Transformer: From Token IDs to Next-Word Logits

Think of a Transformer as an assembly line with **4 stages**:

```mermaid
flowchart LR
    IDs["1. Token IDs<br/>[15496, 995]"] --> Emb["2. Token Embedding E<br/>+ Positional Signal P<br/>(Shape: B × T × d_model)"]
    Emb --> Blk["3. N × Transformer Blocks<br/>(Attention mixes tokens;<br/>FFN thinks per token)"]
    Blk --> LN["4. Final LayerNorm<br/>+ Unembedding W_out"]
    LN --> Log["Logits z (size |V|)<br/>──► Decoding ──► Next Token"]
```

* **What is a Token Embedding ($E$)?** A lookup table turning each integer ID (like `42`) into a list of $d_{\text{model}}$ numbers (say 512 coordinates) representing its meaning—like GPS coordinates in "meaning space."
* **Why MUST We Add Positional Information ($P$)?** Self-attention looks at all words simultaneously like a bag of words—without position numbers, `"dog bites man"` and `"man bites dog"` look **100% identical**! Adding sinusoidal, learned, or **RoPE (Rotary Positional Embeddings)** stamps every word with its seat number.

## 2. Attention Made Effortless: The Library Search Analogy (Q, K, V)

Suppose you are reading: *"The trophy didn't fit in the suitcase because **it** was too big."* How does the model figure out whether **"it"** means *trophy* or *suitcase*? **Self-Attention!**

Every word creates three vectors by multiplying its embedding $X$ by learned matrices ($W_Q, W_K, W_V$):
* **Query ($Q = XW_Q$):** *"What am I looking for?"* (The word **"it"** asks: *"I need a big physical noun!"*)
* **Key ($K = XW_K$):** *"What label is on my spine?"* (*"trophy"* advertises *"singular noun, large object"*)
* **Value ($V = XW_V$):** *"What information do I actually hand over if picked?"*

$$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}} + M\right)V$$

```mermaid
flowchart LR
    Q["Query Q<br/>(What I want)"] --> Dot["Dot Product Q · K^T<br/>(Relevance score for every word)"]
    K["Key K<br/>(What I advertise)"] --> Dot
    Dot --> Scale["Divide by sqrt(d_k)<br/>(Stop scores from exploding!)"]
    Scale --> Mask["Add Mask M<br/>(-inf on future words)"]
    Mask --> SM["Softmax<br/>(Turn into % weights summing to 1)"]
    SM --> Mul["Weighted Sum with Value V"]
    V["Value V<br/>(Content I deliver)"] --> Mul
```

### Four Exam-Critical Details Inside Attention
1. **Why Divide by $\sqrt{d_k}$?** If $q$ and $k$ have unit variance, adding up $d_k$ products gives variance $\text{Var}(q\cdot k) = d_k$. If $d_k = 64$, scores swing wildly, pushing softmax to `99.9999%` on one token and `0%` on everything else (**saturation**), which makes derivatives zero (**vanishing gradients**) and stalls training. Dividing by $\sqrt{d_k}$ resets variance back to `1`.
2. **Causal Mask vs. Padding Mask:**
   * **Causal Mask ($M_{j > i} = -\infty$):** Blacks out future words (upper triangle of the score table) before softmax so $e^{-\infty} = 0$. This **one mask turns an encoder into a decoder** and lets decoders train on every token in parallel (**teacher forcing**) without peeking ahead!
   * **Padding Mask:** Blacks out `<PAD>` filler tokens in unequal-length batches.
3. **Real Attention Heatmaps & Entropy:** Rows = queries (attending), Columns = keys (attended to). In real models (BERT / GPT-2), you see **previous-token heads** (bright stripe just below the diagonal) and **attention sinks** (heads dumping idle weight onto `[CLS]` or token 0). Row entropy $H(w) = -\sum_j w_j \log w_j$ measures spread ($H=0$ means 100% focus on a single token).
4. **Multi-Head Attention (MHA) & $O(T^2)$ Memory:** Instead of one single spotlight, MHA splits $d_{\text{model}}$ into $h$ parallel heads (each width $d_k = d_{\text{model}} / h$) so Head 1 tracks grammar, Head 2 tracks pronouns, and Head 3 tracks long-range context simultaneously—then concatenates and projects via $W_O$.
   * **Exact Shape Trace** ($B=2, T=20, d_{\text{model}}=512, h=8 \implies d_k=64$):
     `X (2,20,512)` → Split heads `(2,8,20,64)` → Score matrix `QK^T` **`(2,8,20,20)`** *(grows quadratically $O(T^2)$ with sequence length!)* → Multiply `V` `(2,8,20,64)` → Concat + $W_O$ → **`(2,20,512)`**.

```python
import numpy as np

def scaled_dot_product_attention(Q, K, V, causal=True):
    scores = (Q @ K.T) / np.sqrt(Q.shape[-1])
    if causal:
        scores = np.where(np.triu(np.ones_like(scores), k=1) == 1, -1e9, scores)
    scores -= np.max(scores, axis=-1, keepdims=True)  # Shift-invariant numerical stability
    weights = np.exp(scores) / np.sum(np.exp(scores), axis=-1, keepdims=True)
    return weights @ V, weights
```

## 3. Inside One Transformer Block (Pre-Norm Architecture)

```text
Input x ──┬──► LayerNorm ──► Multi-Head Attention (ONLY place tokens talk to each other!) ──► (+) ──┐
          └───────────────────────────── Residual Shortcut 1 ──────────────────────────────────┘     │
                                                                                                     ▼
Output  ◄── (+) ◄── FFN / MLP (4d GELU or 8/3d SwiGLU: each token thinks independently!) ◄── LN ◄───┴──┐
             └───────────────────────────────── Residual Shortcut 2 ──────────────────────────────────┘
```

* **Residuals (`x + sublayer(x)`):** Highway bypass lanes so gradients flow cleanly through 32–100+ stacked layers without vanishing.
* **LayerNorm (Pre-Norm):** Normalizes each token's vector across its $d_{\text{model}}$ features so activations never explode.
* **Parameter Count Rule of Thumb:** One Transformer block has **$\approx 12 d^2$ parameters** = **$4d^2$** in Attention ($W_Q, W_K, W_V, W_O$) + **$8d^2$** in FFN (2-matrix $4d$ GELU or 3-matrix $\frac{8}{3}d$ SwiGLU). At $d=512$, 1 block $\approx 12 \times 512^2 = \mathbf{3.15\text{M}}$ parameters!

## 4. The Three Transformer Families (BERT, GPT, T5)

| Family | Analogy | Attention Mask | Pre-training Task | Best Role in an AI Tutor |
| :--- | :--- | :--- | :--- | :--- |
| **Encoder-Only (BERT)** | **Reader with a highlighter** (reads whole sentence at once) | Bidirectional (sees past + future) | Masked LM (guess `[MASK]`) | RAG embeddings (`all-MiniLM-L6-v2`), topic classification, NER |
| **Decoder-Only (GPT, Llama)** | **Writer typing left-to-right** | Causal (past only) | Causal LM (next token) | Chat explanations, code generation, reasoning, fast **KV-cache** serving |
| **Encoder–Decoder (T5, Flan-T5)** | **Translator** (reads whole source, then writes target) | Bidirectional encoder + causal decoder + **Cross-Attention** ($Q_{\text{dec}}, K_{\text{enc}}, V_{\text{enc}}$) | Span corruption (fill missing spans) | Translation, summarization, structured text rewriting |

## 5. Decoding Controls, Scaling Laws, Alignment & `ADR-001`

Once the model outputs logits $z$, **decoding** chooses the next token.
* **Temperature ($T$):** Divides shifted logits by $T$: $z' = (z - \max z)/T$.
  * **$T < 1$** (e.g., `0.2`): Sharpens the tallest peak → factual, safe, consistent.
  * **$T > 1$** (e.g., `1.2`): Flattens probabilities → creative, surprising, **hallucination-prone**.
* **Top-$k$ vs. Top-$p$ (Nucleus Sampling):**
  * **Top-$k$** blindly keeps a fixed count $k$ of top words (bad when the model is 99% certain of 1 word—$k=50$ invites 49 junk words!).
  * **Top-$p$** keeps the smallest set of top words whose cumulative probability hits $p$ (e.g., `0.90`)—**automatically shrinks when confident and expands when brainstorming!**
* **Exact Hugging Face `transformers` Order (`GenerationMixin._get_logits_processor`):**
  When `do_sample=True`, warpers run strictly in order: **`Temperature → TopH → TopK → TopP → MinP → Typical → Epsilon → Eta`** (disabled at `T=1.0`, `top_k=0`, `top_p=1.0`). Passing `temperature=0.0` with `do_sample=True` raises a **`ValueError`** — set `do_sample=False` for greedy decoding!
* **Exam Myth Buster:** `T = 0` (greedy) does **NOT** stop hallucinations (the #1 most probable word can still be wrong!) and does **NOT** guarantee bitwise identical output on hosted GPU APIs (floating-point batching differences).

### Scaling Laws & The 3-Stage LLM Lifecycle
* **Training Compute:** $C \approx 6 N D$ FLOPs ($N =$ parameters, $D =$ training tokens).
* **Chinchilla Optimal ($D \approx 20N$):** Minimizes *training* compute. **Llama Inference-Optimal:** Deliberately *over-trains smaller models* well past $20N$ tokens so serving millions of users is much cheaper and faster!
* **Three Training Stages:**
  1. **Pre-training:** Predict next token on trillions of words → fluent autocomplete base model.
  2. **Supervised Fine-Tuning (SFT):** Train on curated `(instruction, helpful answer)` pairs → follows instructions.
  3. **Preference Alignment:** **RLHF / PPO** (trains a separate Reward Model + online RL; high ceiling, memory-heavy/unstable) vs. **DPO (Direct Preference Optimization)** (closed-form loss directly on `(chosen, rejected)` pairs—**no reward model**, less VRAM, stable) vs. **RLAIF** (AI judge feedback).
* **Failure Taxonomy & `ADR-001` (`v0.2`):** Sweep `(T, top_k, top_p)` across the Golden Set, count 5 failure types (*Factual Hallucination, Repetition Loop, Format Violation, Truncation, Off-Topic Drift*), and lock measured defaults (e.g., `T=0.2, top_p=0.9, max_tokens=400`, clamped overrides) in `docs/ADR-001.md`.

### Classroom Review Numericals (Step-by-Step Whiteboard Solutions)
1. **Logits `[3, 1, 0]` at $T=1.0$ vs. $T=0.5$:**
   * At $T=1.0$: $e^3 = 20.086,\; e^1 = 2.718,\; e^0 = 1.000 \implies \text{Sum} = 23.804 \implies P = [\mathbf{84.4\%,\; 11.4\%,\; 4.2\%}]$.
   * At $T=0.5$: divide logits by $0.5 \to [6, 2, 0] \implies e^6 = 403.429,\; e^2 = 7.389,\; e^0 = 1.000 \implies \text{Sum} = 411.818 \implies P = [\mathbf{98.0\%,\; 1.8\%,\; 0.2\%}]$.
2. **Attention Weights for $q=[1,1],\; k_1=[1,0],\; k_2=[0,1],\; d_k=2$:**
   * Dot products: $q\cdot k_1 = 1(1)+1(0)=1$; $q\cdot k_2 = 1(0)+1(1)=1$.
   * Scale by $\sqrt{2} \approx 1.414 \to [0.707, 0.707]$. Equal scores → Softmax = **`[0.5, 0.5]`**!
3. **`top_k = 3` vs. `top_p = 0.85` on $P = [0.5, 0.3, 0.1, 0.07, 0.03]$:**
   * `top_k = 3`: keeps top 3 `{0.5, 0.3, 0.1}` (sum `0.90`, renormalized `[55.6%, 33.3%, 11.1%]`).
   * `top_p = 0.85`: $0.5 + 0.3 = 0.80 < 0.85$, so add 3rd ($0.80 + 0.10 = 0.90 \ge 0.85$) → keeps the exact same 3 `{0.5, 0.3, 0.1}`.

---

# CO3 · Module III: Embeddings, Vector Stores & The RAG Pattern (15 Marks)

## 1. Why RAG? The Open-Book Exam Analogy

An ungrounded LLM takes a **closed-book exam** using only fuzzy memory—so it guesses when unsure. **RAG (Retrieval-Augmented Generation)** turns it into an **open-book exam**: first search your verified course notes, paste the exact relevant paragraphs into the prompt, and force the LLM to answer *only* from those pages with citations `[S1]`.

## 2. Sparse Keyword Search (BM25) vs. Dense Semantic Embeddings

| Feature | Sparse Lexical (**TF-IDF / BM25**) | Dense Semantic (**Sentence-Transformers**) |
| :--- | :--- | :--- |
| **How it works** | Counts exact matching words (BM25 adds term-frequency saturation $k_1$ so repeating a word 50× doesn't cheat, plus doc-length normalization $b$) | Encodes meaning into a compact float vector (`all-MiniLM-L6-v2`: **22.7M params, 384-d**; `all-mpnet-base-v2`: **109.5M params, 768-d**) and compares angle via Cosine Similarity: $\cos(u,v)=\frac{u\cdot v}{\|u\|\|v\|}$ |
| **Superpower** | Exact acronyms, error codes, course IDs (`HTTP 429`) | Synonyms, paraphrases, conceptual meaning |
| **Famous Failure** | Query *"why can binary search overflow?"* wrongly ranks **Stacks** #1 because of exact word `"overflow"` in `"stack overflow"`! | Misses rare exact code numbers not seen in training |

* **Best Practice — Hybrid Search + RRF (Reciprocal Rank Fusion):** Run **both** BM25 and Dense Search, then blend rankings using $\text{RRF}(d) = \sum_r \frac{1}{60 + \text{rank}_r(d)}$!

## 3. Document Ingestion, Two Stores & Vector Indexing (HNSW vs. IVF)

```mermaid
flowchart TD
    Raw["Raw Notes (PDF / MD / HTML)"] --> Clean["1. Extract & Clean<br/>(Strip boilerplate, normalize UTF-8, dedupe)"]
    Clean --> Meta["2. Attach Metadata<br/>(doc_id, content_sha, section, language, licence)"]
    Meta --> Chunk["3. Overlapping Chunks<br/>(300–500 tok, 10–20% overlap;<br/>Small-to-Big parent links)"]
    Chunk --> Mongo["MongoDB (System of Record)<br/>Canonical docs, profiles, audit logs,<br/>idempotent updates via content_sha"]
    Chunk --> Chroma["Chroma (Vector Store)<br/>Embeddings + HNSW index (space='cosine')"]
```

* **Why Overlapping Chunks?** If an answer sits right on a page break, overlap keeps both halves connected. Too-small chunks lose context; too-large chunks dilute the embedding vector. **Small-to-Big:** embed crisp small chunks for sharp search, then pull the larger parent paragraph from MongoDB into the prompt.
* **Why Two Stores (and When to Unify)?** MongoDB is the authoritative database of record; Chroma is the fast vector search engine. In production, **MongoDB Atlas Vector Search** (`$vectorSearch`, up to 8,192 dims) or **PostgreSQL `pgvector`** (HNSW/IVFFlat) store both together to eliminate sync drift.

### Approximate Nearest Neighbor (ANN): HNSW vs. IVF
Checking every single vector one-by-one (**Exact NN**, $O(N\cdot d)$) is too slow for millions of chunks. ANN indexes trade tiny recall loss for huge speed:

| Index | Visual Mental Model | Key Tuning Knobs | Recall vs. Latency & RAM |
| :--- | :--- | :--- | :--- |
| **HNSW** *(Chroma default)* | **Express highway + local streets** (multi-layer graph: hop across cities on top layer, zoom into exact street on bottom layer) | `space` (**default `"l2"` → set `"cosine"`!**), `max_neighbors` (default `16`, legacy `hnsw:M`), `ef_construction` (`100`), `ef_search` (`100`, legacy `hnsw:search_ef`) | Raising `ef_search` ↑ recall & ↑ query latency; **high RAM**, **fastest high-recall search** |
| **IVF** *(FAISS)* | **Library shelves** (K-means groups vectors into `n_lists` clusters; query checks nearest `nprobe` shelves only) | `n_lists` (clusters), `nprobe` (clusters searched per query) | Raising `nprobe` ↑ recall with linear latency cost; **lower RAM**, pairs well with **Product Quantization (PQ)** |

```python
import chromadb

client = chromadb.PersistentClient(path="./chroma_db")
collection = client.get_or_create_collection(
    name="course_notes_v03",
    configuration={"hnsw": {"space": "cosine", "ef_construction": 200, "ef_search": 100, "max_neighbors": 16}}
)
```

## 4. End-to-End RAG, Citations, Refusal & The 5 Classic Failures

```mermaid
flowchart LR
    Q["User Query"] --> Ret["1. Hybrid Retrieve<br/>(BM25 + Chroma Top-k)"]
    Ret --> Gate{"2. Evidence Gate<br/>Top sim >= threshold?"}
    Gate -- "No (Out-of-corpus!)" --> Ref["Safe Refusal<br/>'Not in approved course notes'"]
    Gate -- "Yes" --> Ctx["3. Build Prompt Context<br/>[S1], [S2], [S3] within token budget"]
    Ctx --> Gen["4. Grounded LLM Answer<br/>+ Inline [S#] Citations + Trace Log"]
```

### The 5 Classic RAG Failure Modes (Exam Favorite!)
1. **Retrieval Miss:** Right paragraph never reached top-$k$ → fix chunk size, use Hybrid BM25+Dense, raise `ef_search` or $k$.
2. **Lost-in-the-Middle / Truncation:** Right chunk buried at rank 7 of 10 gets ignored or cut off → rerank and keep $k$ tight (`3–5`).
3. **Ungrounded Generation:** Right chunk was in prompt, yet LLM still hallucinated from memory → lower temperature (`ADR-001`), enforce strict citation instructions.
4. **Missing Refusal:** Out-of-syllabus question (*"Who won IPL 2026?"*) still gets top-$k$ irrelevant chunks and the LLM invents an answer → enforce similarity threshold gate + abstention test cases.
5. **Dual-Store Sync Drift:** Doc deleted/edited in MongoDB while stale vectors remain in Chroma → idempotent upsert/delete keyed by `doc_id` + `content_sha`.

## 5. Evaluating Retrieval Independently (Hit Rate@$k$, MRR, NDCG@$k$)

Always test the **retriever alone** before blaming the LLM!
1. **Hit Rate@$k$** (*"Did we find at least one right chunk in the top $k$?"*): $\text{Hit Rate}@k = \frac{\text{\# queries with } \ge 1 \text{ hit in top-}k}{|Q|}$.
2. **MRR (Mean Reciprocal Rank)** (*"How high up was the FIRST right chunk?"*): $\text{MRR} = \frac{1}{|Q|}\sum_{q=1}^{|Q|}\frac{1}{\text{rank}_{\text{first}}}$ (`0` if miss).
3. **NDCG@$k$** (*"How well are ALL graded chunks ranked, rewarding top slots?"*):
   $$\text{DCG}@k = \sum_{i=1}^{k}\frac{2^{\text{rel}_i} - 1}{\log_2(i+1)}, \qquad \text{NDCG}@k = \frac{\text{DCG}@k}{\text{IDCG}@k}$$

---

# KL University Mid-Term Scenario Playbook (3 × 15 Marks · CFAI Rubric)

### Q1 · CO1 Scenario (15M): Bilingual College AI Tutor (*Ravi* in Telugu & *Meera* in English)
*Scenario:* 1,000 students (500 Telugu at $1.83\times$, 500 English at $1.0\times$) send 40 calls/mo. English averages `800 in + 200 out` tokens. Pricing: `$2.50/1M in`, `$10.00/1M out`; limit `100,000 TPM`.
* **(a) [6M · BTL3] Monthly Cost & Peak TPM:**
  * English/call: $\frac{800}{10^6}(2.50)+\frac{200}{10^6}(10.00)=\$0.0040 \implies 20,000\text{ calls} = \mathbf{\$80.00}$.
  * Telugu/call: `1,464 in + 366 out = 1,830 tok` $\implies \$0.0040 \times 1.83 = \$0.00732 \implies 20,000\text{ calls} = \mathbf{\$146.40}$.
  * **Total = `$226.40/mo`** (+41.5% over naive `$160` estimate). Peak 60 RPM Telugu = $60 \times 1,830 = \mathbf{109,800\text{ TPM}} > 100,000\text{ TPM}$ → **`HTTP 429` throttling!**
* **(b) [5M · BTL4] Root-Cause & Dependency Resilience:** 3-byte UTF-8 + English-heavy BPE merges drive Telugu's $1.83\times$ triple penalty. Wrap calls in `LLMProvider`: retry `429/5xx/timeout` via exponential backoff + jitter; fail fast on `400/401/403`; set `max_tokens` (OWASP LLM10); log `sha256(prompt)[:10]` instead of raw PII.
* **(c) [4M · BTL5] Hybrid Routing:** Route routine/privacy-sensitive queries to local open-weight Ollama and complex reasoning to hosted API; validate parity on the fixed `v0.1` Golden Question Set.

### Q2 · CO2 Scenario (15M): BloomLens Attention, Decoding Failures & `ADR-001`
*Scenario:* BloomLens uses a Transformer (`d_model=512, h=8, B=2, T=20`). At `T=1.1, top_k=100` it hallucinates; at greedy on a small model it loops. Logits for a step are `A:4, B:3, C:2, D:0` (`top_p=0.90`).
* **(a) [5M · BTL3] MHA Shapes & Block Params:** $d_k=64$; score matrix `(2,8,20,20)` scaling $O(T^2)$; output `(2,20,512)`; 1 block $\approx 12\times 512^2 = \mathbf{3.15\text{M}}$ params. Justify $\sqrt{64}=8$ (unit variance, prevents saturation) and causal mask $M_{j>i}=-\infty$ (prevents peeking during teacher forcing).
* **(b) [6M · BTL4] Decoding Diagnosis & Top-$p$ Calculation:**
  * $T=1.0$: shifted `[0,-1,-2,-4]` $\to e^{z'}=[1, 0.368, 0.135, 0.018]$ (sum `1.521`) $\to P=[65.7\%, 24.2\%, 8.9\%, 1.2\%]$; $65.7+24.2=89.9\%<90\% \implies$ nucleus **`{A,B,C}`**.
  * $T=0.5$: shifted `[0,-2,-4,-8]` $\to e^{z'}=[1, 0.135, 0.018, 0.0003]$ (sum `1.154`) $\to P=[86.7\%, 11.7\%, 1.6\%, 0.03\%]$; $86.7+11.7=98.4\%\ge 90\% \implies$ nucleus shrinks to **`{A,B}`**.
  * Explain why BERT (encoder) suits classification while GPT (decoder) suits hints.
* **(c) [4M · BTL5] Evidence-Backed `ADR-001`:** Sweep `(T, top_p)` on Golden Set, log 5-category failures, lock `T=0.2, top_p=0.9, max_tokens=400` (clamped overrides), set revisit trigger for `v0.3` RAG.

### Q3 · CO3 Scenario (15M): Cited Course RAG Service (`v0.3`)
*Scenario:* Students ask *"why can binary search overflow?"* (BM25 wrongly returns *"Stack Overflow"* #1) and *"Who won IPL 2026?"*. Four golden queries at $k=3$ hit at `Q1=[1], Q2=[3], Q3=[none], Q4=[1,2]`, plus a graded query `[2, 0, 1]`.
* **(a) [5M · BTL3] Metrics by Hand:** $\text{Hit Rate}@3 = 3/4 = \mathbf{0.75}$; $\text{MRR}@3 = (1 + 1/3 + 0 + 1)/4 = \mathbf{0.583}$; $\text{DCG}@3 = 3/1 + 0 + 1/2 = 3.500$, $\text{IDCG}@3 = 3/1 + 1/1.585 = 3.631 \implies \text{NDCG}@3 = \mathbf{0.964}$.
* **(b) [6M · BTL4] Architecture & Refusal:** Fix BM25 lexical trap with `all-MiniLM-L6-v2` (384-d) + Hybrid RRF; MongoDB (`content_sha` idempotency) + Chroma (`space="cosine"`, tune `ef_search`); refusal gate (`cos_sim < threshold`) abstains on IPL query; enforce inline `[S#]` citations.
* **(c) [4M · BTL5] Store & Index Trade-off:** Contrast MongoDB+Chroma vs. Atlas Vector Search / `pgvector` (no dual-store sync drift) and HNSW (high RAM, fastest recall) vs. IVF+PQ (lower RAM).
