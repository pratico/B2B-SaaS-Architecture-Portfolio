# 🚀 B2B SaaS Architecture & Middleware Portfolio
**Antoniangelo Flore** — *Software Architect & Senior Backend Engineer (Node.js) | ETL & B2B Automation*

🇬🇧 / 🇺🇸 **ENGLISH** | [🇮🇹 Vai alla versione in Italiano](#-italiano)

> 🔒 **Note on Intellectual Property:**
> The source code for the SaaS modules, Gateways, and ETL engines listed below is **proprietary and protected in private repositories**. This public repository serves as architectural documentation to illustrate the engineering logic, fault-tolerant patterns, and measurable ROI of the infrastructures I design for E-commerce Teams, Web Agencies, and SMEs.

---

## ⚙️ The Engine: B2B DLQ Hub (Asynchronous Resilience Gateway)
A centralized middleware in **Node.js / Express / MySQL** designed to absorb the ETL (Extract, Transform, Load) and webhook load of e-commerce platforms and web agencies, acting as an asynchronous shield between client APIs and external services.

- **The Problem:** Agency and store servers crash under API traffic spikes or lose orders due to third-party endpoint failures (Data Pollution).
- **The Solution:** Zero-Trust architecture with Rate Limiting, Single-Flight locking, Multi-Workspace SHA-256/HMAC isolation, and intelligent routing.
- **Fault Tolerance (Amazon Filter):** Native implementation of **Dead-Letter Queue (DLQ)** and **Idempotent Atomic Replay**. No logistics payload, order, or lead is ever lost if an external server goes offline—failed payloads are persisted locally and replayed safely.

---

## 📦 Smart Data Importer & GDPR-Safe AI Catalog Enricher (10k–500k+ Rows)
High-throughput streaming ETL engine (**Node.js / Express / MySQL**) built to sanitize, normalize, and enrich massive supplier catalogs without exposing proprietary data to unverified third-party cloud tools.

- **B2B Lever:** Replaces 15+ hours/month of error-prone manual spreadsheet work and eliminates GDPR/NDA data leakage risks.
- **Operational Logic:** Streams **CSV, XML, and JSON** files up to **500,000+ rows** (with a standalone Zero-DB File Sanitizer mode), fixes encoding anomalies, deduplicates SKUs, generates clean HTML SEO product descriptions/translations in an isolated pipeline, and syncs sanitized data into ERPs or e-commerce platforms (e.g., **Shopify, WooCommerce, Magento, PrestaShop**).

---

## 🛡️ Zero-PII Local Automation, DevOps & Real-Time Dashboards
Privacy-first Linux microservices, **Vue 3 + TypeScript** operational UIs, and native **Chrome Extensions (Manifest V3)** engineered for deterministic local processing.

- **Web Terminal Hub (Node.js + Vue 3 / TypeScript + Socket.IO):** Local Linux multi-shell orchestrator (`node-pty`, `xterm.js`) featuring a real-time aaPanel-style telemetry dashboard (CPU/RAM/Load via `/metrics` namespace, Chart.js, and `/proc` port discovery) in Vite Island Architecture.
- **Zero-PII Local-OCR & Document Workflows:** Local Linux OCR (`pdftotext`, `tesseract-ocr`) for sensitive corporate PDFs (**DocVault**) and Zero-PII AI resume tailoring (**ATS CV & Job Application Hub**), ensuring personal or confidential data never leaves the private machine.
- **B2B Lead Qualification & Outreach CRM:** Native Chrome Extension (MV3) + Node.js/MySQL daemon performing stealth DOM ingestion from public business directories, automated company-size segmentation, and time-boxed SMTP/LinkedIn outreach with randomized anti-ban pacing.

---

### 🧪 Zero-Risk Evaluation (100% Asynchronous — No Calls Needed)
Want to verify output quality on your own data? Send a **messy 50-row sample** from a supplier CSV/XML/JSON feed via [antoniangeloflore.com](https://antoniangeloflore.com) — I will clean, normalize, and enrich it with SEO descriptions **for free within 24 hours**.

📫 **Contacts:** For custom ETL pipelines, webhook stabilization, or White-Label licensing, visit [antoniangeloflore.com](https://antoniangeloflore.com) (*video demos are in Italian with English CC; technical delivery is available in English*) or connect on [LinkedIn](https://www.linkedin.com/in/antoniangelo-f-30003622/).

---

<a name="-italiano"></a>
## 🇮🇹 ITALIANO

> 🔒 **Nota sulla Proprietà Intellettuale:**
> Il codice sorgente dei moduli SaaS, dei Gateway e dei motori ETL elencati di seguito è **proprietario e protetto in repository privati**. Questo repository pubblico funge da documentazione architetturale per illustrare logiche, pattern di resilienza e ROI misurabile delle infrastrutture che progetto per Agenzie Web, E-commerce e PMI.

---

## ⚙️ Il Motore: B2B DLQ Hub (Gateway Asincrono di Resilienza)
Un middleware centralizzato in **Node.js / Express / MySQL** progettato per assorbire il carico ETL (Extract, Transform, Load) e webhook di e-commerce e agenzie web, agendo come scudo asincrono tra le API dei clienti e i servizi esterni.

- **Il Problema:** I server delle agenzie crashano sotto i picchi di chiamate API o perdono ordini per guasti di servizi terzi (Data Pollution).
- **La Soluzione:** Architettura Zero-Trust con Rate Limiting, Single-Flight Pattern, isolamento Multi-Workspace SHA-256/HMAC e instradamento intelligente.
- **Tolleranza ai Guasti (Filtro Amazon):** Implementazione nativa di **Dead-Letter Queue (DLQ)** e **Replay Atomico Idempotente**. Nessun dato logistico, ordine o lead viene mai perso se un server esterno va offline: i payload falliti vengono salvati su DB locale e riprocessati in sicurezza.

---

## 📦 Smart Data Importer & Arricchitore Cataloghi AI GDPR-Safe (10k–500k+ Righe)
Motore ETL in streaming ad alte prestazioni (**Node.js / Express / MySQL**) progettato per bonificare, normalizzare e arricchire listini fornitori massivi senza esporre dati riservati a strumenti AI cloud pubblici non verificati.

- **Leva B2B:** Sostituisce oltre 15 ore mensili di lavoro manuale sui fogli di calcolo ed elimina i rischi di violazione GDPR/NDA sui listini riservati.
- **Logica Operativa:** Elabora in streaming file **CSV, XML e JSON** fino a **500.000+ righe** (anche in modalità File Sanitizer senza DB), corregge anomalie di encoding, deduplica gli SKU, genera descrizioni prodotto SEO in HTML e traduzioni in ambiente isolato e sincronizza i dati puliti nei gestionali o piattaforme e-commerce (es. **Shopify, WooCommerce, Magento, PrestaShop**).

---

## 🛡️ Automazione Locale Zero-PII, DevOps & Dashboard Real-Time
Microservizi Linux privacy-first, interfacce operative **Vue 3 + TypeScript** ed **Estensioni Chrome native (Manifest V3)** progettati per l'elaborazione deterministica locale.

- **Web Terminal Hub (Node.js + Vue 3 / TypeScript + Socket.IO):** Orchestratore multi-terminale Linux (`node-pty`, `xterm.js`) con dashboard di telemetria real-time stile aaPanel (CPU/RAM/Load su namespace `/metrics`, Chart.js e rilevazione porte via `/proc`) in Island Architecture con Vite.
- **Workflow Documentali Locali Zero-PII:** Pipeline OCR 100% locale su Linux (`pdftotext`, `tesseract-ocr`) per documenti riservati (**DocVault**) e motore CV ATS con prompt AI anonimizzati (**ATS CV & Job Application Hub**), garantendo che nessun dato personale o sensibile lasci mai la macchina privata.
- **B2B Lead Qualification & Outreach CRM:** Estensione Chrome nativa (MV3) + demone Node.js/MySQL per l'acquisizione dati da directory pubbliche, qualifica automatica per dimensione aziendale e invio cadenzato con pacing randomizzato anti-ban.

---

### 🧪 Prova a Rischio Zero (100% Asincrono — Zero Call)
Vuoi verificare la qualità dell'output sui tuoi tracciati reali? Invia un **campione sporco di 50 righe** (CSV/XML/JSON) tramite [antoniangeloflore.com](https://antoniangeloflore.com): lo bonifico, normalizzo e arricchisco con descrizioni SEO **gratuitamente entro 24 ore**.

📫 **Contatti:** Per pipeline ETL su misura, messa in sicurezza webhook o licenze White-Label, visita [antoniangeloflore.com](https://antoniangeloflore.com) o connettiti su [LinkedIn](https://www.linkedin.com/in/antoniangelo-f-30003622/).
