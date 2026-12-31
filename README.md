# Iqra Open Research (اقرأ للأبحاث المفتوحة)

**Iqra Open Research** is an open-source, self-hostable scholarly publishing platform built with **Laravel**—designed so **anyone can launch and run their own open-access, AI-reviewed journal**.

Integrated here:
* https://github.com/etopian/paxianism
* https://www.paxianism.com

Inspired by the foundational call to read, seek, and verify knowledge (*Iqra*), this engine removes the heavy financial and technical barriers of traditional academic publishing. Whether you are launching an integrated science flagship, a niche university journal, or a community research archive, Iqra Open Research provides a complete, turnkey workflow from manuscript submission to verified **Creative Commons (CC-BY 4.0)** publication.

---

## 🌍 Built for Anyone to Launch a Journal

* **100% Open Source & Self-Hostable:** Clone the repo, configure your `.env` (journal name, masthead, disciplines, and LLM provider), and deploy your own independent journal in minutes.
* **Zero Paywalls (`CC-BY 4.0`):** Every published article is immediately free for the world to read, cite, and build upon, complete with Google Scholar / Highwire Press indexing tags and OAI-PMH support.
* **Configurable Disciplines & Rubrics:** Tailor your journal's scope—run a broad *Integrated Science* journal across all fields, or customize tracks and AI reviewer prompts for specific domains.
* **Bring Your Own AI & Verification Keys:** Works with major LLM providers via structured JSON outputs (`prism-php` / `openai-php`) and connects directly to free scholarly APIs (**OpenAlex**, **Crossref**, and **ORCID**).

---

## ✨ Automated Editorial & Peer-Review Pipeline

* **Automated Citation Verification:** Before peer review begins, an asynchronous Laravel queue extracts every reference and verifies DOIs, titles, and authors against **OpenAlex** and **Crossref** to catch hallucinated or broken citations.
* **Multi-Agent AI Peer Review:** Submissions are evaluated in parallel by specialized AI reviewer personas (Methodology & Logic, Literature Context, and Clarity & Reproducibility) returning structured scores and actionable feedback.
* **Radical Review Transparency:** All AI peer-review reports, model versions, scoring rubrics, and author revision histories (`v1`, `v2`, `v3`) are published openly beneath every accepted article.
* **Built-In AI-Authorship Disclosure:** Transparent disclosure fields document human accountability and any AI tools used during drafting, coding, or editing.

---

## 🛠 Tech Stack

* **Framework:** Laravel 13+
*  **Queues & Workers:** Redis + Laravel Horizon (async AI review & citation verification jobs)
* **Database & Search:** PostgreSQL (`pgvector` for semantic similarity checks) + Meilisearch
* **Scholarly APIs:** OpenAlex API, Crossref REST API, ORCID OAuth

---

## 🚀 Quick Start (Launch Your Instance)

```bash
git clone https://github.com
cd iqra-open-research
composer install && npm install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan horizon
