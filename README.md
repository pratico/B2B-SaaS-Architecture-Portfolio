<a id="english"></a>
# 🚀 B2B SaaS Architecture, Cloud & Middleware Portfolio
**Antoniangelo Flore** — *Software Architect & Senior Backend Engineer (Node.js) | API, ETL & Async Systems*

🇬🇧 / 🇺🇸 **ENGLISH** | [🇮🇹 Vai alla versione in Italiano](#italiano)

> 🔒 **Intellectual Property & Demo Policy:**
> The source code for the SaaS modules, Gateways, and ETL engines below is **proprietary and kept in private repositories**. No commercial source code or live application URLs are exposed publicly. This repository documents the architecture, resilience patterns, and infrastructure choices behind the systems I build. **Live demos (AWS EC2 / Linux VPS) and code walkthroughs are available via screen-sharing during technical interviews.**

### Core Stack & Availability
- **Backend & Data:** Node.js, Express, Handlebars (HBS), JavaScript ES6+, MySQL 8.0 / MariaDB, Redis (`ioredis`), REST APIs — supporting modules in TypeScript, PostgreSQL, React, Vue.js 3, Chart.js, and Socket.IO
- **Cloud & DevOps:** Docker Compose, AWS EC2 (`eu-north-1`, IAM/MFA, Security Groups, Budget Alerts), Linux VPS (Nginx, PM2, Let's Encrypt SSL), multi-target Bash CI/CD
- **Availability:** Full-Time / EU Full-Remote engineering roles & targeted B2B collaborations *(fluent technical English reading/writing & async collaboration; spoken interviews in Italian)*

---

## ⚙️ The Engine: B2B DLQ Hub & Gateway (Asynchronous Choke Point)
A centralized middleware in **Node.js / Express / MySQL** engineered to absorb the ETL (Extract, Transform, Load) and webhook load of e-commerce platforms and web agencies, acting as an asynchronous shield between client APIs and downstream services.

- **The Problem:** Agency and store backends degrade under API traffic spikes or drop orders during third-party endpoint outages (data loss & duplication).
- **The Solution:** Multi-tenant Zero-Trust gateway featuring Rate Limiting, Single-Flight locking, SHA-256 / HMAC-SHA256 workspace isolation, Redis caching (`ioredis`, 15s TTL with graceful MySQL fallback), and intelligent routing.
- **Fault Tolerance (DLQ & Idempotent Replay):** Native **Dead-Letter Queue (DLQ)** and idempotent atomic replay designed to prevent payload loss when downstream servers go offline—failed requests are persisted locally and reprocessed asynchronously.
- **Observability:** Analytics dashboard built with **React, TypeScript, and Chart.js** (Health Score, 14-day trend, and asynchronous Bulk Replay).

---

## 📦 Smart Data Importer & GDPR-Safe AI Catalog Enricher (10k–500k+ Rows)
High-throughput streaming ETL engine (**Node.js / Express / EJS / MySQL 8.0**) built to sanitize, normalize, and enrich large supplier catalogs while keeping sensitive pricing and proprietary fields isolated from external cloud tools.

- **B2B Impact:** Replaces 15+ hours/month of error-prone manual spreadsheet work and significantly reduces GDPR/NDA data leakage risks.
- **Operational Logic:** Streams **CSV, XML, and JSON** files up to **500,000+ rows** (including a standalone Zero-DB File Sanitizer mode), fixes encoding anomalies, deduplicates SKUs, generates clean HTML SEO product descriptions/translations in an isolated pipeline (Zero-PII fields only), exports CSV error reports, and prepares sanitized data for ERPs and e-commerce platforms (e.g., **Shopify, WooCommerce, Magento, PrestaShop**).
- **Dual-Environment Deployment:** Verified on both **Linux VPS (PM2)** and **AWS EC2 (`eu-north-1`)** via **Docker Compose** behind **Nginx reverse proxy + Let's Encrypt SSL**.

---

## ☁️ Cloud Infrastructure, Docker & Multi-Target CI/CD (`Sync-Manager`)
Production-style deployment architecture managed through a zero-dependency Bash CI/CD orchestrator supporting two distinct server targets:

- **AWS EC2 (`eu-north-1`) — Containerized Stack:**
  - **Docker Compose** isolating `Node.js 20 Alpine` (`app`) and `MySQL 8.0` (`db`), with DB `healthcheck` gating application startup.
  - Persistent volume (`mysql_data`), bind mounts for `uploads/` and `exports/`, dedicated non-root MySQL user, and `.env`-injected secrets.
  - Automated collation normalization (`utf8mb4_uca1400_ai_ci` -> `utf8mb4_0900_ai_ci`) for MariaDB-to-MySQL 8.0 migrations.
  - Hardened AWS setup: **IAM/MFA**, **AWS Budgets Alerts**, dedicated **Security Groups**, key-based SSH (`.pem`), **Nginx reverse proxy**, and **Let's Encrypt SSL (HTTPS)**.
- **Linux VPS — Native Stack:**
  - Node.js processes managed with **PM2**, behind Nginx reverse proxy and SSL.
- **Multi-Target Orchestration (`sync-manager.sh`):** Interactive server selector separating project lists, SSH auth modes (custom SSH port with PM2 zero-downtime restart on VPS; `.pem` SSH with conditional `docker compose up -d --build` on AWS), strict `rsync` exclusions, and automatic local Git versioning.

---

## 🛡️ Zero-PII Local Document Intelligence & B2B Automation
Privacy-oriented Linux microservices and native **Chrome Extensions (Manifest V3)** engineered for deterministic local processing and automated B2B operations.

- **Zero-PII Local-OCR Pipeline (DocVault):** Extracts structured metadata, deadlines, and compliance data from sensitive corporate PDFs/scans using local Linux OCR binaries (`pdftotext`, `tesseract-ocr`), keeping document processing on the private server without sending files to external cloud APIs.
- **B2B Lead Qualification & Outreach CRM:** Native Chrome Extension (MV3) + Node.js/MySQL daemon performing structured DOM ingestion from public business directories, automated company-size segmentation, and rate-paced SMTP/CRM outreach workflows.

---

### 🧪 Technical Evaluation & Live Walkthroughs
To protect proprietary IP and production infrastructure, live URLs and commercial source code are not publicly exposed.

- **For Recruiters & Engineering Teams:** Full live demonstrations on **AWS EC2 (Docker Compose)** and **Linux VPS (PM2)**, along with private code walkthroughs, are available via **screen-sharing during technical interviews**.
- **For B2B Architecture Inquiries:** If you need to evaluate custom ETL pipelines, webhook resilience (DLQ/idempotency), or White-Label licensing, reach out via [antoniangeloflore.com](https://antoniangeloflore.com) to schedule a technical assessment.


🔒 **Proprietary Software Asset (All Rights Reserved):** This repository is part of my Professional Portfolio ([antoniangeloflore.com](https://antoniangeloflore.com) — *note: video demos are currently in Italian; both the portfolio portal and B2B technical delivery are available in English*). Source code and internal packaging are kept private for operational security and NDA compliance.

📫 **Contacts:** For Full-Remote engineering roles, custom ETL pipelines, webhook stabilization, or White-Label licensing, visit [antoniangeloflore.com](https://antoniangeloflore.com) or connect on [LinkedIn](https://www.linkedin.com/in/antoniangelo-f-30003622/).

---

<a id="italiano"></a>
## 🇮🇹 ITALIANO

[🇬🇧 Back to English](#english)

> 🔒 **Proprietà Intellettuale & Policy Demo:**
> Il codice sorgente dei moduli SaaS, dei Gateway e dei motori ETL elencati di seguito è **proprietario e custodito in repository privati**. Nessun sorgente commerciale né URL pubblico delle applicazioni viene esposto online. Questo repository documenta l'architettura, i pattern di resilienza e le scelte infrastrutturali dei sistemi che progetto. **Dimostrazioni live (AWS EC2 / Linux VPS) e walkthrough del codice sono disponibili in condivisione schermo durante i colloqui tecnici.**

### Stack Principale & Disponibilità
- **Backend & Dati:** Node.js, Express, Handlebars (HBS), JavaScript ES6+, MySQL 8.0 / MariaDB, Redis (`ioredis`), REST API — moduli dedicati in TypeScript, PostgreSQL, React, Vue.js 3, Chart.js e Socket.IO
- **Cloud & DevOps:** Docker Compose, AWS EC2 (`eu-north-1`, IAM/MFA, Security Groups, Budget Alerts), Linux VPS (Nginx, PM2, SSL Let's Encrypt), CI/CD multi-target in Bash
- **Disponibilità:** Inserimento Full-Time / Full-Remote (Italia / UE, anche **L.68/99**) e collaborazioni tecniche B2B *(buona lettura/scrittura tecnica in inglese; colloqui orali in italiano)*

---

## ⚙️ Il Motore: B2B DLQ Hub & Gateway (Choke Point Asincrono)
Un middleware centralizzato in **Node.js / Express / MySQL** progettato per assorbire il carico ETL (Extract, Transform, Load) e webhook di e-commerce e agenzie web, agendo come scudo asincrono tra le API dei clienti e i servizi esterni.

- **Il Problema:** I server delle agenzie e degli e-commerce rallentano o vanno in errore sotto i picchi di chiamate API, perdendo ordini per guasti di servizi terzi (perdita dati e duplicazioni).
- **La Soluzione:** Gateway multi-tenant Zero-Trust con Rate Limiting, Single-Flight Pattern, isolamento workspace SHA-256 / HMAC-SHA256, caching Redis (`ioredis`, TTL 15s con fallback su MySQL) e instradamento intelligente.
- **Tolleranza ai Guasti (DLQ & Replay Idempotente):** Implementazione nativa di **Dead-Letter Queue (DLQ)** e replay atomico idempotente progettata per prevenire la perdita di payload in caso di downtime di servizi esterni: le richieste fallite vengono salvate localmente e riprocessate in modo asincrono.
- **Osservabilità:** Dashboard analitica in **React, TypeScript e Chart.js** (Health Score, trend 14 giorni e Bulk Replay asincrono).

---

## 📦 Smart Data Importer & Arricchitore Cataloghi AI GDPR-Safe (10k–500k+ Righe)
Motore ETL in streaming ad alte prestazioni (**Node.js / Express / EJS / MySQL 8.0**) progettato per bonificare, normalizzare e arricchire listini fornitori massivi mantenendo prezzi e campi riservati isolati dai servizi cloud esterni.

- **Impatto B2B:** Sostituisce oltre 15 ore mensili di lavoro manuale sui fogli di calcolo e riduce in modo drastico i rischi di esposizione GDPR/NDA sui listini riservati.
- **Logica Operativa:** Elabora in streaming file **CSV, XML e JSON** fino a **500.000+ righe** (anche in modalità File Sanitizer senza DB), corregge anomalie di encoding, deduplica gli SKU, genera descrizioni prodotto SEO in HTML e traduzioni in pipeline isolata (campi Zero-PII), esporta report errori in CSV e prepara i dati puliti per gestionali o piattaforme e-commerce (es. **Shopify, WooCommerce, Magento, PrestaShop**).
- **Deploy in Doppio Ambiente:** Collaudato sia su **Linux VPS (PM2)** sia su **AWS EC2 (`eu-north-1`)** tramite **Docker Compose** dietro **reverse proxy Nginx + SSL Let's Encrypt**.

---

## ☁️ Infrastruttura Cloud, Docker & CI/CD Multi-Target (`Sync-Manager`)
Architettura di deploy gestita tramite un orchestratore CI/CD zero-dependency scritto in Bash che separa due ambienti server distinti:

- **AWS EC2 (`eu-north-1`) — Stack Containerizzato:**
  - **Docker Compose** con isolamento tra `Node.js 20 Alpine` (`app`) e `MySQL 8.0` (`db`), con `healthcheck` sul database prima dell'avvio dell'applicazione.
  - Volume persistente (`mysql_data`), bind mount dedicati per `uploads/` ed `exports/`, utente MySQL non-root e configurazione tramite `.env`.
  - Normalizzazione automatica della collation (`utf8mb4_uca1400_ai_ci` -> `utf8mb4_0900_ai_ci`) per migrazioni da MariaDB a MySQL 8.0.
  - Sicurezza AWS: **IAM/MFA**, **AWS Budgets Alerts**, **Security Groups** dedicati, accesso SSH con chiave `.pem`, **reverse proxy Nginx** e certificato **SSL Let's Encrypt (HTTPS)**.
- **Linux VPS — Stack Nativo:**
  - Processi Node.js gestiti con **PM2**, dietro reverse proxy Nginx e SSL.
- **Orchestrazione Multi-Target (`sync-manager.sh`):** Menu interattivo che separa elenchi progetti, modalità SSH (porta dedicata con restart zero-downtime PM2 su VPS; chiave `.pem` con `docker compose up -d --build` condizionato alla presenza di `.env` su AWS), esclusioni `rsync` rigorose e versioning Git locale automatico.

---

## 🛡️ Document Intelligence Locale Zero-PII & Automazione B2B
Microservizi Linux privacy-first ed **Estensioni Chrome native (Manifest V3)** progettati per l'elaborazione deterministica locale e l'automazione B2B.

- **Pipeline Local-OCR Zero-PII (DocVault):** Estrae metadati strutturati, scadenze e dati amministrativi da PDF e scansioni aziendali riservate utilizzando motori OCR locali su Linux (`pdftotext`, `tesseract-ocr`), mantenendo l'elaborazione sul server privato senza inviare documenti a servizi cloud esterni.
- **B2B Lead Qualification & Outreach CRM:** Estensione Chrome nativa (MV3) + demone Node.js/MySQL per l'acquisizione strutturata di dati da directory pubbliche, qualifica automatica per dimensione aziendale e flussi SMTP/CRM cadenzati.

---

### 🧪 Valutazione Tecnica & Demo Live
Per tutela della proprietà intellettuale e sicurezza dell'infrastruttura, gli URL live e il codice sorgente commerciale non sono esposti pubblicamente.

- **Per Recruiter e Team Tecnici:** Dimostrazioni dal vivo su **AWS EC2 (Docker Compose)** e **Linux VPS (PM2)**, insieme al walkthrough privato del codice, sono disponibili **in condivisione schermo durante i colloqui tecnici**.
- **Per Richieste Architetturali B2B:** Per valutare pipeline ETL su misura, messa in sicurezza webhook (DLQ/idempotenza) o licenze White-Label, puoi contattarmi tramite [antoniangeloflore.com](https://antoniangeloflore.com) per un confronto tecnico mirato.


🔒 **Asset Software Proprietario (Tutti i diritti riservati):** Questo repository fa parte del Portfolio Professionale ([antoniangeloflore.com](https://antoniangeloflore.com)). Per sicurezza operativa e conformità NDA, il codice sorgente e il packaging interno non sono esposti pubblicamente.

📫 **Contatti:** Per ruoli Full-Remote (anche L.68/99), pipeline ETL su misura, messa in sicurezza webhook o licenze White-Label, visita [antoniangeloflore.com](https://antoniangeloflore.com) o collegati su [LinkedIn](https://www.linkedin.com/in/antoniangelo-f-30003622/).
