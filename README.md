# VendSight

### AI-Powered IT Vendor Intelligence Platform

**Turning fragmented vendor data, contractual obligations, and operational records into intelligent, evidence-based insights.**

**AI Engineering · Data Engineering · Software Engineering**

**Python · Qwen3 · Ollama · RAG · ChromaDB · SQLite · Streamlit**

**Project Status:** Functional Prototype Completed | Enterprise Product Development Ongoing

---

## The Vision

Organizations depend on technology vendors to deliver critical services, maintain systems, and meet contractual service-level agreements.

However, understanding how well those vendors perform often requires analyzing multiple Excel reports, reviewing SLA contracts, comparing historical data, and manually investigating recurring operational issues.

**VendSight was developed to address this challenge.**

It is a local-first, AI-powered IT Vendor Intelligence platform that brings structured operational data, contractual documents, performance analytics, and natural-language AI assistance into one integrated application.

The goal is not simply to visualize vendor performance, but to make vendor information **easier to access, analyze, verify, and act upon**.

Rather than searching through multiple files or manually calculating performance indicators, users can explore interactive dashboards and ask questions directly about their vendor data.

---

## Why This Project Matters

Traditional vendor reporting tools can answer questions such as:

*How many service requests did a vendor receive?*

But more complex questions require connecting multiple sources of information:

- What contractual obligations did the vendor agree to?
- How does actual SLA performance compare with contractual targets?
- Which technical issues occur repeatedly?
- How has vendor performance changed across reporting years?
- Can an AI Assistant explain these findings using verifiable evidence?

Answering these questions reliably requires more than a dashboard or a standalone chatbot.

**VendSight combines data engineering, deterministic analytics, and AI-powered document intelligence to address these challenges within a unified architecture.**

The platform is designed around local processing, making it particularly relevant to organizations that prefer to keep sensitive operational information within their own infrastructure.

---

## Explore VendSight

### Application Screenshots

The following screenshots highlight selected capabilities of the working application, demonstrated using synthetic data.

| Application View | What It Demonstrates |
|---|---|
| [Overview Dashboard](Overview.png) | Vendor portfolio visibility, performance indicators, and reporting controls |
| [Service Request Analytics](Service%20Requests.png) | Service request distribution, severity analysis, and vendor performance |
| [Year-over-Year Analysis](Year%20Over%20Year.png) | Historical performance trends and annual comparisons |
| [Average Resolution Time](Average%20Resolution%20time.png) | Resolution-time analysis across vendors and incident severities |

**These screenshots represent only part of the project.** Much of VendSight's engineering lies behind the interface, including its AI orchestration, RAG pipelines, data processing services, and evidence verification mechanisms.

---

## What I Built

VendSight brings together several engineering disciplines within a single application.

### 1. AI-Powered Vendor Intelligence

Developed a local AI Assistant that interprets natural-language questions and connects them to relevant vendor information.

Implemented capabilities include:

- Local LLM inference using **Qwen3 4B Instruct through Ollama**.
- AI-based intent classification and question routing.
- Custom tool planning and orchestration.
- Hybrid question answering across structured and unstructured information.
- Evidence-grounded response generation.
- Source references for operational records and contractual documents.
- Validation mechanisms designed to reduce unsupported or fabricated answers.

Instead of relying entirely on language-model-generated reasoning, VendSight delegates operational calculations to Python and SQL functions.

This separation helps maintain consistency between the source data and reported results.

### 2. Hybrid RAG Architecture

Designed and implemented a Retrieval-Augmented Generation pipeline for contractual SLA documents.

The pipeline processes PDF files, extracts text, generates semantic embeddings, and stores indexed document chunks in ChromaDB.

Implemented technologies and techniques include:

- PDF text extraction with PyMuPDF.
- Semantic embeddings using **all-MiniLM-L6-v2**.
- Local vector indexing with ChromaDB.
- Vendor-aware document retrieval.
- Source and page references.
- SHA-256 source-file verification.
- SLA document version tracking.

A distinguishing feature is the combination of document retrieval with structured operational analytics.

**The system can use verified contractual evidence and recorded performance metrics within the same analytical workflow.**

### 3. Data Engineering & Pipeline Development

Built Python-based ingestion and synchronization workflows to process vendor operational information from multiple source files.

The implementation includes:

- Excel ingestion for service request reports.
- Annual vendor survey processing.
- Vendor onboarding and configurable source mappings.
- Data validation and transformation.
- Structured SQLite storage.
- Historical reporting consistency.
- Existing-record updates and duplicate prevention.
- File-change detection and synchronization tracking.
- Audit-event logging.
- Database backups and recovery verification.

A unified synchronization process coordinates vendor onboarding, structured data ingestion, SLA document processing, and source tracking.

The pipelines provide the structured foundation required for both dashboard analytics and AI-assisted queries.

### 4. Vendor Performance & SLA Analytics

Developed analytical services and interactive dashboards that turn operational records into measurable vendor performance indicators.

Implemented analysis includes:

- SLA compliance percentages.
- Service request volumes.
- Complied versus failed service requests.
- Severity-based distributions.
- Average resolution times.
- Vendor performance comparisons.
- Annual performance trends.
- Survey-based evaluations.
- Data quality and synchronization visibility.

The reporting logic preserves each service request's original opening year, including cases where incidents are resolved in subsequent years.

This supports consistent historical reporting without counting the same incident in multiple reporting periods.

### 5. AI-Assisted Incident Intelligence

Implemented an incident-analysis workflow that uses service request descriptions to identify recurring technical issue categories.

The workflow combines AI-assisted interpretation with Python-based verification.

Rather than allowing the language model to freely invent incident counts or identifiers, VendSight validates returned SR references and calculates category totals programmatically.

This approach was developed to improve the traceability of AI-assisted incident analysis.

Issue categories are treated as interpretations of available descriptions, not automatically verified root causes.

---

## How VendSight Works

The architecture separates operational analytics, document intelligence, and AI reasoning into dedicated components.

### Structured Data Pipeline

**Vendor Excel Reports → Validation & Transformation → SQLite → Analytics Services**

Handles service requests, vendor performance records, surveys, and SLA calculations.

### Document Intelligence Pipeline

**SLA PDFs → Text Extraction → Chunking → Embeddings → ChromaDB → Verified Retrieval**

Makes contractual information searchable while preserving source traceability.

### Intelligent Orchestration Layer

**User Question → Intent Analysis → Tool Planning → Data Retrieval → Local LLM → Evidence-Grounded Answer**

Determines whether a question requires SQL analytics, document evidence, or a combination of both.

### Presentation Layer

**Streamlit + Plotly → Interactive Dashboards and AI Vendor Assistant**

Provides an interface for exploring vendor data and interacting with the intelligence services.

---

## Real-World Questions VendSight Is Designed to Answer

The following examples illustrate the value of combining AI with structured data and document retrieval.

| Business Question | How VendSight Approaches It |
|---|---|
| What was Oracle's SLA compliance in 2026? | Retrieves recorded operational performance from SQLite analytics |
| What is Oracle's contractual P1 resolution target? | Retrieves relevant information from an indexed SLA document |
| Compare actual SLA compliance against contractual targets. | Combines operational analytics with verified contractual evidence |
| What are the most common technical issues for a vendor? | Categorizes available SR descriptions and verifies the associated records |
| How has vendor performance changed over time? | Uses historical reporting data and analytical calculations |

These scenarios demonstrate why VendSight goes beyond a conventional BI dashboard or document chatbot.

Its architecture is built to connect information sources that would otherwise require separate analysis.

---

## Engineering Decisions That Matter

Developing VendSight involved more than integrating existing libraries.

Several design decisions were made to address practical reliability and data-processing challenges.

| Engineering Challenge | Design Approach |
|---|---|
| LLMs can generate unsupported numerical answers | Use deterministic Python and SQL analytics for operational calculations |
| Contractual information can become outdated | Verify retrieved document evidence against source-file hashes |
| Questions may require multiple information sources | Implement hybrid tool orchestration |
| AI-generated incident references may be incorrect | Validate SR identifiers and calculate totals programmatically |
| Vendor reports change over time | Implement synchronization, validation, and file tracking |
| Historical incidents can span multiple years | Preserve reporting-year attribution using opening dates |
| Operational processing requires traceability | Maintain audit events and source information |

**The central engineering principle behind VendSight is that AI should assist interpretation while verified data and deterministic functions remain responsible for factual calculations.**

This is particularly important in applications where inaccurate information could affect business decisions.

---

## Technology Stack

| Engineering Area | Technologies |
|---|---|
| Programming | Python 3.13, SQL |
| Local AI | Ollama, Qwen3 4B Instruct |
| Retrieval-Augmented Generation | ChromaDB, Sentence Transformers |
| Embeddings | all-MiniLM-L6-v2 |
| Structured Data | SQLite |
| Data Processing | pandas, openpyxl |
| Document Processing | PyMuPDF |
| Visualization | Streamlit, Plotly |
| AI Orchestration | Custom Python services |
| Data Integrity | SHA-256, audit logging, database backups |
| Development | Git, GitHub, VS Code |

---

## Technical Validation & Reliability

VendSight has been exercised through targeted development scenarios using synthetic datasets.

The implemented system has demonstrated functioning workflows across data ingestion, synchronization, SLA calculations, document retrieval, intent classification, tool orchestration, and hybrid AI question answering.

Reliability-oriented features include:

- Source-grounded document retrieval.
- Validation of operational identifiers and analytical counts.
- Data quality and ingestion checks.
- Audit logging and synchronization tracking.
- Database backup and isolated restore verification.

These measures establish a foundation for reliable behavior but do not replace comprehensive benchmarks, security reviews, load testing, or production acceptance testing.

**The focus is on building an AI application whose outputs can be traced back to underlying data rather than treating generated responses as inherently reliable.**

---

## Project Evolution

### Functional Prototype — Implemented

The current VendSight milestone includes:

- Working data ingestion and synchronization pipelines.
- Vendor performance and SLA analytics.
- Interactive dashboard interfaces.
- Local PDF-based RAG.
- Qwen3 integration.
- AI intent analysis and tool orchestration.
- Hybrid analytical and contractual question answering.
- AI-assisted incident categorization.
- Source verification, auditing, and targeted functional testing.

### Enterprise Readiness — Future Development

The next engineering phase will focus on preparing VendSight for secure, reliable organizational use.

Priorities include:

- Enterprise authentication and role-based permissions.
- Expanded automated regression testing.
- Formal AI accuracy and hallucination evaluation.
- Performance and scalability optimization.
- Deployment automation and containerization.
- CI/CD pipelines.
- Operational monitoring and disaster recovery.
- Secure on-premises deployment and user acceptance testing.

The current project is a **completed functional prototype milestone**, not a production-certified enterprise application.

---

## What This Project Demonstrates

VendSight reflects hands-on engineering experience across three interconnected domains.

**AI Engineering**

Designing RAG pipelines, integrating local LLMs, implementing AI intent analysis, building tool orchestration, and developing evidence-grounded generation workflows.

**Data Engineering**

Building ingestion pipelines, transforming and validating structured data, maintaining SQL-backed analytics, tracking data changes, and preserving reporting consistency.

**Software Engineering**

Designing modular Python services, integrating multiple storage systems, creating interactive applications, implementing recovery mechanisms, and making architectural trade-offs based on application requirements.

The project demonstrates an approach to software development where **AI capabilities are integrated into a functional business application rather than developed as an isolated demonstration**.

---

## About VendSight

VendSight is an independently developed AI and Data Engineering portfolio project inspired by real challenges in IT Vendor Relationship Management.

Its long-term vision is to evolve into a commercially viable, locally deployable platform that supports more efficient, transparent, and data-driven vendor management.

The current prototype has been developed and tested with synthetic data.

**Source Code:** Maintained in a separate private development repository while publication and security requirements are being reviewed.

---

### From Vendor Data to Vendor Intelligence

*VendSight brings together data engineering, business analytics, and applied AI to explore how organizations can understand vendor performance through connected, evidence-based information.*
