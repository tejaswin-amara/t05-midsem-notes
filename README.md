<div align="center">

<a id="readme-top"></a>

# T05 Mid-Semester Notes

**Exam-focused point-wise study guides, visual diagrams, one-page cheat sheets, and active-recall flashcards for KLEF Y25 B.Tech CSIT (T05) Mid-Semester Exams (Dec 14 to Dec 18, 2026, CO1 to CO3).**

<p>
  <a href="https://github.com/tejaswin-amara/t05-midsem-notes/commits">
    <img src="https://img.shields.io/github/last-commit/tejaswin-amara/t05-midsem-notes?style=for-the-badge&logo=git&logoColor=white&color=2563EB" alt="Last Commit" />
  </a>
  <a href="https://github.com/tejaswin-amara/t05-midsem-notes">
    <img src="https://img.shields.io/github/repo-size/tejaswin-amara/t05-midsem-notes?style=for-the-badge&logo=files&logoColor=white&color=0D9488" alt="Repo Size" />
  </a>
  <a href="https://github.com/tejaswin-amara/t05-midsem-notes/stargazers">
    <img src="https://img.shields.io/github/stars/tejaswin-amara/t05-midsem-notes?style=for-the-badge&logo=github&logoColor=white&color=D97706" alt="Stars" />
  </a>
  <a href="https://github.com/tejaswin-amara/t05-midsem-notes/issues">
    <img src="https://img.shields.io/github/issues/tejaswin-amara/t05-midsem-notes?style=for-the-badge&logo=githubactions&logoColor=white&color=DC2626" alt="Issues" />
  </a>
</p>

<p>
  <a href="#overview">Overview</a> •
  <a href="#exam-schedule--repository-index">Exam Schedule & Index</a> •
  <a href="#how-to-use">How to Use</a> •
  <a href="#study-workflow">Study Workflow</a> •
  <a href="#contributing">Contributing</a> •
  <a href="https://github.com/tejaswin-amara/t05-midsem-notes/archive/refs/heads/main.zip">Download ZIP</a>
</p>

</div>

## Overview

`t05-midsem-notes` collects all five Trimester T05 mid-semester subjects in one repository. Each subject's `01-master-notes.md` maps directly to official KL University course handouts, lecture decks, lab guides, question banks, and upstream documentation (PyTorch, Hugging Face, ChromaDB, vLLM, Triton, IETF RFCs, AWS, Azure, GCP, Cloudflare, OWASP, NITI Aayog, SDSN, WIPO, and WEF).

> [!TIP]
> **Navigate faster on GitHub:** Press `t` anywhere in this repository to jump to a file by name, `/` to search across all notes, or `.` to browse inside the web editor.

| Focus area | What is included |
| :--- | :--- |
| Point-wise visual notes | Plain-English explanations, Mermaid and ASCII diagrams, and step-by-step worked numericals |
| CFAI exam blueprint | Structured for 45 marks in 90 minutes across three 15-mark scenarios (`Q1 = CO1`, `Q2 = CO2`, `Q3 = CO3`) with ascending BTL parts (`Apply -> Analyse -> Evaluate/Code`) |
| Three-tier study kit | `01-master-notes.md` (complete guide), `02-cheatsheet-1page.md` (exam-morning summary), `03-recall-bank.json` (104 flashcards) |
| Offline ready | Clone once to read in VS Code, Obsidian, or any Markdown viewer |

## Exam schedule and repository index

| # | Exam date (10:00 to 11:30 AM IST) | Subject | Credits | Recall cards | Study files |
| :-: | :--- | :--- | :--- | :-: | :--- |
| 1 | **Mon, Dec 14, 2026** | **Generative AI and AI Platform Engineering** | 4 · PCC | **24** | [`01-master-notes.md`](./Generative%20AI%20and%20AI%20Platform%20Engineering/01-master-notes.md) · [`02-cheatsheet-1page.md`](./Generative%20AI%20and%20AI%20Platform%20Engineering/02-cheatsheet-1page.md) · [`03-recall-bank.json`](./Generative%20AI%20and%20AI%20Platform%20Engineering/03-recall-bank.json) |
| 2 | **Tue, Dec 15, 2026** | **Insights to Sustainable Development Goals** | 0 · AUC | **18** | [`01-master-notes.md`](./Insights%20to%20Sustainable%20Development%20Goals/01-master-notes.md) · [`02-cheatsheet-1page.md`](./Insights%20to%20Sustainable%20Development%20Goals/02-cheatsheet-1page.md) · [`03-recall-bank.json`](./Insights%20to%20Sustainable%20Development%20Goals/03-recall-bank.json) |
| 3 | **Wed, Dec 16, 2026** | **Computer Networks and Network Programming** | 3 · PCC | **22** | [`01-master-notes.md`](./Computer%20Networks%20and%20Network%20Programming/01-master-notes.md) · [`02-cheatsheet-1page.md`](./Computer%20Networks%20and%20Network%20Programming/02-cheatsheet-1page.md) · [`03-recall-bank.json`](./Computer%20Networks%20and%20Network%20Programming/03-recall-bank.json) |
| 4 | **Thu, Dec 17, 2026** | **Deep Learning with Accelerated Computing** | 4 · PCC | **18** | [`01-master-notes.md`](./Deep%20Learning%20with%20Accelerated%20Computing/01-master-notes.md) · [`02-cheatsheet-1page.md`](./Deep%20Learning%20with%20Accelerated%20Computing/02-cheatsheet-1page.md) · [`03-recall-bank.json`](./Deep%20Learning%20with%20Accelerated%20Computing/03-recall-bank.json) |
| 5 | **Fri, Dec 18, 2026** | **Cloud Infrastructure and Services** | 4 · PCC | **22** | [`01-master-notes.md`](./Cloud%20Infrastructure%20and%20Services/01-master-notes.md) · [`02-cheatsheet-1page.md`](./Cloud%20Infrastructure%20and%20Services/02-cheatsheet-1page.md) · [`03-recall-bank.json`](./Cloud%20Infrastructure%20and%20Services/03-recall-bank.json) |

> [!IMPORTANT]
> **Exam rubric rule:** Unsupported claims earn zero marks. Always lead with the final answer or number, followed by step-by-step arithmetic, trace tables, or labelled diagrams. See [`RESOURCE-ORCHESTRATION-PLAN.md`](./RESOURCE-ORCHESTRATION-PLAN.md) for the Dec 12 to Dec 18 revision sprint.

## How to use

### Option 1: Read directly on GitHub

Open any subject folder above to view Markdown notes, Mermaid diagrams, and cheat sheets in your browser with no setup.

### Option 2: Clone for offline study

```bash
git clone https://github.com/tejaswin-amara/t05-midsem-notes.git
cd t05-midsem-notes
```

Pull updates anytime:

```bash
git pull
```

### Option 3: Download as a ZIP

- **[Download Latest Notes (.zip)](https://github.com/tejaswin-amara/t05-midsem-notes/archive/refs/heads/main.zip)**
- **Obsidian:** Open the cloned folder as a vault for backlinks and full-text search.
- **VS Code:** Press `Ctrl+Shift+V` (or `Cmd+Shift+V` on macOS) for live Markdown preview.
- **Typora / MarkText:** Distraction-free reading and PDF export for printing.

## Study workflow

```mermaid
flowchart LR
    A[Sync Latest Notes] --> B[Skim Core Concepts]
    B --> C[Review Formulas and Examples]
    C --> D[Drill Recall Bank and Scenarios]
    D --> E[Spot Gaps and Re-Read]
```

> [!NOTE]
> Check the [Commits](https://github.com/tejaswin-amara/t05-midsem-notes/commits) page before exam morning to verify you have the latest corrections.

## Contributing

Spotted a typo, calculation bug, or missing syllabus point?

1. **[Fork the repository](https://github.com/tejaswin-amara/t05-midsem-notes/fork)** to your GitHub account.
2. Create a branch: `git checkout -b fix/clarify-notes`.
3. Commit your changes: `git commit -m "Fix typo and clarify derivation"`.
4. Push and **[open a Pull Request](https://github.com/tejaswin-amara/t05-midsem-notes/pulls)**, or **[open an Issue](https://github.com/tejaswin-amara/t05-midsem-notes/issues/new)**.

## Maintainer

Created and maintained by **[@tejaswin-amara](https://github.com/tejaswin-amara)**.
