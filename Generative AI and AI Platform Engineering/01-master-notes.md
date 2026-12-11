# Generative AI and AI Platform Engineering (CO1 to CO3)

Exam: Monday, Dec 14, 2026, 10:00 to 11:30 AM IST. Format: 45 marks in 90 minutes, split into three 15-mark scenario questions (Q1 = CO1, Q2 = CO2, Q3 = CO3). Scope: Lecture Sessions 1 to 15, Skilling Sessions 1 to 18, and all 22 mid-term question bank scenarios.

## Syllabus coverage map

| Module and sessions | CO | Topics |
| :--- | :---: | :--- |
| Module I (L1 to L5, S1 to S6) | CO1 | AI hierarchy, discriminative vs. generative models, CLIP, autoregressive next-token prediction, bigrams, softmax, cross-entropy loss, perplexity, four consequences of autoregression, closed API vs. open-weight models, 7B/8B VRAM math, hallucinations, cutoffs, fabricated citations, `LLMProvider` retries with jitter, PII hashing, OWASP LLM10, prompting patterns, Byte-BPE, WordPiece, SentencePiece, Telugu and Hindi fertility, `fit_history` trimming, $O(k^2)$ chat growth, TPM capacity |
| Module II (L6 to L10, S7 to S12) | CO2 | Why Transformers replaced RNNs, token embeddings, weight tying, five positional encodings, Q/K/V self-attention, $\sqrt{d_k}$ scaling, causal and padding masks, teacher forcing, MHA shapes and $O(n^2)$ cost, attention heatmaps and sinks, Transformer block architecture, full parameter count math, BERT vs. GPT vs. T5, greedy, beam search, temperature, top-$k$, top-$p$, Hugging Face warper order, scaling laws ($C \approx 6ND$), Chinchilla vs. Llama, LoRA/QLoRA, prompting vs. RAG vs. fine-tuning, RLHF/PPO vs. DPO, `ADR-001` |
| Module III (L11 to L15, S13 to S18) | CO3 | One-Hot, BoW, TF-IDF order blindness, Word2Vec (CBOW vs. Skip-gram), dense embeddings (`all-MiniLM-L6-v2`, `all-mpnet-base-v2`), sparse BM25 vs. dense search, cosine similarity by hand, hybrid search (Min-Max blend and RRF), ingestion, metadata, overlapping chunk count formula, small-to-big chunking, MongoDB vs. ChromaDB (HNSW defaults and mutability), FAISS IVF, Atlas Vector Search and `pgvector`, RAG refusal gate, five RAG failure modes, Hit Rate@$k$, MRR, NDCG@$k$, cross-encoder reranking |

# CO1: Module I - Generative AI, tokenization, and API engineering (15 marks)

## 1. AI hierarchy and discriminative vs. generative models

AI, machine learning, deep learning, NLP, and generative AI sit inside one another like nested boxes. Each layer narrows the problem and changes how the software behaves.

```mermaid
flowchart TD
    AI["1. Artificial Intelligence (AI)<br/>Any program doing tasks associated with human intelligence<br/>(includes fixed rule-based chess engines)"]
    ML["2. Machine Learning (ML)<br/>Learns statistical patterns from data instead of fixed if/else rules"]
    DL["3. Deep Learning (DL)<br/>Multi-layer neural networks learning layered representations"]
    NLP["4a. Natural Language Processing (NLP)<br/>Analyzing, translating, or generating human text and speech"]
    GenAI["4b. Generative AI (GenAI)<br/>Creates new text, code, images, audio, or video"]
    FM["5. Pre-trained -> Foundation Models -> LLMs<br/>Pre-trained once on massive unlabeled data, adapted to many tasks"]

    AI --> ML --> DL
    DL --> NLP
    DL --> GenAI --> FM
```

Three terms often get tangled together in exam questions (MidTerm Q19):

* A **pre-trained model** is any model trained first on a broad dataset (such as ResNet on ImageNet) before downstream reuse.
* A **foundation model** is a large self-supervised pre-trained model that adapts across many unrelated tasks without rebuilding from scratch.
* A **large language model (LLM)** is a foundation model specialized for text, almost always built on the Transformer architecture.

### Discriminative vs. generative AI (ShopEase Q3)

Take an online store called ShopEase with two separate jobs. Job one sorts product reviews into `Positive` or `Negative`. Job two writes polite apology emails for delayed refunds.

A **discriminative model** handles job one. It learns a boundary separating fixed labels: $P(y \mid x)$. Give it the same review twice and it stamps the exact same label twice. That makes it fast, cheap, and easy to unit-test.

A **generative model** handles job two. It learns the data distribution itself, $P(x)$ or $P(x_t \mid x_{<t})$, and produces brand-new token sequences one piece at a time. Outputs are probabilistic, heavier on GPUs, and require evaluation suites rather than simple equality checks.

| Dimension | Discriminative AI | Generative AI |
| :--- | :--- | :--- |
| Math objective | Decision boundary $P(y \mid x)$ | Sequence distribution $\prod_t P(x_t \mid x_{<t})$ |
| Output | Fixed label or scalar (`Positive`, `Module 2`) | Open-ended text, code, JSON, image, or audio |
| Predictability | Deterministic for identical input | Probabilistic sampling over vocabulary |
| Speed and cost | Tiny models, milliseconds, tiny bill | Heavy GPU passes, higher latency and cost |
| Best use case | 4-way syllabus topic routing, sentiment, spam | Telugu coding hints, email drafts, summaries |

Two exam traps show up repeatedly. First, routing queries into four fixed classes with an LLM wastes money and breaks determinism when a lightweight classifier solves the task better. Second, **CLIP** aligns images and text captions in a shared embedding space for search and zero-shot classification. CLIP is a multimodal embedding model rather than a generative model, so it cannot draw images or write essays on its own.

## 2. Autoregression, bigrams, softmax, loss, and perplexity

An LLM writes one token at a time. It reads the prompt, predicts the next token, appends that token to the prompt, and repeats until it emits `<EOS>` or hits `max_tokens`.

```mermaid
flowchart LR
    Ctx["Input Context<br/>'Binary search requires a'"] --> Net["Neural Network<br/>Forward Pass"]
    Net --> Logits["Raw Scores (Logits z)<br/>sorted: 5.2 | fast: 1.8 | tree: 0.4"]
    Logits --> SM["Softmax<br/>Scores -> probabilities summing to 1"]
    SM --> Sample["Decoding Rule<br/>Select 'sorted' (96%)"]
    Sample -->|"Append 'sorted' and repeat until <EOS>"| Ctx
```

### Core formulas

1. **Autoregressive chain rule:** The probability of a full sequence equals the product of each next-token probability given all earlier tokens:
   $$P(w_1, w_2, \dots, w_n) = \prod_{t=1}^{n} P(w_t \mid w_1, \dots, w_{t-1})$$
2. **Softmax:** The final layer outputs one raw score (logit $z_i$) per token in vocabulary $V$. Softmax exponentiates every score so larger logits dominate and all probabilities sum to 1:
   $$P(x_{t+1} = i \mid x_{\le t}) = \frac{e^{z_i}}{\sum_{j=1}^{|V|} e^{z_j}}$$
3. **Cross-entropy loss:** Training grades the model by checking what probability it gave to the true next token $y$:
   $$\mathcal{L} = -\log P(y \mid x_{<t})$$
   Assigning $P = 1.0$ yields loss `0`. Assigning $P = 0.01$ yields $-\ln(0.01) = 4.605$.
4. **Perplexity (PPL):** $\text{PPL} = \exp(\text{average loss})$. Perplexity measures effective confusion. $\text{PPL} = 1$ means zero surprise, while $\text{PPL} = 12$ means the model is roughly as uncertain as picking uniformly among 12 words. Lower is better.

### Worked bigram calculation (TripMate Q13)

Consider a tiny bigram model ($P(w_t \mid w_{t-1}) = \frac{\text{count}(w_{t-1}, w_t)}{\text{count}(w_{t-1})}$) trained on four lines:
`<s> book a flight </s>`, `<s> book a hotel </s>`, `<s> cancel a flight </s>`, `<s> book a cab </s>`.

* After `<s>`: `book` appears 3/4 times (`0.75`), `cancel` appears 1/4 times (`0.25`).
* After `book` or `cancel`: `a` appears with probability `1.0`.
* After `a`: `flight` = 2/4 (`0.50`), `hotel` = 1/4 (`0.25`), `cab` = 1/4 (`0.25`).
* After `flight` or `hotel`: `</s>` = `1.0`.

Now score two complete sentences:

* Seen sentence (`<s> book a flight </s>`): $0.75 \times 1.0 \times 0.50 \times 1.0 = \mathbf{0.375}$.
* Unseen sentence (`<s> cancel a hotel </s>`): $0.25 \times 1.0 \times 0.25 \times 1.0 = \mathbf{0.0625 > 0}$.

Even though `cancel a hotel` never appeared in training, chaining valid local bigrams gives it a positive probability. Fluency comes from local pattern chaining, so grammatically clean text can still be factually wrong.

### Four practical consequences of autoregression

1. **Sequential decode cost (why output costs 3x to 5x input):** Reading 1,000 input tokens runs in parallel during one single GPU pass (**prefill**). Writing 200 output tokens requires 200 sequential GPU passes (**decode**), loading billions of weights from GPU memory every single step.
2. **KV cache:** Serving engines cache past Key and Value vectors in GPU VRAM so earlier prompt tokens are never recomputed during decode. This trades memory for speed.
3. **Exposure bias:** During training the model sees ground-truth prefixes (**teacher forcing**). During generation it feeds on its own previous outputs, so one early slip compounds.
4. **No look-ahead:** Once a token is emitted, the model cannot go back and rewrite it silently.

## 3. Models as software dependencies, VRAM math, failures, and prompting

Treat an LLM endpoint like a flaky external payment gateway. It can throttle you, time out, drift after a silent vendor update, or return invalid JSON.

### Closed API vs. open-weight vs. fully open

| Access model | Examples | Control | Strengths | Trade-offs |
| :--- | :--- | :--- | :--- | :--- |
| Closed API | Gemini, GPT-4o, Claude | API parameters only | Zero GPU setup, frontier quality, instant scaling | Per-token bill, lock-in, external data governance (DPDP) |
| Open-weight | Llama 3.2, Qwen, Gemma | Download weights, self-host (Ollama, vLLM) | Full data residency, flat GPU cost, pinned versions | You manage GPUs, quantization, and licenses |
| Fully open | OLMo, Pythia | Weights, training code, and data public | Full scientific auditability | Usually trails frontier quality |

### GPU and smartphone memory math (MidTerm Q1, Q5, Q11)

Weight memory equals $\text{Parameters} \times \text{Bytes per parameter}$ (`FP32 = 4 B`, `FP16/BF16 = 2 B`, `INT8 = 1 B`, `INT4 = 0.5 B`).

* **7B on a 4 GB phone (KisanMitra Q11):** FP16 weights alone need $7 \times 10^9 \times 2 = \mathbf{14\text{ GB}}$, which cannot fit. Even INT4 (`3.5 GB`) leaves no RAM for the OS, activations, and KV cache. Run it server-side or pick a 1B to 2B model.
* **7B on a 16 GB campus GPU (DSA Tutor Q1):** FP16 uses `14 GB`, leaving only `2 GB` for CUDA overhead and concurrent student batches. Quantize to INT4 (`3.5 GB`) or use hybrid routing.
* **8B on a 24 GB hospital or insurer GPU (ClaimEase Q5):** FP16 takes `16 GB` (`8 GB` free) and INT4 takes `4 GB` (`20 GB` free). Self-hosting works well here when medical or claims data must stay on-premises.
* **Knowledge cutoff:** Neither a closed API nor an open-weight model knows this semester's updated syllabus without RAG, because both freeze at their training cutoff date.

### Three production failure classes (JanSeva Q10 and Chip Huyen Ch. 2)

1. **Factual hallucination** (invents a nonexistent `PM Digital Kisan 2.0` scheme): Two causes drive this. First, **self-delusion (snowballing)** happens because the model cannot separate trusted user facts from its own earlier tokens. Second, **SFT knowledge mismatch** happens when human trainers write answers containing facts absent from pretraining, rewarding smooth bluffing over saying "I don't know." Fix it with RAG grounding, explicit abstention rules, and low temperature.
2. **Knowledge-cutoff error** (quotes last year's housing income ceiling): Training weights predate the policy change. Fix it with RAG over live official documents.
3. **Fabricated citation** (prints `G.O. Ms. No. 999` absent from retrieved text): The model imitates citation style without verifying IDs. Fix it with a post-generation validator that checks every emitted `[S#]` or G.O. code against retrieved MongoDB chunk IDs.

### Prompting patterns and verified current SDK config (Q11, Q13, Gemini Docs)

A **system prompt** sets persistent role, tone, language, and safety boundaries (such as refusing pesticide dosages outside ICAR guidelines). A **user prompt** carries the untrusted live query. **Zero-shot** prompting gives instructions alone. **Few-shot** prompting adds 1 to 3 input/output examples. **System prompt plus strict JSON schema** is the cleanest way to parse messy text like `"Need a Hyd to Goa flight next Friday morning for 2"` into `{from, to, date, time_window, passengers}`.

```python
from google import genai
from google.genai import types
from pydantic import BaseModel

class FlightQuery(BaseModel):
    origin: str
    destination: str
    date_hint: str
    passengers: int

client = genai.Client()
response = client.models.generate_content(
    model="gemini-3.8-flash",
    contents="Need a Hyd to Goa flight next Friday morning for 2",
    config=types.GenerateContentConfig(
        system_instruction="Extract flight parameters strictly from the user message.",
        temperature=0.2,
        top_p=0.9,
        max_output_tokens=256,
        response_mime_type="application/json",
        response_schema=FlightQuery,
    ),
)
```

### Four engineering safeguards in `v0.1`

1. **Provider-agnostic adapter (`LLMProvider` Protocol):** Hide vendor SDKs and local Ollama behind one Python interface so **hybrid routing** (routine or private DPDP queries to local Ollama, hard reasoning to a frontier API) works without rewriting application code.
2. **Smart retries vs. fail-fast:** Retry ONLY transient failures (**timeouts, `HTTP 429`, `HTTP 5xx`**) using capped exponential backoff plus random jitter:
   $$\text{wait}_a = \min(\text{cap},\; \text{base} \times 2^a) + \text{jitter}$$
   For `base = 2 s`, `cap = 30 s`, and `a = 0..5`, waits are `2, 4, 8, 16, 30, 30` seconds (total `90 s`). Random jitter stops 500 throttled clients from retrying at the exact same millisecond (a thundering herd). Fail fast immediately on permanent bugs: **`400`, `401`, `403`, or context-window overflow**.
3. **12-factor secrets and five data classes:** Store keys strictly in `.env` or secret vaults, never in Git or logs. Classify data as `Public` (course notes), `Internal` (prompt templates, `EVAL.md`), `Personal` (student ID/chat, needs consent and deletion, log only `sha256(prompt)[:10]`), `Sensitive` (health/caste/finances, never collect), and `Secret` (API keys).
4. **Golden Question Set and OWASP LLM10:** Run a fixed 20+ question benchmark (`eval/golden_set.json`) on every release (`v0.1` to `v1.0`). Always pass `max_tokens` and pre-call budget caps to block **OWASP GenAI LLM10 (Unbounded Consumption)**.

```python
from typing import Protocol
import hashlib, random

class LLMProvider(Protocol):
    def complete(self, messages: list[dict], *, model: str, max_tokens: int, temperature: float) -> dict: ...

def safe_prompt_id(prompt: str) -> str:
    return hashlib.sha256(prompt.encode("utf-8")).hexdigest()[:10]

def capped_backoff_with_jitter(attempt: int, base: float = 2.0, cap: float = 30.0) -> float:
    return min(cap, base * (2 ** attempt)) + random.uniform(0, 0.5)
```

## 4. Tokenization: BPE, WordPiece, SentencePiece, and Indic fertility

Neural networks multiply numbers, so a **tokenizer** slices text into reusable subwords and maps each piece to an integer ID in vocabulary $V$ (typically 30k to 200k entries). Whole-word vocabularies blow up on rare words and typos. Character-level splitting inflates sequence length by 5x and crushes $O(T^2)$ attention. Subword splitting keeps common words whole (`"push"`) while breaking rare words into roots and suffixes (`"annoyingly"` -> `["annoy", "ing", "ly"]`).

| Algorithm | How vocabulary is built | Marker | Unknown words | Models |
| :--- | :--- | :---: | :--- | :--- |
| Byte-Level BPE | Bottom-up from 256 raw UTF-8 bytes, merging the most frequent adjacent pair | Leading space `Ġ` | Never emits `<unk>` (falls back to bytes) | GPT-2 Small (`124M` tied / `137M` safetensors, $|V|=50,257$), GPT-4o, Llama, Qwen, Gemma |
| WordPiece | Bottom-up, merging pair maximizing $\frac{\text{freq}(ab)}{\text{freq}(a)\cdot\text{freq}(b)}$; greedy longest-match encoding | Continuation `##` | Emits `[UNK]` | BERT (`110.1M`), DistilBERT, mBERT |
| SentencePiece | Raw character stream (no whitespace pre-split); Unigram prunes top-down | Explicit space `▁` (U+2581) | Viterbi split + optional byte fallback | T5 (`222.9M`), mT5, Flan-T5 |

### Worked BPE merges by hand (DSA Tutor Q1)

Corpus: `push (5)`, `pushed (3)`, `pushing (4)`, `pop (6)`, `popped (2)`, `popping (3)`. Start with single characters, weight adjacent pairs by word frequency, and break ties by first seen left-to-right:

1. **Merge 1:** `(p,u)=12`, `(u,s)=12`, `(s,h)=12`, `(p,o)=11`, `(o,p)=11`, `(i,n)=7`, `(n,g)=7`, `(e,d)=5`, `(p,p)=5`. Tie at `12` -> **`(p, u) -> pu` (12)**.
2. **Merge 2:** `(pu, s)=12`, `(s, h)=12` -> **`(pu, s) -> pus` (12)**.
3. **Merge 3:** **`(pus, h) -> push` (12)**.
4. **Merge 4:** `(p, o)=11`, `(o, p)=11` -> **`(p, o) -> po` (11)**.
5. **Merge 5:** **`(po, p) -> pop` (11)**.

Final corpus splits: `push -> [push]`, `pushed -> [push, e, d]`, `pushing -> [push, i, n, g]`, `pop -> [pop]`, `popped -> [pop, p, e, d]`, `popping -> [pop, p, i, n, g]`. Applying merges in exact learned order to unseen words gives `pushes -> ["push", "e", "s"]` and `popper -> ["pop", "p", "e", "r"]`. (For Q19 `play:5, played:3, playing:2, player:4` with `</w>`, `(p,l)=14, (l,a)=14, (a,y)=14`, so merge 1 is `(p,l) -> pl`.)

### Worked WordPiece encoding and scoring (JanSeva Q10)

Vocabulary: `{pension, scheme, ##s, apply, ##ing, ##ed, re, ##apply, ##new, ##al, eligib, ##ility, ##le, [UNK]}`. Greedy longest-match-first yields `schemes -> ["scheme", "##s"]`, `reapplying -> ["re", "##apply", "##ing"]`, `renewal -> ["re", "##new", "##al"]`, `eligibility -> ["eligib", "##ility"]`, and `aadhaar -> ["[UNK]"]`.

For pair scoring with `(e,n): ab=60, a=200, b=150`, `(s,c): ab=18, a=30, b=120`, and `(h,e): ab=50, a=100, b=200`:

* $\text{WP}(s,c) = \frac{18}{30 \times 120} = \mathbf{0.0050}$ (rank 1)
* $\text{WP}(h,e) = \frac{50}{100 \times 200} = \mathbf{0.0025}$ (rank 2)
* $\text{WP}(e,n) = \frac{60}{200 \times 150} = \mathbf{0.0020}$ (rank 3)

WordPiece reverses plain BPE's raw count order (`60 > 50 > 18`). It penalizes common letters that collide by chance and rewards rarer letters that stick together.

### Why Telugu (1.83x) and Hindi (1.58x) use more tokens than English

English ASCII characters take 1 byte in UTF-8, while Telugu and Devanagari characters take 3 bytes. Because web pretraining data is heavily English, BPE learns long whole-word merges for English (`~1.3 tokens/word`) and Romanised Hinglish, while agglutinative Indic words shatter into tiny pieces (**higher fertility**). At `1.83x`, Telugu pays three penalties at once: +83% API cost, 83% faster context exhaustion, and roughly 83% higher decode latency.

## 5. Token economics, history trimming, $O(k^2)$ chat cost, and TPM planning

$$\text{System} + \text{History} + \text{RAG Context} + \text{Question} + \text{max\_output} \le \text{Context Window}$$
$$\text{Cost}_{\text{req}} = \frac{T_{\text{in}}}{10^6} P_{\text{in}} + \frac{T_{\text{out, actual}}}{10^6} P_{\text{out}}, \qquad \text{Max RPM} = \min\!\left(\text{RPM Limit},\; \left\lfloor \frac{\text{TPM Limit}}{\text{Avg Tokens/Req}} \right\rfloor\right)$$

* **ClaimEase `fit_history` (Q5):** Window `4,096`, `system = 500`, `history = [900, 700, 1200, 800, 600]`, `question = 150`, `max_output = 800`. Fixed tokens = `1,450`, leaving `2,646` for history. Drop oldest `900` (`3,300 > 2,646`), drop `700` (`2,600 <= 2,646`). Result: `kept = [1200, 800, 600]`, `used = 4,050`, `spare = 46`. Actual input is `3,250` and actual output is `400` at `$0.40/$1.60` per million = `$0.00194/req`, `$38.80/day`, `$1,164` per 30 days. Dropping Turn 1 risks losing the user's claim ID or policy details, so pair the sliding window with a pinned entity summary.
* **TripMate $O(k^2)$ stateless chat cost (Q13):** With `k = 10` turns (`i = 1..10`), `system = 500`, and `m = 300` tokens/turn, sending full history consumes $\sum_{i=1}^{10}(500 + 300i) = 5,000 + 300(55) = \mathbf{21,500}$ tokens/session. Capping to `window = 3` sends `[1, 2, 3, 3, 3, 3, 3, 3, 3, 3]` (sum `27`), dropping total tokens to `5,000 + 8,100 = 13,100` (**39.07% saved**). Across `2,000` sessions/day at `$0.25/1M`, daily spend falls from `$10.75` to `$6.55`.
* **Mixed-language TPM cap (JanSeva Q10):** Limits `60 RPM` and `40,000 TPM`. Traffic is 60% English (`800` tok) and 40% Telugu (`2,000` tok), averaging `1,280` tok/req. Max sustainable RPM = $\lfloor 40,000 / 1,280 \rfloor = \mathbf{31\text{ RPM}}$, so a `35 RPM` spike (`44,800 TPM`) hits `HTTP 429`.

# CO2: Module II - Foundations of generative models (15 marks)

## 1. Why Transformers replaced RNNs, embeddings, weight tying, and positional encodings

RNNs and LSTMs read tokens strictly left to right. Step $t$ cannot start until step $t-1$ finishes, which starves GPUs. Long-range words also fade through hundreds of recurrent steps (vanishing gradients). Transformers solved both bottlenecks in 2017: all prompt tokens process in parallel during prefill, and self-attention connects any two positions in $O(1)$ path length.

```mermaid
flowchart LR
    IDs["1. Token IDs<br/>[15496, 995]"] --> Emb["2. Token Embedding E<br/>+ Positional Signal P<br/>(Shape: B x T x d_model)"]
    Emb --> Blk["3. L x Transformer Blocks<br/>(MHA mixes tokens;<br/>FFN processes per token)"]
    Blk --> LN["4. Final LayerNorm<br/>+ Unembedding W_out"]
    LN --> Log["Logits z (size |V|)<br/>-> Decoding -> Next Token"]
```

* **Embeddings and weight tying:** Lookup matrix $E \in \mathbb{R}^{|V| \times d}$ maps each token ID to a dense vector. Initially `"bank"` has one fixed vector in both `"river bank"` and `"bank loan"`. Transformer blocks mix context to turn it into a contextual embedding. **Weight tying** reuses $E^T$ as the final output projection $W_{\text{out}}$, saving `38.6M` parameters (`50,257 x 768`) in GPT-2.
* **Five positional encoding methods:** Self-attention treats inputs like an unordered set, so without position signals `"the teacher praised the student"` and `"the student praised the teacher"` get identical scores. Models inject order via: (1) **Sinusoidal** waves (`sin`/`cos`, zero learned params, original Transformer), (2) **Learned absolute** vectors (BERT, GPT-2), (3) **Relative positional bias** (T5), (4) **RoPE** rotating $Q$ and $K$ by position angle (Llama, Mistral, Qwen), and (5) **ALiBi** subtracting a linear distance penalty (BLOOM, MPT).

## 2. Self-attention: mechanics, scaling, masks, and hand calculations

Consider HealthFirst's sentence: `"The patient took the medicine because it was prescribed."` To resolve `"it"` to `"medicine"`, each token projects its embedding $X$ into three vectors via learned matrices $W_Q, W_K, W_V$:

* **Query ($Q = XW_Q$):** What the current token is looking for (like a library search slip).
* **Key ($K = XW_K$):** The index label each token advertises on its spine.
* **Value ($V = XW_V$):** The actual information handed over when matched.

$$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}} + M\right)V, \qquad \text{MultiHead}(Q, K, V) = \text{Concat}(\text{head}_1, \dots, \text{head}_h)\,W_O$$

```mermaid
flowchart LR
    Q["Query Q"] --> Dot["Dot Product: Q . K^T"]
    K["Key K"] --> Dot
    Dot --> Scale["Divide by sqrt(d_k)<br/>(Resets variance to 1)"]
    Scale --> Mask["Add Mask M<br/>(-inf on future / pad)"]
    Mask --> SM["Stable Softmax<br/>(Row weights sum to 1)"]
    SM --> Sum["Weighted Sum x Value V"]
    V["Value V"] --> Sum
```

### Four exam details inside attention

1. **Why divide by $\sqrt{d_k}$ ($d_k = 64$, Q2):** If $q_i, k_i$ are independent with mean 0 and variance 1, their dot product has variance $d_k = 64$ (standard deviation `8`). Huge scores like `[16, 8]` push softmax to `99.97%` on one entry (**saturation**), driving derivatives near zero (**vanishing gradients**) and stalling training. Dividing by $\sqrt{64} = 8$ resets variance back to `1`.
2. **Causal mask vs. padding mask:** A **causal mask** sets future positions ($j > i$) to $-\infty$ before softmax so $e^{-\infty} = 0$. This turns an encoder into a decoder and enables parallel **teacher forcing** during training without peeking ahead. A **padding mask** masks `<PAD>` tokens in variable-length batches.
3. **Multi-head attention (MHA) shapes and $O(n^2)$ cost:** Splitting $d_{\text{model}}$ into $h$ heads of width $d_k = d_{\text{model}}/h$ lets heads specialize in syntax, pronouns, and long-range facts simultaneously. For `B=2, T=20, d_model=512, h=8` ($d_k = 64$), the score matrix $QK^T$ has shape **`(2, 8, 20, 20)`**, growing quadratically as $O(T^2)$. On a 40-page contract with `n = 24,000` tokens (LexiSum Q6), one head in one layer computes $24,000^2 = \mathbf{576,000,000}$ scores.
4. **Attention heatmaps, sinks, and entropy:** Real GPT-2 and BERT heatmaps exhibit **previous-token heads** (a bright sub-diagonal stripe) and **attention sinks** (idle weight dumped onto token 0 or `[CLS]`). Row entropy $H(w) = -\sum_j w_j \log w_j$ equals `0` when 100% of weight sits on one token.

### Worked attention calculations ($d_k = 2, \sqrt{2} \approx 1.414$)

1. **HealthFirst Q4** (`"it"` $q=[1,1]$, `patient/medicine/prescribed` $K=[[1,0],[2,1],[0,1]], V=[[1,0],[0,1],[1,1]]$): Raw `[1, 3, 1]` -> scaled `[0.707, 2.121, 0.707]` -> exp `[2.028, 8.342, 2.028]` (sum `12.398`) -> weights **`[0.164, 0.673, 0.164]`** (`medicine` gets `67.3%`) -> output **`[0.328, 0.837]`**.
2. **LexiSum Q6** (`"rent"` $q=[1,2]$, `tenant/pays/rent` $K=[[1,0],[0,1],[1,1]], V=[[2,0],[0,2],[1,1]]$): Raw `[1, 2, 3]` -> scaled `[0.707, 1.414, 2.121]` -> exp `[2.028, 4.113, 8.342]` (sum `14.483`) -> weights **`[0.140, 0.284, 0.576]`** -> output **`[0.856, 1.144]`**.
3. **Q18** ($q=[1,0], K=[[1,0],[0,1]], V=[[2,0],[0,2]]$): Raw `[1, 0]` -> scaled `[0.707, 0]` -> exp `[2.028, 1.000]` (sum `3.028`) -> weights **`[0.670, 0.330]`** -> output **`[1.340, 0.660]`**.
4. **Q20** ($q=[1,1], K=[[1,0],[0,1]], V=[[2,1],[1,3]]$): Equal scaled scores -> weights **`[0.5, 0.5]`** -> output **`[1.5, 2.0]`**.

```python
import numpy as np

def masked_attention(Q, K, V, causal=True):
    scores = (Q @ K.T) / np.sqrt(Q.shape[-1])
    if causal:
        scores = np.where(np.triu(np.ones_like(scores, dtype=bool), k=1), -1e9, scores)
    scores -= np.max(scores, axis=-1, keepdims=True)  # Prevents exp() overflow
    weights = np.exp(scores) / np.sum(np.exp(scores), axis=-1, keepdims=True)
    return weights, weights @ V
```

## 3. Transformer block, parameter counting, and the three families

```text
Input x --+-- Pre-Norm LN --> Masked MHA (4d^2: global token mixing) --> (+) --+
          +---------------------- Residual Shortcut 1 -------------------------+
                                                                               v
Output  <-- (+) <-- FFN (8d^2: 4d GELU or 8/3d SwiGLU per token) <-- LN <------+
             +------------------- Residual Shortcut 2 -------------------------+
```

Residual connections (`x + sublayer(x)`) give gradients a direct path across dozens of layers. Pre-Norm LayerNorm normalizes each token vector before each sublayer for stable deep training.

* **One block parameter count:** $4 d^2$ (attention matrices $W_Q, W_K, W_V, W_O$) plus $8 d^2$ (FFN: $4d$ GELU or $\frac{8}{3}d$ SwiGLU) = **$\approx 12 d^2$**. At $d = 512$, one block holds `~3.15M` parameters.
* **Full tied model (EduTranslate Q14):** $N \approx Vd + n_{\max}d + L \cdot 12d^2$. For `L = 4, d = 256, V = 16,000, n_max = 256`: `4,096,000 + 65,536 + 3,145,728` = **`7,307,264` (~7.31M)**.

| Family | Mask and attention | Pre-training task | Canonical model | Best role |
| :--- | :--- | :--- | :--- | :--- |
| Encoder-only | Bidirectional | Masked LM (`[MASK]`) | BERT-base (`110.1M`) | Classification, NER, RAG embeddings (`all-MiniLM-L6-v2`) |
| Decoder-only | Causal | Causal LM (next token) | GPT-2 (`124M`), Llama | Chat, code, hints, fast KV-cache serving |
| Encoder-decoder | Bidir encoder + causal cross-attention decoder | Span corruption | T5-base (`222.9M`), Flan-T5 | Translation, faithful summarization, rewriting |

## 4. Decoding controls, scaling laws, LoRA/QLoRA, and alignment

* **Greedy vs. beam search:** Greedy selects `argmax` at every step (fast, prone to repetition loops). **Beam search** (`B` beams, such as `B = 2`) keeps the top $B$ sequences by cumulative log-probability plus length penalty, working well for translation and summaries while producing generic chat replies.
* **Temperature ($T$):** Divides shifted logits by $T$: $z'_i = (z_i - \max z) / T$. Low $T$ (`0.2`) sharpens the top choice for factual Q&A. High $T$ (`1.1`) flattens probabilities for brainstorming and raises hallucination risk. On FoodDash Q9 logits `[2.0, 1.0, 0.0]`: $T = 1.0$ gives `[66.5%, 24.5%, 9.0%]` (sum `11.107`), while $T = 0.5$ scales to `[4, 2, 0]` and sharpens to `[86.7%, 11.7%, 1.6%]` (sum `62.987`).
* **Top-$k$ vs. top-$p$ (nucleus):** Fixed top-$k$ keeps $k$ tokens even when token 1 already holds 99% probability, admitting $k-1$ noise tokens. Top-$p$ keeps the smallest top set whose cumulative probability reaches $p$, shrinking when the model is confident and widening when it is uncertain.
* **Exact Hugging Face `transformers` warper order (`GenerationMixin._get_logits_processor`):** When `do_sample=True`, warpers run strictly in this sequence: **`Temperature -> TopH -> TopK -> TopP -> MinP -> Typical -> Epsilon -> Eta`** (`temperature=1.0`, `top_k=0`, `top_p=1.0` are no-ops). Passing `temperature=0.0` with `do_sample=True` raises a **`ValueError`**. Set `do_sample=False` for greedy decoding. Also remember: `T = 0` does not eliminate hallucinations and does not guarantee bitwise determinism on hosted GPU APIs.
* **Scaling laws:** Training compute $C \approx 6ND$ FLOPs. **Chinchilla** minimizes training cost at $D \approx 20N$. **Llama** inference-optimal scaling over-trains smaller models far past $20N$ to cut serving costs across millions of users.
* **LoRA and QLoRA:** Full fine-tuning updates all weights and risks forgetting. **LoRA** freezes base weights $W$ and learns low-rank adapters $W_{\text{adapted}} = W + B \cdot A$ ($B: d\times r, A: r\times d, r \ll d$). At $d = 4096, r = 8$, LoRA trains `65,536` parameters instead of `16.8M` (**0.4%**). **QLoRA** runs LoRA atop a 4-bit quantized base model on a single GPU.
* **Adaptation ladder (cheapest first):** Try **prompting / few-shot** first (`ADR-001` locks Golden-Set defaults such as `T=0.2, top_p=0.9, max_tokens=400`). Add **RAG** for fresh or private facts requiring citations. Use **SFT / LoRA** for consistent style, formal tone, or strict format. Use **preference alignment** for safety and refusal boundaries: **DPO** trains directly on `(prompt, chosen, rejected)` pairs via a closed-form loss, avoiding RLHF/PPO's separate reward model, VRAM overhead, and reward hacking/sycophancy instability.

# CO3: Module III - Text representations, vector stores, and RAG (15 marks)

## 1. Classical text representations and Word2Vec (MidTerm Q22)

Take three course-feedback sentences: `D1: "The teaching methodology is excellent."`, `D2: "The teaching methodology needs improvement."`, `D3: "The course content is excellent."` (9 unique words: `[the, teaching, methodology, is, excellent, needs, improvement, course, content]`).

* **One-hot encoding:** Each word gets a sparse length-$|V|$ vector with a single `1` (`"excellent"` = `[0,0,0,0,1,0,0,0,0]`). Every distinct pair has dot product `0`, capturing zero semantic similarity.
* **Bag of words (BoW) and TF-IDF:** BoW counts word occurrences per document (`D1 = [1,1,1,1,1,0,0,0,0]`). TF-IDF scales counts by $\text{IDF}(t) = \ln(N / \text{df}(t))$ to down-weight filler words like `"the"`.
* **Two structural flaws:** Both representations are sparse and blind to synonyms, and both are **order-blind**. `"The student teaches the teacher"` and `"The teacher teaches the student"` yield identical BoW and TF-IDF vectors despite opposite meanings.
* **Word2Vec (CBOW vs. Skip-gram):** Trains a shallow neural network on context windows (such as `"The student learns machine learning"`) to learn dense vectors where similar words cluster together:

```text
CBOW (Context -> Target):      [student, machine] --> Avg Embedding --> Softmax --> "learns"
Skip-gram (Target -> Context): ["learns"]         --> Embedding     --> Softmax --> [student, machine]
```

**CBOW** predicts the center word from surrounding context (faster, smooths frequent words). **Skip-gram** predicts context from the center word (slower, stronger on small datasets and rare words).

## 2. Sparse BM25 vs. dense semantic embeddings and hybrid search

An ungrounded LLM takes a closed-book exam from frozen weights. **RAG (Retrieval-Augmented Generation)** turns it into an open-book exam by retrieving approved passages `[S1], [S2]` and requiring cited answers.

| Dimension | Sparse lexical (TF-IDF / BM25) | Dense semantic (Sentence-Transformers) |
| :--- | :--- | :--- |
| Mechanism | Exact term overlap; BM25 adds TF saturation ($k_1$) and length normalization ($b$) | Encodes text into dense vectors: `all-MiniLM-L6-v2` (`22.7M`, `384-d`) or `all-mpnet-base-v2` (`109.5M`, `768-d`); compares via $\cos(\mathbf{u},\mathbf{v}) = \frac{\mathbf{u}\cdot\mathbf{v}}{\|\mathbf{u}\|\|\mathbf{v}\|}$ |
| Best at | Exact drug doses, error codes, G.O. numbers, acronyms (`HTTP 429`) | Synonyms, paraphrases, conceptual queries (`"hyperglycaemia"` -> `"high blood sugar"`) |
| Failure mode | Scores `0` on zero-overlap synonyms (MediFind Q7); ranks `"Stack Overflow"` #1 for `"binary search overflow"` | Can miss rare exact IDs absent from pretraining |

```python
from sentence_transformers import SentenceTransformer

# encode() runs under @torch.inference_mode() internally
model = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")
doc_embs = model.encode(["high blood sugar insulin", "fever cough paracetamol"], normalize_embeddings=True)
query_emb = model.encode(["medicine for hyperglycaemia"], normalize_embeddings=True)
scores = model.similarity(query_emb, doc_embs)  # Pairwise cosine similarity
```

### Worked retrieval calculations (MediFind Q7 and Q15)

1. **TF-IDF (`Q1 = {insulin, high, sugar}`, $N = 4$):** `D1` (fever cough paracetamol), `D2` (diabetes insulin), `D3` (high blood sugar insulin), `D4` (cough syrup). $\text{idf}(\text{insulin}) = \ln(4/2) = 0.693$; $\text{idf}(\text{high}) = \text{idf}(\text{sugar}) = \ln(4/1) = 1.386$. Scores: `D3 = 3.466` (#1), `D2 = 0.693`, `D1 = D4 = 0`. For `Q2 = "medicine for hyperglycaemia"`, TF-IDF scores `0` on every document, while dense cosine (`q2 = [0.60, 0.80]`) ranks `D3 = 1.000` (#1) and `D2 = 0.936` (#2).
2. **Cosine similarity by hand (Q15, `Q = [1, 2, 3]`):** $\|Q\| = \sqrt{14} \approx 3.742$. `D1 = [2, 3, 4]` -> $20 / (\sqrt{14}\sqrt{29}) = \mathbf{0.993}$ (#1). `D3 = [1, 2, 2]` -> $11 / (\sqrt{14} \cdot 3) = \mathbf{0.980}$ (#2). `D2 = [1, 0, 1]` -> $4 / (\sqrt{14}\sqrt{2}) = \mathbf{0.756}$ (#3).
3. **Hybrid fusion:** Min-Max weighted blend ($\alpha = 0.6$, `sp_norm = (s - lo)/(hi - lo)`): `D3 = 0.54 + 0.40 = 0.940` > `D2 = 0.590` > `D1 = 0.120` > `D4 = 0.060`. **Reciprocal Rank Fusion (RRF)** is scale-free: $\text{RRF}(d) = \sum_r \frac{1}{60 + \text{rank}_r(d)}$.

## 3. Ingestion, chunking math, two stores, and vector indexing

```mermaid
flowchart TD
    Raw["Raw Docs (PDF / MD / HTML)"] --> Clean["1. Extract and Clean<br/>(Strip boilerplate, normalize UTF-8, dedupe)"]
    Clean --> Meta["2. Metadata Tagging<br/>(doc_id, content_sha, dept, year, section, language)"]
    Meta --> Chunk["3. Overlapping Chunks<br/>(300 to 500 tok, 10 to 20% overlap; Small-to-Big)"]
    Chunk --> Mongo["MongoDB (System of Record)<br/>Canonical docs, profiles, audit logs,<br/>idempotent updates via content_sha"]
    Chunk --> Chroma["ChromaDB (Vector Store)<br/>Embeddings + HNSW (explicit space='cosine')"]
```

* **Overlapping chunk count (Q15):** For document length $L$, chunk size $C$, and overlap $O$:
  $$\text{Chunks} = \left\lceil \frac{L - C}{C - O} \right\rceil + 1$$
  For `L = 1,000` words, `C = 200`, `O = 50` (stride `150`), this gives $\lceil 800 / 150 \rceil + 1 = \mathbf{7}$ chunks. Overlap protects facts sitting across boundaries. **Small-to-big** embeds small chunks for sharp matching and sends the larger parent window from MongoDB to the LLM.
* **ChromaDB HNSW configuration (verified against `chroma-core/chroma`):** Configure via `configuration={"hnsw": {...}}` on creation (`get_or_create_collection` ignores `configuration` if the collection already exists). Exact defaults: **`space = "l2"`** (squared L2, so set `"cosine"` explicitly for text RAG), `max_neighbors = 16`, `ef_construction = 100`, `ef_search = 100`. After creation, only `ef_search`, `num_threads`, `batch_size`, `sync_threshold`, and `resize_factor` can be changed; `space`, `ef_construction`, and `max_neighbors` are immutable.
* **HNSW vs. IVF and unified stores:** **HNSW** (Chroma default) uses a multi-layer proximity graph for fast high-recall search at high RAM cost. **IVF** (FAISS) clusters vectors via K-means (`n_lists`, searching nearest `nprobe` clusters) with lower RAM and optional Product Quantization (PQ). **MongoDB Atlas Vector Search** (`$vectorSearch`, up to 8,192 dims) and PostgreSQL **`pgvector`** colocate operational rows and vectors to remove MongoDB-Chroma sync drift.

```python
import chromadb

client = chromadb.PersistentClient(path="./chroma_db")
collection = client.get_or_create_collection(
    name="course_notes_v03",
    configuration={"hnsw": {"space": "cosine", "ef_construction": 200, "ef_search": 100, "max_neighbors": 16}}
)
```

## 4. End-to-end RAG, refusal gate, five failures, and isolated evaluation

```mermaid
flowchart LR
    Q["User Query"] --> Ret["1. Hybrid Retrieve<br/>(BM25 + Chroma + Metadata Filter)"]
    Ret --> RR["2. Cross-Encoder Reranker<br/>(Promotes relevant chunks to Rank 1)"]
    RR --> Gate{"3. Evidence Gate<br/>Top sim >= threshold?"}
    Gate -- "No (Out-of-corpus)" --> Ref["Safe Refusal"]
    Gate -- "Yes" --> Gen["4. Grounded Answer + [S#] Citations"]
```

* **Five RAG failure modes:** (1) **Retrieval miss** (fix chunking, hybrid search, `ef_search`), (2) **Lost-in-the-middle / truncation** (rerank and keep $k \in [3, 5]$), (3) **Ungrounded generation** (lower $T$, strict citation prompt), (4) **Missing refusal** on out-of-scope questions like `"Who won IPL 2026?"` (add similarity threshold gate), (5) **MongoDB-Chroma sync drift** (idempotent upsert/delete using `doc_id` and `content_sha`).
* **Isolated retrieval metrics (measure before blaming the LLM):**
  $$\text{Hit Rate}@k = \frac{\text{queries with } \ge 1 \text{ hit in top-}k}{|Q|}, \quad \text{MRR} = \frac{1}{|Q|} \sum \frac{1}{\text{rank}_{\text{first}}}, \quad \text{DCG}@k = \sum_{i=1}^{k} \frac{2^{\text{rel}_i} - 1}{\log_2(i + 1)}, \quad \text{NDCG}@k = \frac{\text{DCG}@k}{\text{IDCG}@k}$$
  Raising $k$ (such as `5 -> 10`) improves **Recall / Hit Rate** at higher token cost and lost-in-the-middle risk. Adding a **cross-encoder reranker** scores `(query, chunk)` pairs jointly to lift relevant chunks to rank 1, improving **MRR and NDCG**.

# KL University mid-term scenario playbook (3 x 15 marks)

### Q1 (CO1, 15M): Bilingual AI tutor (Ravi in Telugu 1.83x, Meera in English 1.0x)
1,000 students (500 Telugu, 500 English), 40 calls/month. English averages `800 in + 200 out` at `$2.50/1M in`, `$10.00/1M out`, `100,000 TPM` cap.
* **(a) [6M] Monthly cost and peak TPM:** English = `$0.0040/call` (`$80.00/mo`). Telugu = `1,464 in + 366 out = 1,830 tok` = `$0.00732/call` (`$146.40/mo`). Total = **`$226.40/mo`** (+41.5% over naive `$160`). Peak 60 RPM Telugu = `109,800 TPM > 100,000 TPM`, triggering `HTTP 429`.
* **(b) [5M] Root cause and client design:** 3-byte UTF-8 plus English-heavy BPE merges drive the `1.83x` penalty. Wrap calls in `LLMProvider`: retry only `429/5xx/timeout` via capped exponential backoff with jitter, fail fast on `400/401/403`, enforce `max_tokens` (OWASP LLM10), log `sha256(prompt)[:10]`, and pair sliding windows with pinned entity summaries.
* **(c) [4M] Hybrid routing:** Route routine or privacy-sensitive traffic to local quantized Ollama (`7B INT4 = 3.5 GB`) and hard queries to a hosted API, verifying parity on the fixed `v0.1` Golden Set.

### Q2 (CO2, 15M): BloomLens attention, decoding, and `ADR-001`
Transformer (`d_model=512, h=8, B=2, T=20`), logits `A:4, B:3, C:2, D:0`, `top_p=0.90`.
* **(a) [5M] MHA shapes and block params:** $d_k = 64$, score matrix `(2, 8, 20, 20)` ($O(T^2)$), one block $\approx 12 \times 512^2 = \mathbf{3.15\text{M}}$ params. Show $\sqrt{64}=8$ resets dot-product variance from `64` to `1` to prevent softmax saturation, and causal mask $M_{j>i}=-\infty$ enables parallel teacher forcing.
* **(b) [6M] Decoding math:** At $T=1.0$, shifted `[0,-1,-2,-4]` -> exp `[1.000, 0.368, 0.135, 0.018]` (sum **`1.522`**) -> `[65.7%, 24.2%, 8.9%, 1.2%]`, sum of top two = `89.9% < 90%`, so nucleus is **`{A, B, C}`**. At $T=0.5$, shifted `[0,-2,-4,-8]` -> exp `[1.000, 0.135, 0.018, 0.0003]` (sum **`1.154`**) -> `[86.7%, 11.7%, 1.6%, 0.03%]`, shrinking nucleus to **`{A, B}`**. Cite exact HF warper order and `temperature=0.0` `ValueError`.
* **(c) [4M] `ADR-001` and adaptation ladder:** Sweep `(T, top_p)` on Golden Set, lock clamped defaults (`T=0.2, top_p=0.9, max_tokens=400`), and follow cheapest-first order: prompting -> RAG -> SFT/LoRA (`0.4%`) -> DPO.

### Q3 (CO3, 15M): Cited course RAG service (`v0.3`)
Four queries at $k=3$ hit at `Q1=[1], Q2=[3], Q3=[none], Q4=[1,2]`, plus graded query `[2, 0, 1]`.
* **(a) [5M] Retrieval metrics:** $\text{Hit Rate}@3 = 3/4 = \mathbf{0.75}$; $\text{MRR}@3 = (1 + 1/3 + 0 + 1)/4 = \mathbf{0.583}$; graded `[2,0,1]` gains `[3,0,1]` vs. ideal `[3,1,0]` -> $\text{DCG}@3 = 3.500$, $\text{IDCG}@3 = 3.631$, $\text{NDCG}@3 = \mathbf{0.964}$.
* **(b) [6M] Architecture and refusal:** Fix BM25 lexical traps with `all-MiniLM-L6-v2` (384-d) + Hybrid RRF/Min-Max, MongoDB (`content_sha`), Chroma (`space="cosine"`, note `"l2"` default), similarity threshold refusal gate for out-of-corpus queries, and programmatic `[S#]` citation checks against MongoDB IDs.
* **(c) [4M] Trade-offs:** Contrast MongoDB+Chroma vs. Atlas Vector Search/`pgvector`, HNSW vs. IVF+PQ, and cross-encoder reranking (MRR/NDCG) vs. raising $k$ (Recall/Hit Rate).
