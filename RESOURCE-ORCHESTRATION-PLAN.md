# T05 Mid-Semester Resource Orchestration Plan (Lean Agentic Engineering)

Designed under **ECC + Karpathy + Ponytail** principles (Search-First, 7-Rung Decision Ladder, YAGNI, Surgical Updates, Verifiable Checks). Every resource below is assigned **only where it delivers real exam/study leverage**—and explicitly skipped where YAGNI applies.

---

## 1. Resource-to-Role Matrix (All 15 Resources Mapped)

| Resource | Assigned Role in Final Notes & Prep | Concrete Usage | YAGNI / Discipline Boundary |
| :--- | :--- | :--- | :--- |
| **Gemini Notebook (NotebookLM)** | Primary academic corpus & exam-blueprint ground truth | Audited all 31 notebooks; extracted KL University's 45M scenario blueprint from `CFAI` + all newly uploaded lecture PPTs, DOCX scenario banks, and handouts across all 5 T05 notebooks; synced upgraded master guides back into all 5 notebooks | Never treat summaries as replacements for raw scenario stems; always pull exact numbers from uploaded slides/DOCX |
| **GitHub MCP Server** | Canonical version-controlled notes repository | Hosts `tejaswin-amara/t05-midsem-notes` (`01-master-notes.md`, `02-cheatsheet-1page.md`, `03-recall-bank.json` per subject + `RESOURCE-ORCHESTRATION-PLAN.md`) via atomic `push_files` commits | Single flat 3-file structure per subject; no speculative build pipelines or static-site generators yet |
| **Linear** | Sprint & milestone tracker (`T05 Mid-Sem Prep Notes` / `P-CAM-5`) | Track project status updates and create CO-level revision/mock checklists as you complete timed 90-min mocks | Skip over-granulating into 50 micro-tickets; cap tracking to 5 subject milestones or 15 CO checks |
| **Context7** | Authoritative SDK/API fact verification | Verify exact signatures and behavior for `transformers` (`LogitsWarper` order), `pytorch` (`torch.amp.GradScaler`, `DDP`), `chromadb` (HNSW params), `fastapi`, and `terraform` | Only query when verifying framework APIs/semantics—skip for generic theory |
| **DeepWiki** | Internal architecture verification for open-source engines | Verify internals of `triton-inference-server/server` (dynamic batching), `huggingface/transformers`, `chroma-core/chroma`, and `hashicorp/terraform` | Skip reading entire repos; ask targeted architecture questions |
| **Hugging Face (`hf_fs` / `hub_repo_details`)** | Live model-card & tokenizer specs for GALE & DLAC | Verify real dimensions/tokenizers/architectures (`all-MiniLM-L6-v2` 384-d, `all-mpnet-base-v2` 768-d, `gpt2` 50,257 vocab, `bert-base-uncased`, `flan-t5`) | Skip running remote GPU `hf_jobs` unless testing a live quantization/tokenizer lab |
| **Docs Ai Search (Cloudflare Docs)** | Live networking, DNS, Anycast, L7 LB & WAF reference | Verified DNS-only vs proxied L7 failover lag (CNNP "Failover that took a day" + CIS CO3) and Anycast/WAF edge patterns | Read-only docs verification for CNNP CO2/CO3 and CIS CO3 |
| **Firecrawl Fastmcp** | Live extraction of official KLH SLM pages, UN/PIB SDG data & RFCs | Scrape dynamic SLM modules (`y25btech.klef.in/slm/*`), PIB SDG India Index releases, or missing syllabus pages when not yet in NotebookLM | Do not re-scrape URLs already indexed cleanly in NotebookLM |
| **Google Workspace (`drive`, `calendar`, `gmail`)** | Lab notebook cross-check, exam schedule & offline printable export | Located recent DLAC/GALE Colab labs (`PyTorch-to-ONNX`, `YOLO Export`, `Week2_LLM_Client`) in Drive; sync exam blocks in Calendar; optionally export 1-page cheat sheets to Google Docs for phone/print review | Skip duplicating all 5 master guides into Drive unless printable PDFs/Docs are requested |
| **ecc-karpathy-ponytail & lean-agentic-engineering** | Quality gate for all notes, code snippets & study tooling | Enforces verified arithmetic, concise non-bloated prose, minimal 5–10 line exam-ready code snippets (matching CFAI's solution-key rule), and security/correctness carve-outs (e.g., `scaler.unscale_()` before clipping, prompt hashing, non-overlapping CIDRs) | Applied on every edit and mock review |
| **Supabase** | *Deferred (YAGNI until active drill app is requested)* | Could store spaced-repetition flashcard attempt logs / `pgvector` demo for GALE CO3 lab if you build a quiz app | **Skipped for Mid-Sem sprint** — `03-recall-bank.json` in GitHub solves active recall with zero DB ops |
| **Workers Bindings & Cloudflare Api** | *Deferred (YAGNI unless deploying live quiz viewer)* | Could host a static/KV-backed flashcard web app on Cloudflare Workers after exams | **Skipped for Mid-Sem sprint** — GitHub Markdown + NotebookLM Audio/Q&A already cover study delivery |
| **Verify AI (`synth_id`)** | *On-demand provenance check only* | Only invoke when verifying C2PA / SynthID provenance on an uploaded media file | **Not applicable** to text/exam note synthesis |

---

## 2. Verifiable 6-Day Scenario Mastery Sprint (Dec 8 – Dec 13, 2026)

1. **Dec 8 (Evening — Today):** Notes finalized & synced across GitHub + all 5 Gemini Notebooks -> *verify: all 5 folders contain scenario-upgraded `01-master-notes.md` + `02-cheatsheet-1page.md` + `03-recall-bank.json`.*
2. **Dec 9 (GALE + CNNP Numericals):** Run 1 timed 45-mark scenario mock for GALE (CO1–CO3) + solve CNNP CO1 Scenarios 2/3/5 & CO3 VLSM Scenarios 1/6/7 by hand -> *verify: ≥85% against CFAI rubric criteria.*
3. **Dec 10 (DLAC + CIS Scenarios):** Run 1 timed 45-mark scenario mock for DLAC (VisionPort + PTQ/QAT + AMP/DDP) + solve CIS CO1 TCO/critical-path numericals & CO3 NACL/CIDR break-fix -> *verify: zero missed return-rule or `unscale_()` traps.*
4. **Dec 11 (CNNP Full Timed Mock + ISDG Drill):** Full 90-min CNNP descriptive mock (MTU/delay, epoll/TCP/TLS, VLSM/OSPF/BGP) + memorize 15 verified SDG India Index 2023–24 numbers -> *verify: complete within 85 minutes.*
5. **Dec 12 (CIS Full Timed Mock + Weak-Spot Patch):** Full 90-min CIS descriptive mock + review all missed cards in `03-recall-bank.json` across all 5 subjects -> *verify: zero high-frequency misses remaining.*
6. **Dec 13 (Exam-1 Lock-In — GALE):** Final GALE 1-page cheat sheet blitz + 3 hand-computed drills (Telugu budget, attention/softmax/top-p, Hit@3/MRR/NDCG) -> *verify: clean dry run before Mon Dec 14 10:00 AM.*
