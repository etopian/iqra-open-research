# Iqra Open Research (اقرأ للأبحاث المفتوحة)

**Iqra Open Research** is an open-source, open-access scholarly publishing platform built with **Laravel**. Inspired by the foundational call to seek, read, and verify knowledge (*Iqra*), the journal brings together integrated science across all disciplines—from natural, medical, and computational sciences to humanities and social research—making every published article freely accessible to humanity under a **Creative Commons (CC-BY 4.0)** license.

To keep scholarly publishing fast, rigorous, and transparent, Iqra Open Research pairs human authorship with an auditable **AI-Assisted Editorial & Peer Review Pipeline**.

---

## ✨ Core Philosophy & Features

* **Universal Open Access (`CC-BY 4.0`):** Zero paywalls for readers. Every accepted paper is published with open licensing, clean PDF/Markdown rendering, and academic indexing metadata (Google Scholar / Highwire Press tags & OAI-PMH).
* **Integrated Science Tracks:** Designed for cross-disciplinary discovery across *Physical & Engineering Sciences*, *Life & Health Sciences*, *Computing & AI*, *Environmental Sciences*, and *Humanities & Social Inquiry*.
* **Automated Citation Verification:** Before peer review begins, an asynchronous Laravel pipeline extracts every reference and verifies DOIs, authors, and titles against the **OpenAlex** and **Crossref** APIs to eliminate hallucinated or broken citations.
* **Multi-Agent AI Peer Review:** Submissions are evaluated by specialized AI reviewer personas (Methodology & Logic, Literature Context, and Clarity & Reproducibility) returning structured scores and actionable feedback.
* **Radical Review Transparency:** All AI peer-review reports, model versions, evaluation rubrics, and author revision histories (`v1`, `v2`, `v3`) are published openly alongside every accepted article.
* **Clear AI-Authorship Disclosure:** Built-in disclosure fields ensure human accountability while transparently documenting how AI tools assisted in drafting, data analysis, or editing.

---

## 🛠 Tech Stack

* **Framework:** Laravel 11 / 12 (PHP 8.3+)
* **Queues & Workers:** Redis + Laravel Horizon (async AI review & citation verification pipelines)
* **Database & Search:** PostgreSQL (`pgvector` for semantic similarity checks) + Meilisearch
* **AI Integration:** Structured JSON-schema LLM outputs (`prism-php` / `openai-php`)
* **Scholarly APIs:** OpenAlex API, Crossref REST API, ORCID OAuth

---

## 📄 License

* **Platform Source Code:** Licensed under the [MIT License](LICENSE).
* **Published Journal Articles:** Licensed under [Creative Commons Attribution 4.0 International (CC-BY 4.0)](https://creativecommons.org).
