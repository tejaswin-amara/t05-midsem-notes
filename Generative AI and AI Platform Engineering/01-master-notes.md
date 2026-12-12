# Generative AI and AI Platform Engineering (CO1 to CO3)

* **Exam schedule:** Monday, Dec 14, 2026, 10:00 to 11:30 AM IST.
* **Format:** 45 marks in 90 minutes, split into three 15-mark scenario questions (`Q1 = CO1`, `Q2 = CO2`, `Q3 = CO3`).
* **Scope:** Lecture Sessions 1 to 15, Skilling Sessions 1 to 18, and all 22 mid-term question bank scenarios.

## Syllabus coverage map

| Module and sessions | CO | Topics |
| :--- | :---: | :--- |
| Module I (L1 to L5, S1 to S6) | CO1 | AI hierarchy, discriminative vs. generative, CLIP, autoregression, bigrams, softmax, cross-entropy loss, perplexity, 4 consequences of autoregression, closed API vs. open-weight, 7B/8B VRAM math, hallucinations/cutoffs/fabricated citations, `LLMProvider` retries + jitter, PII hashing, OWASP LLM10:2025 (`LLM06:2026`), prompting + `google-genai` JSON schema, Byte-BPE/WordPiece/SentencePiece, Telugu/Hindi fertility, `fit_history`, $O(k^2)$ chat growth, TPM capacity |
| Module II (L6 to L10, S7 to S12) | CO2 | Transformers vs. RNNs, embeddings, weight tying, 5 positional encodings, Q/K/V self-attention, $\sqrt{d_k}$ scaling, causal/padding masks, teacher forcing, MHA shapes + $O(n^2)$ cost, heatmaps/sinks/entropy, Transformer block + full param math, BERT vs. GPT vs. T5, greedy/beam/temperature/top-$k$/top-$p$, exact HF warper order, scaling laws ($C \approx 6ND$), LoRA/QLoRA, prompting vs. RAG vs. FT, RLHF/PPO vs. DPO, `ADR-001` |
| Module III (L11 to L15, S13 to S18) | CO3 | One-Hot/BoW/TF-IDF order blindness, Word2Vec (CBOW vs. Skip-gram), dense embeddings (`all-MiniLM-L6-v2` 256-tok max, `all-mpnet-base-v2` 384-tok max) vs. sparse BM25, cosine similarity by hand, hybrid search (Min-Max + RRF), ingestion/metadata, overlapping chunk formula, small-to-big, MongoDB vs. ChromaDB (HNSW defaults + mutability), FAISS IVF, Atlas Vector Search/`pgvector`, RAG refusal gate, 5 RAG failures, Hit Rate@$k$, MRR, NDCG@$k$, cross-encoder reranking |

# CO1: Module I - Generative AI, tokenization, and API engineering (15 marks)

## 1. AI hierarchy and discriminative vs. generative models

```mermaid
flowchart TD
    AI["1. Artificial Intelligence (AI)<br/>Programs performing tasks associated with human intelligence"]
    ML["2. Machine Learning (ML)<br/>Learns statistical patterns from data instead of fixed if/else rules"]
    DL["3. Deep Learning (DL)<br/>Multi-layer neural networks learning layered representations"]
    NLP["4a. Natural Language Processing (NLP)<br/>Analyzing, translating, or generating human text and speech"]
    GenAI["4b. Generative AI (GenAI)<br/>Creates new text, code, images, audio, or video"]
    FM["5. Pre-trained -> Foundation Models -> LLMs<br/>Pre-trained once on massive unlabeled data, adapted to many tasks"]

    AI --> ML --> DL
    DL --> NLP
    DL --> GenAI --> FM
```

* **Model progression (MidTerm Q19):**
  * **Pre-trained model:** Any model trained first on a large dataset (such as ResNet on ImageNet) before downstream reuse.
  * **Foundation model:** A large self-supervised pre-trained model adapted across many unrelated tasks without rebuilding.
  * **Large language model (LLM):** A foundation model specialized for text, almost always built on the Transformer architecture.
* **Discriminative vs. generative AI (ShopEase Q3):**
  * **Discriminative AI ($P(y \mid x)$):** Learns a decision boundary between fixed classes (such as `Positive` vs. `Negative` reviews or 4-way syllabus topic routing). Outputs are deterministic, cheap, fast, and easy to unit-test.
  * **Generative AI ($P(x_t \mid x_{<t})$):** Learns the data distribution itself to write brand-new sequences (such as refund apology emails or Telugu code hints). Outputs are probabilistic, GPU-heavy, and require evaluation suites.
* **Two common exam traps:**
  * Routing text into four fixed classes with an LLM wastes compute and breaks determinism when a small classifier solves it better.
  * **CLIP** maps images and text captions into one shared embedding space for search and classification. It is a multimodal embedding model rather than a generative model, so it cannot draw images or write essays on its own.

| Dimension | Discriminative AI | Generative AI |
| :--- | :--- | :--- |
| Math objective | Decision boundary $P(y \mid x)$ | Sequence distribution $\prod_t P(x_t \mid x_{<t})$ |
| Output | Fixed label or scalar | Open-ended text, code, JSON, image, or audio |
| Predictability | Deterministic for identical input | Probabilistic sampling over vocabulary |
| Speed and cost | Tiny models, milliseconds, tiny bill | Heavy GPU passes, higher latency and cost |
| Best use case | 4-way topic routing, sentiment, spam | Code hints, email drafts, summaries |

## 2. Autoregression, bigrams, softmax, loss, and perplexity

```mermaid
flowchart LR
    Ctx["Input Context<br/>'Binary search requires a'"] --> Net["Neural Network<br/>Forward Pass"]
    Net --> Logits["Raw Scores (Logits z)<br/>sorted: 5.2 | fast: 1.8 | tree: 0.4"]
    Logits --> SM["Softmax<br/>Scores -> probabilities summing to 1"]
    SM --> Sample["Decoding Rule<br/>Select 'sorted' (96%)"]
    Sample -->|"Append 'sorted' and repeat until <EOS>"| Ctx
```

* **Core equations:**
  * **Autoregressive chain rule:** $P(w_1, w_2, \dots, w_n) = \prod_{t=1}^{n} P(w_t \mid w_1, \dots, w_{t-1})$.
  * **Softmax:** Converts raw logits $z_i$ across vocabulary $V$ into positive probabilities summing to 1:
    $$P(x_{t+1} = i \mid x_{\le t}) = \frac{e^{z_i}}{\sum_{j=1}^{|V|} e^{z_j}}$$
  * **Cross-entropy loss:** $\mathcal{L} = -\log P(y \mid x_{<t})$ (`P = 1.0 -> loss 0`; `P = 0.01 -> loss 4.605`).
  * **Perplexity (PPL):** $\text{PPL} = \exp(\text{average loss})$. Measures effective confusion (`PPL = 1` means zero surprise; `PPL = 12` equals uniform uncertainty across 12 words; lower is better).
* **Worked bigram calculation (TripMate Q13):**
  * Corpus: `<s> book a flight </s>`, `<s> book a hotel </s>`, `<s> cancel a flight </s>`, `<s> book a cab </s>`.
  * Probabilities: $P(\text{book}\mid\langle s\rangle) = 0.75$, $P(\text{cancel}\mid\langle s\rangle) = 0.25$, $P(\text{a}\mid\text{book}) = P(\text{a}\mid\text{cancel}) = 1.0$, $P(\text{flight}\mid\text{a}) = 0.50$, $P(\text{hotel}\mid\text{a}) = 0.25$, $P(\langle/s\rangle\mid\text{flight/hotel}) = 1.0$.
  * Seen sentence (`<s> book a flight </s>`): $0.75 \times 1.0 \times 0.50 \times 1.0 = \mathbf{0.375}$.
  * Unseen sentence (`<s> cancel a hotel </s>`): $0.25 \times 1.0 \times 0.25 \times 1.0 = \mathbf{0.0625 > 0}$.
  * Takeaway: Chaining locally valid pairs gives unseen statements positive probability, so grammatical fluency does not guarantee factual truth.
* **Four practical consequences of autoregression:**
  * **Sequential decode cost:** Reading 1,000 input tokens runs in parallel in one GPU pass (**prefill**); writing 200 output tokens requires 200 sequential GPU passes (**decode**), loading weights from HBM every step. That is why output tokens cost 3x to 5x input tokens.
  * **KV cache:** Stores past Key and Value vectors in GPU VRAM so earlier tokens are never recomputed during decode (trades memory for speed).
  * **Exposure bias:** Trained with true prefixes (**teacher forcing**) but generates from its own earlier tokens, so early slips compound.
  * **No look-ahead:** Emitted tokens cannot be erased or rewritten silently.

## 3. Models as software dependencies, VRAM math, failures, and prompting

* **Access models:**
  * **Closed API** (Gemini, GPT-4o, Claude): Zero GPU ops, frontier quality, instant scale; trade-offs are per-token bills, lock-in, silent updates, and external data governance (DPDP).
  * **Open-weight** (Llama 3.2, Qwen, Gemma): Self-host via Ollama/vLLM for full privacy, pinned versions, and flat GPU cost; you manage GPUs, quantization, and licenses.
  * **Fully open** (OLMo, Pythia): Weights, training code, and training datasets are public for maximum auditability.
* **VRAM math ($\text{Params} \times \text{Bytes/Param}$: `FP32 = 4 B`, `FP16/BF16 = 2 B`, `INT8 = 1 B`, `INT4 = 0.5 B`):**
  * **7B on 4 GB phone (KisanMitra Q11):** FP16 needs `14 GB` (impossible). Even INT4 (`3.5 GB`) leaves no room for OS, activations, and KV cache -> host on server or pick a 1B to 2B model.
  * **7B on 16 GB GPU (DSA Tutor Q1):** FP16 takes `14 GB` (`2 GB` left for CUDA and batches) -> quantize to INT4 (`3.5 GB`) or use hybrid routing.
  * **8B on 24 GB GPU (ClaimEase Q5):** FP16 takes `16 GB` (`8 GB` free) and INT4 takes `4 GB` (`20 GB` free) -> practical on-prem host for private medical or claims data.
  * **Knowledge cutoff:** Neither closed nor open models know this semester's updated syllabus without RAG.
* **Three production failure classes (JanSeva Q10 + Chip Huyen Ch. 2):**
  * **Factual hallucination** (invents `PM Digital Kisan 2.0`): Driven by **self-delusion/snowballing** (cannot distinguish user facts from own past tokens) and **SFT knowledge mismatch** (annotators unintentionally reward bluffing). Fix: RAG grounding, abstention rules, low temperature.
  * **Knowledge-cutoff error** (quotes last year's housing ceiling): Frozen training weights. Fix: RAG over live versioned documents.
  * **Fabricated citation** (invents `G.O. Ms. No. 999`): Imitates citation format without checking IDs. Fix: post-generation validator verifying every `[S#]` or G.O. code against retrieved MongoDB IDs.
* **Prompting patterns (Q11, Q13) and verified `google-genai` SDK structured output:**
  * **System prompt** sets persistent role, language, and safety boundaries; **user prompt** carries untrusted live input.
  * **Hierarchy:** Zero-shot (instructions only) < Few-shot (1 to 3 examples) < **System prompt + strict JSON schema** (best for extracting `{from, to, date, time_window, passengers}`).

```python
# Uses google-genai (current SDK, replacing deprecated google-generativeai)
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

* **Four engineering safeguards (`v0.1`):**
  * **Provider-agnostic adapter (`LLMProvider`):** Hides hosted APIs and local Ollama behind one Python protocol for **hybrid routing** (private/routine queries -> local Ollama; hard queries -> frontier API).
  * **Smart retries vs. fail-fast:** Retry ONLY **timeouts, `HTTP 429`, `HTTP 5xx`** via $\text{wait}_a = \min(\text{cap},\; \text{base} \times 2^a) + \text{jitter}$ (`base=2 s, cap=30 s, a=0..5` -> `2, 4, 8, 16, 30, 30` = `90 s`; jitter prevents synchronized thundering-herd retries). Fail fast on `400`, `401`, `403`, or context overflow.
  * **12-factor secrets and five data classes:** Secrets live strictly in `.env`/vaults, never Git or logs. Classes: `Public`, `Internal`, `Personal` (consent, erasable, log only `sha256(prompt)[:10]`), `Sensitive` (never collect), `Secret`.
  * **Golden Question Set + OWASP Unbounded Consumption:** Fixed 20+ question benchmark (`eval/golden_set.json`) re-run every release. Always pass `max_tokens` + budget guards against **OWASP LLM10:2025** (which moved to **LLM06:2026** in the 2026 edition, adding token-aware spending caps and agent-level circuit breakers).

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

* **Why subwords win:** Whole-word vocabularies blow up on rare words and typos; character splitting stretches sequences 5x and crushes $O(T^2)$ attention; subwords keep common words whole (`"push"`) while splitting rare words (`"annoyingly"` -> `["annoy", "ing", "ly"]`).

| Algorithm | Vocabulary rule | Marker | Unknown words | Verified models |
| :--- | :--- | :---: | :--- | :--- |
| Byte-Level BPE | Bottom-up from 256 raw UTF-8 bytes; merges highest-frequency pair | Leading space `Ġ` | Never emits `<unk>` (byte fallback) | GPT-2 Small (`124M` tied / `137M` safetensors, `n_layer=12, n_head=12, n_embd=768, n_ctx=1024, vocab=50,257`), GPT-4o, Llama, Qwen, Gemma |
| WordPiece | Bottom-up; merges pair maximizing $\frac{\text{freq}(ab)}{\text{freq}(a)\cdot\text{freq}(b)}$; greedy longest-match encoding | Continuation `##` | Emits `[UNK]` | BERT (`110.1M`, `max_position_embeddings=512`), DistilBERT, mBERT |
| SentencePiece | Raw character stream (no whitespace pre-split); Unigram prunes top-down | Explicit space `▁` (U+2581) | Viterbi split + optional byte fallback | T5 (`222.9M`), mT5, Flan-T5 |

* **Worked BPE merges by hand (DSA Tutor Q1):**
  * Corpus: `push (5)`, `pushed (3)`, `pushing (4)`, `pop (6)`, `popped (2)`, `popping (3)` (break ties by first seen left-to-right).
  * 5 merges: (1) `(p, u) -> pu (12)`, (2) `(pu, s) -> pus (12)`, (3) `(pus, h) -> push (12)`, (4) `(p, o) -> po (11)`, (5) `(po, p) -> pop (11)`.
  * Unseen words (apply merges in exact learned order): `pushes -> ["push", "e", "s"]`, `popper -> ["pop", "p", "e", "r"]`.
  * Q19 (`play:5, played:3, playing:2, player:4` with `</w>`): `(p,l)=14, (l,a)=14, (a,y)=14` -> merge 1 is `(p,l) -> pl`.
* **Worked WordPiece encoding and scoring (JanSeva Q10):**
  * Greedy longest-match: `schemes -> ["scheme", "##s"]`, `reapplying -> ["re", "##apply", "##ing"]`, `renewal -> ["re", "##new", "##al"]`, `eligibility -> ["eligib", "##ility"]`, `aadhaar -> ["[UNK]"]`.
  * Pair scores: `(s,c) = 18/(30 x 120) = 0.0050` (#1) > `(h,e) = 50/(100 x 200) = 0.0025` (#2) > `(e,n) = 60/(200 x 150) = 0.0020` (#3). Reverses plain BPE's raw count order (`60 > 50 > 18`).
* **Indic fertility penalty (Hindi `1.58x`, Telugu `1.83x`):**
  * Causes: 3-byte UTF-8 characters (vs. 1-byte ASCII English), agglutinative morphology, and English-skewed pretraining corpora (Romanised Hinglish behaves close to English).
  * Triple penalty at `1.83x`: **+83% API cost**, **83% faster context exhaustion**, and **~83% higher decode latency**.

## 5. Token economics, `fit_history`, $O(k^2)$ chat growth, and TPM capacity

* **Core budget equations:**
  $$\text{System} + \text{History} + \text{RAG} + \text{Question} + \text{max\_output} \le \text{Context Window}$$
  $$\text{Cost}_{\text{req}} = \frac{T_{\text{in}}}{10^6} P_{\text{in}} + \frac{T_{\text{out, actual}}}{10^6} P_{\text{out}}, \qquad \text{Max RPM} = \min\!\left(\text{RPM Limit},\; \left\lfloor \frac{\text{TPM Limit}}{\text{Avg Tokens/Req}} \right\rfloor\right)$$
* **ClaimEase `fit_history` (Q5):** Window `4,096`, `system = 500`, `history = [900, 700, 1200, 800, 600]`, `question = 150`, `max_output = 800`. Fixed = `1,450` (budget `2,646`). Drop `900` (`3,300`), drop `700` (`2,600 <= 2,646`) -> `kept = [1200, 800, 600]`, `used = 4,050`, `spare = 46`. Actual cost (`3,250 in, 400 out` at `$0.40/$1.60` per M) = `$0.00194/req`, `$38.80/day`, `$1,164` per 30 days. Risk: dropping Turn 1 loses claim ID/policy rules -> pin a rolling entity summary.
* **TripMate $O(k^2)$ stateless chat cost (Q13):** For `k = 10` (`i = 1..10`), `system = 500`, `m = 300`: full history = `5,000 + 300(55) = 21,500` tokens; `window = 3` (`[1,2,3,3,3,3,3,3,3,3]`, sum `27`) = `5,000 + 8,100 = 13,100` tokens (**39.07% saved**; `2,000` sessions/day @ `$0.25/1M` drops from `$10.75` to `$6.55/day`).
* **JanSeva mixed-language TPM (Q10):** `60%` EN (`800`) + `40%` TE (`2,000`) = `1,280` avg tok/req. At `40,000 TPM`, max sustainable RPM = `floor(40,000 / 1,280) = 31 RPM` -> `35 RPM` peak (`44,800 TPM`) hits `HTTP 429`.

# CO2: Module II - Foundations of generative models (15 marks)

## 1. Transformers vs. RNNs, embeddings, weight tying, and positional encodings

```mermaid
flowchart LR
    IDs["1. Token IDs<br/>[15496, 995]"] --> Emb["2. Token Embedding E<br/>+ Positional Signal P<br/>(Shape: B x T x d_model)"]
    Emb --> Blk["3. L x Transformer Blocks<br/>(MHA mixes tokens;<br/>FFN processes per token)"]
    Blk --> LN["4. Final LayerNorm<br/>+ Unembedding W_out"]
    LN --> Log["Logits z (size |V|)<br/>-> Decoding -> Next Token"]
```

* **Why Transformers replaced RNNs/LSTMs (Q12):**
  * **Parallelism:** RNNs process tokens sequentially; Transformers compute all prompt tokens in parallel during prefill.
  * **$O(1)$ path length:** Self-attention links token 1 and token 500 in one direct hop instead of fading through 500 recurrent states.
* **Token embeddings and weight tying:**
  * Table $E \in \mathbb{R}^{|V|\times d}$ maps integer IDs to dense vectors; Transformer layers turn static vectors into contextual ones (`"river bank"` != `"bank loan"`).
  * **Weight tying** reuses $E^T$ as the unembedding matrix $W_{\text{out}}$, saving `38.6M` parameters (`50,257 x 768`) in GPT-2.
* **Five positional encoding methods** (required because attention is order-blind):
  * **Sinusoidal:** Fixed `sin`/`cos` waves, zero learned params (original Transformer).
  * **Learned absolute:** Trainable vector per position up to $n_{\max}$ (BERT, GPT-2).
  * **Relative positional bias:** Learned distance bias added to scores (T5).
  * **RoPE:** Rotates $Q$ and $K$ by position angles so dot products reflect relative distance $i - j$ (Llama, Mistral, Qwen).
  * **ALiBi:** Subtracts a linear distance penalty from attention scores for length extrapolation (BLOOM, MPT).

## 2. Self-attention: Q/K/V mechanics, scaling, masks, and hand calculations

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

* **Library analogy:** **Query ($Q = XW_Q$)** = search slip (*what I need*); **Key ($K = XW_K$)** = book spine label (*what I advertise*); **Value ($V = XW_V$)** = actual content handed over.
* **Four exam details inside attention:**
  * **Why divide by $\sqrt{d_k}$ ($d_k = 64$, Q2):** Unit-variance $q, k$ yield $\text{Var}(q \cdot k) = 64$ (std `8`). Large scores like `[16, 8]` push softmax to `99.97%` (**saturation**), driving derivatives near zero (**vanishing gradients**). Dividing by $\sqrt{64} = 8$ resets variance back to `1`.
  * **Causal mask vs. padding mask:** Causal mask sets future entries ($j > i$) to $-\infty$ before softmax ($e^{-\infty} = 0$), turning an encoder into a decoder and enabling parallel **teacher forcing** without cheating. Padding mask zeroes `<PAD>` tokens.
  * **MHA shapes and $O(n^2)$ cost:** For `B=2, T=20, d_model=512, h=8` ($d_k=64$), score matrix $QK^T$ has shape **`(2, 8, 20, 20)`**. On LexiSum's 40-page contract (`n = 24,000`), one head in one layer computes $24,000^2 = \mathbf{576,000,000}$ scores.
  * **Heatmaps, sinks, and entropy:** Real models exhibit **previous-token heads** (bright sub-diagonal) and **attention sinks** (idle weight dumped onto token 0 or `[CLS]`). Row entropy $H(w) = -\sum_j w_j \log w_j = 0$ when 100% weight sits on one token.
* **Worked attention drills ($d_k = 2, \sqrt{2} \approx 1.414$):**
  * **HealthFirst Q4** ($q=[1,1]$, $K=[[1,0],[2,1],[0,1]]$, $V=[[1,0],[0,1],[1,1]]$): Raw `[1,3,1]` -> scaled `[0.707, 2.121, 0.707]` -> exp `[2.028, 8.342, 2.028]` (sum `12.398`) -> weights **`[0.164, 0.673, 0.164]`** (`medicine` wins `67.3%`) -> output **`[0.328, 0.837]`**.
  * **LexiSum Q6** ($q=[1,2]$, $K=[[1,0],[0,1],[1,1]]$, $V=[[2,0],[0,2],[1,1]]$): Raw `[1,2,3]` -> scaled `[0.707, 1.414, 2.121]` -> exp `[2.028, 4.113, 8.342]` (sum `14.483`) -> weights **`[0.140, 0.284, 0.576]`** -> output **`[0.856, 1.144]`**.
  * **Q18** ($q=[1,0], K=[[1,0],[0,1]], V=[[2,0],[0,2]]$): Raw `[1,0]` -> scaled `[0.707,0]` -> exp `[2.028, 1.000]` (sum `3.028`) -> weights **`[0.670, 0.330]`** -> output **`[1.340, 0.660]`**.
  * **Q20** ($q=[1,1], K=[[1,0],[0,1]], V=[[2,1],[1,3]]$): Equal scores -> weights **`[0.5, 0.5]`** -> output **`[1.5, 2.0]`**.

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

* **Block internals:** Residual shortcuts (`x + sublayer(x)`) keep gradients flowing through deep stacks; Pre-Norm LayerNorm stabilizes activations before each sublayer.
* **Parameter formulas:**
  * **One block:** $4d^2$ (attention) + $8d^2$ (FFN) $\approx \mathbf{12 d^2}$ (`~3.15M` at $d = 512$).
  * **Full tied model (EduTranslate Q14):** $N \approx Vd + n_{\max}d + L \cdot 12d^2$. For `L=4, d=256, V=16,000, n_max=256`: `4,096,000 + 65,536 + 3,145,728` = **`7,307,264` (~7.31M)**.

| Family | Mask and attention | Pre-training task | Canonical model | Best role |
| :--- | :--- | :--- | :--- | :--- |
| Encoder-only | Bidirectional | Masked LM (`[MASK]`) | BERT-base (`110.1M`, `512` max tokens) | Classification, NER, RAG embeddings |
| Decoder-only | Causal | Causal LM (next token) | GPT-2 (`124M`), Llama | Chat, code, hints, KV-cache serving |
| Encoder-decoder | Bidir encoder + causal cross-attention decoder | Span corruption | T5-base (`222.9M`), Flan-T5 | Translation, faithful summarization |

## 4. Decoding controls, scaling laws, LoRA/QLoRA, and alignment

* **Decoding methods:**
  * **Greedy:** Picks `argmax` every step; fast, can loop.
  * **Beam search (`B` beams):** Keeps top $B$ partial sequences by sum of log-probs + length penalty; good for translation/summaries, generic for chat.
  * **Temperature ($T$):** $z'_i = (z_i - \max z)/T$. Low $T$ (`0.2`) sharpens factual choices; high $T$ (`1.1`) widens creativity and raises hallucination risk. FoodDash Q9 `[2.0, 1.0, 0.0]`: $T=1.0$ -> `[66.5%, 24.5%, 9.0%]` (sum `11.107`); $T=0.5$ -> `[86.7%, 11.7%, 1.6%]` (sum `62.987`).
  * **Top-$k$ vs. top-$p$:** Fixed top-$k$ admits noise when token 1 already holds 99%; top-$p$ keeps the smallest top set summing to $p$, adapting to confidence automatically.
  * **Exact Hugging Face `transformers` warper order (`do_sample=True`):** `Temperature -> TopH -> TopK -> TopP -> MinP -> Typical -> Epsilon -> Eta` (`temperature=1.0`, `top_k=0`, `top_p=1.0` are no-ops). Passing `temperature=0.0` with `do_sample=True` raises **`ValueError`**; set `do_sample=False` for greedy. Note: `T=0` does not stop hallucinations or guarantee bitwise determinism on hosted GPU APIs.
* **Scaling laws:** Compute $C \approx 6ND$ FLOPs. **Chinchilla** optimizes training cost at $D \approx 20N$; **Llama** over-trains smaller models past $20N$ to cut inference serving cost.
* **LoRA and QLoRA:** **LoRA** freezes $W$ and learns low-rank adapters $W_{\text{adapted}} = W + B \cdot A$ ($d=4096, r=8$ trains `65,536` vs. `16.8M` = **`0.4%`**). **QLoRA** runs LoRA atop a 4-bit quantized base model on one GPU.
* **Adaptation ladder (cheapest first):**
  1. **Prompting / few-shot** first (`ADR-001` locks Golden-Set defaults such as `T=0.2, top_p=0.9, max_tokens=400`).
  2. **RAG** for fresh or private facts requiring verifiable citations.
  3. **SFT / LoRA** for consistent style, formal tone, or strict format.
  4. **Preference alignment** for safety and refusal: **DPO** trains directly on `(prompt, chosen, rejected)` via a closed-form loss without RLHF/PPO's separate reward model, VRAM overhead, or reward hacking/sycophancy instability.

# CO3: Module III - Text representations, vector stores, and RAG (15 marks)

## 1. Classical text representations and Word2Vec (MidTerm Q22)

* **Example corpus:** `D1: "The teaching methodology is excellent."`, `D2: "The teaching methodology needs improvement."`, `D3: "The course content is excellent."` (9 unique words).
* **One-hot encoding:** Sparse length-$|V|$ vector with one `1`; distinct words have dot product `0` (zero semantic similarity).
* **Bag of words (BoW) and TF-IDF:** BoW counts word occurrences per document; TF-IDF scales by $\text{IDF}(t) = \ln(N / \text{df}(t))$ to down-weight filler words like `"the"`.
* **Two structural flaws:** Sparse with zero synonym awareness, and **order-blind** (`"The student teaches the teacher"` and `"The teacher teaches the student"` yield identical BoW and TF-IDF vectors).
* **Word2Vec (dense embeddings from local context windows):**

```text
CBOW (Context -> Target):      [student, machine] --> Avg Embedding --> Softmax --> "learns"
Skip-gram (Target -> Context): ["learns"]         --> Embedding     --> Softmax --> [student, machine]
```

  * **CBOW:** Predicts center word from context; faster, smooths frequent words.
  * **Skip-gram:** Predicts context from center word; slower, stronger on small datasets and rare words.

## 2. Sparse BM25 vs. dense semantic embeddings and hybrid search

* **RAG concept:** Converts a closed-book LLM into an open-book responder by retrieving approved passages `[S1], [S2]` and requiring grounded citations.
* **Sparse vs. dense trade-off:**
  * **Sparse (TF-IDF / BM25):** Exact term matching (BM25 adds TF saturation $k_1$ and length norm $b$). Wins exact drug doses, error codes (`HTTP 429`), and G.O. numbers. Fails zero-overlap synonyms (`"hyperglycaemia"` scores `0` in MediFind Q7; `"binary search overflow"` ranks `"Stack Overflow"` #1).
  * **Dense (Sentence-Transformers — verified `sentence_bert_config.json` limits):**
    * **`all-MiniLM-L6-v2`:** `22.7M` params, `384-d`, **`max_seq_length = 256` tokens** (feeding 300 to 500 token chunks silently truncates up to ~50% of every chunk).
    * **`all-mpnet-base-v2`:** `109.5M` params, `768-d`, **`max_seq_length = 384` tokens**.
    * Compares vectors via $\cos(\mathbf{u},\mathbf{v}) = \frac{\mathbf{u}\cdot\mathbf{v}}{\|\mathbf{u}\|\|\mathbf{v}\|}$.

```python
from sentence_transformers import SentenceTransformer

# encode() runs under @torch.inference_mode() internally
model = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")
doc_embs = model.encode(["high blood sugar insulin", "fever cough paracetamol"], normalize_embeddings=True)
query_emb = model.encode(["medicine for hyperglycaemia"], normalize_embeddings=True)
scores = model.similarity(query_emb, doc_embs)  # Pairwise cosine similarity
```

* **Worked retrieval drills (Q7 and Q15):**
  * **MediFind TF-IDF (`Q1 = {insulin, high, sugar}`, $N=4$):** $\text{idf}(\text{insulin})=0.693$, $\text{idf}(\text{high})=\text{idf}(\text{sugar})=1.386$ -> `D3 = 3.466` (#1) > `D2 = 0.693` > `D1 = D4 = 0`. On `Q2 = "medicine for hyperglycaemia"`, TF-IDF gives `0` everywhere while dense cosine ranks `D3 = 1.000` (#1) and `D2 = 0.936` (#2).
  * **Cosine by hand (`Q = [1, 2, 3]`, $\|Q\| = \sqrt{14} \approx 3.742$):** `D1 = [2, 3, 4]` -> `0.993` (#1) > `D3 = [1, 2, 2]` -> `0.980` (#2) > `D2 = [1, 0, 1]` -> `0.756` (#3).
  * **Hybrid fusion:** Min-Max weighted blend ($\alpha = 0.6$: `D3 = 0.940` > `D2 = 0.590` > `D1 = 0.120` > `D4 = 0.060`) or scale-free **Reciprocal Rank Fusion (RRF)**: $\text{RRF}(d) = \sum_r \frac{1}{60 + \text{rank}_r(d)}$.

## 3. Ingestion, chunking math, two stores, and vector indexing

```mermaid
flowchart TD
    Raw["Raw Docs (PDF / MD / HTML)"] --> Clean["1. Extract and Clean<br/>(Strip boilerplate, normalize UTF-8, dedupe)"]
    Clean --> Meta["2. Metadata Tagging<br/>(doc_id, content_sha, dept, year, section, language)"]
    Meta --> Chunk["3. Overlapping Chunks<br/>(<= embedder max_seq_length: 180 to 220 tok for MiniLM-256;<br/>10 to 20% overlap; Small-to-Big parent links)"]
    Chunk --> Mongo["MongoDB (System of Record)<br/>Canonical docs, profiles, audit logs,<br/>idempotent updates via content_sha"]
    Chunk --> Chroma["ChromaDB (Vector Store)<br/>Embeddings + HNSW (explicit space='cosine')"]
```

* **Chunk sizing rule & overlapping chunk formula (Q15):** Always keep chunk token length `<=` the embedding model's `max_seq_length` (`180 to 220` tokens for `all-MiniLM-L6-v2` with `256` max, or `<= 350` for `all-mpnet-base-v2` with `384` max) so trailing text is never silently truncated. Formula: $\text{Chunks} = \lceil \frac{L - C}{C - O} \rceil + 1$. For `L = 1,000` words, `C = 200`, `O = 50` (stride `150`) -> **`7` chunks**. Overlap protects facts across boundaries; **small-to-big** embeds short chunks inside `max_seq_length` and passes the larger parent paragraph from MongoDB into the LLM prompt.
* **ChromaDB HNSW rules (verified against `chroma-core/chroma`):**
  * Configure via `configuration={"hnsw": {...}}` on creation (`get_or_create_collection` ignores `configuration` if the collection already exists).
  * Exact defaults: **`space = "l2"`** (always override to `"cosine"` for text RAG), `max_neighbors = 16`, `ef_construction = 100`, `ef_search = 100`.
  * Post-creation mutability: only `ef_search`, `num_threads`, `batch_size`, `sync_threshold`, and `resize_factor` can change; `space`, `ef_construction`, and `max_neighbors` are immutable.
* **HNSW vs. IVF and unified DBs:**
  * **HNSW (Chroma):** Multi-layer proximity graph; fastest high-recall queries at higher RAM cost.
  * **IVF (FAISS):** K-means clusters (`n_lists`, searching `nprobe`); lower RAM, pairs with Product Quantization (PQ).
  * **Unified stores:** MongoDB Atlas Vector Search (`$vectorSearch`, up to 8,192 dims) and PostgreSQL `pgvector` colocate operational rows and vectors to remove sync drift.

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

* **Five RAG failure modes:**
  1. **Retrieval miss:** Fix chunking (respecting embedder `max_seq_length`), hybrid search, or `ef_search`.
  2. **Lost-in-the-middle / truncation:** Rerank and keep $k \in [3, 5]$.
  3. **Ungrounded generation:** Lower $T$ and enforce strict citation instructions.
  4. **Missing refusal** (answering `"Who won IPL 2026?"` from memory): Enforce similarity threshold gate.
  5. **MongoDB-Chroma sync drift:** Idempotent upsert/delete keyed by `doc_id` and `content_sha`.
* **Isolated retrieval metrics:**
  $$\text{Hit Rate}@k = \frac{\text{queries with } \ge 1 \text{ hit in top-}k}{|Q|}, \quad \text{MRR} = \frac{1}{|Q|} \sum \frac{1}{\text{rank}_{\text{first}}}, \quad \text{DCG}@k = \sum_{i=1}^{k} \frac{2^{\text{rel}_i} - 1}{\log_2(i + 1)}, \quad \text{NDCG}@k = \frac{\text{DCG}@k}{\text{IDCG}@k}$$
  * Raising $k$ improves **Recall / Hit Rate** at higher token cost and lost-in-the-middle risk.
  * Adding a **cross-encoder reranker** scores `(query, chunk)` jointly to lift relevant chunks to rank 1, improving **MRR and NDCG**.

# KL University mid-term scenario playbook (3 x 15 marks)

* **Q1 (CO1, 15M) - Bilingual AI tutor (500 EN `1.0x`, 500 TE `1.83x`, 40 calls/mo, EN `800 in + 200 out` @ `$2.50/$10` per M, `100k TPM`):**
  * **(a) [6M]** EN = `$0.0040/call` (`$80/mo`); TE = `1,830 tok` = `$0.00732/call` (`$146.40/mo`); total = **`$226.40/mo`** (+41.5% over naive `$160`). Peak 60 RPM TE = `109,800 TPM > 100k` -> `HTTP 429`.
  * **(b) [5M]** 3-byte UTF-8 + English BPE merges cause `1.83x` penalty. Wrap in `LLMProvider`: retry only `429/5xx/timeout` via capped backoff + jitter, fail fast `400/401/403`, cap `max_tokens` (OWASP LLM10:2025 / `LLM06:2026`), log `sha256[:10]`, pin rolling summary.
  * **(c) [4M]** Hybrid route routine/private queries to local quantized Ollama (`7B INT4 = 3.5 GB`) and hard queries to hosted API; validate on fixed `v0.1` Golden Set.
* **Q2 (CO2, 15M) - BloomLens attention, decoding, and `ADR-001` (`d=512, h=8, B=2, T=20`, logits `A:4, B:3, C:2, D:0`, `top_p=0.90`):**
  * **(a) [5M]** $d_k = 64$, scores `(2, 8, 20, 20)` ($O(T^2)$), one block $\approx 3.15\text{M}$ params. Show $\sqrt{64}=8$ resets dot-product variance `64 -> 1` and causal mask enables parallel teacher forcing.
  * **(b) [6M]** $T=1.0$: sum **`1.522`**, `[65.7%, 24.2%, 8.9%, 1.2%]` -> nucleus **`{A, B, C}`**; $T=0.5$: sum **`1.154`**, `[86.7%, 11.7%, 1.6%, 0.03%]` -> shrinks to **`{A, B}`**. Cite exact HF warper order and `temperature=0.0` `ValueError`.
  * **(c) [4M]** Sweep `(T, top_p)` on Golden Set, lock `ADR-001` (`T=0.2, top_p=0.9, max_tokens=400`), apply cheapest-first ladder: prompting -> RAG -> SFT/LoRA (`0.4%`) -> DPO.
* **Q3 (CO3, 15M) - Cited course RAG (`Q1=[1], Q2=[3], Q3=[none], Q4=[1,2]` at $k=3$; graded `[2, 0, 1]`):**
  * **(a) [5M]** $\text{Hit Rate}@3 = \mathbf{0.75}$; $\text{MRR}@3 = \mathbf{0.583}$; $\text{DCG}@3 = 3.500$, $\text{IDCG}@3 = 3.631$, $\text{NDCG}@3 = \mathbf{0.964}$.
  * **(b) [6M]** Fix BM25 traps with `all-MiniLM-L6-v2` (384-d, `<= 256`-tok chunks to prevent silent truncation) + Hybrid RRF/Min-Max, MongoDB (`content_sha`), Chroma (`space="cosine"`), refusal gate, and programmatic `[S#]` citation checks.
  * **(c) [4M]** Contrast MongoDB+Chroma vs. Atlas Vector Search/`pgvector`, HNSW vs. IVF+PQ, and cross-encoder reranking (MRR/NDCG) vs. raising $k$ (Recall/Hit Rate).
