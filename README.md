# VendSight

### AI-Powered IT Vendor Intelligence Platform

**AI Engineering · Data Engineering · Software Engineering**

**Python | Qwen3 | Ollama | RAG | ChromaDB | SQLite | Streamlit**

**Project Status:** Completed Functional Prototype · Enterprise Readiness in Progress

---

## Overview

**VendSight** is a local-first AI-powered platform developed to support IT Vendor Relationship Management (VRM) through intelligent data analysis, SLA monitoring, and contractual document intelligence.

The project combines **data engineering, structured analytics, Retrieval-Augmented Generation (RAG), and local Large Language Models (LLMs)** to transform vendor operational data into actionable insights.

Unlike a traditional reporting dashboard, VendSight includes an AI Assistant capable of interpreting natural-language questions, selecting appropriate analytical tools, retrieving verified contractual evidence, and generating context-aware answers.

The platform was independently developed as a practical AI and Data Engineering project, with an architecture designed for future on-premises enterprise deployment.

---

## Application Screenshots

The following screenshots demonstrate selected features of the working VendSight application, using synthetic data.

| Application View | Description |
|---|---|
| [Overview Dashboard](Overview.png) | Vendor portfolio metrics, evaluations, reporting filters, and performance indicators |
| [Service Request Analytics](Service%20Requests.png) | SR volume, severity distribution, and SLA compliance analysis |
| [Year-over-Year Performance](Year%20Over%20Year.png) | Historical reporting and annual vendor performance comparisons |
| [Average Resolution Time](Average%20Resolution%20time.png) | Vendor resolution-time analytics across service request severities |

**The screenshots represent only a portion of VendSight's implemented functionality.** The platform also includes backend AI intelligence, document retrieval, data ingestion, synchronization, and auditing components.

---

## Key Capabilities

### 1. AI Engineering & Intelligent Automation

- **Local LLM Integration:** Runs Qwen3 4B Instruct locally through Ollama.
- **Hybrid RAG Architecture:** Combines semantic document retrieval with structured SQLite analytics.
- **AI Intent Analysis:** Determines whether a question requires analytics, contractual documents, or both.
- **Intelligent Tool Orchestration:** Plans and executes approved backend tools according to user intent.
- **Evidence-Grounded Answers:** Uses retrieved operational records and document evidence to support responses.
- **AI-Assisted Incident Analysis:** Categorizes recurring technical issues using SR descriptions.
- **Hallucination Mitigation:** Includes source verification and deterministic validation of SR references and analytical counts.

### 2. Data Engineering & Processing

- Excel ingestion pipelines for vendor service requests and annual surveys.
- Vendor onboarding and configurable data mappings.
- Data validation, transformation, and SQLite storage.
- Unified data synchronization across multiple data sources.
- Historical SR reporting and duplicate-prevention logic.
- File-change tracking and audit logging.
- SQLite backup and recovery verification.

### 3. SLA & Vendor Performance Intelligence

- SLA compliance monitoring and vendor performance analysis.
- Service request trends and severity distribution.
- Average resolution-time reporting.
- Vendor comparisons across reporting years.
- Survey-based performance evaluation.
- Contractual SLA document extraction and retrieval.
- SLA document version tracking and SHA-256 integrity verification.

### 4. Interactive Application

VendSight provides a Streamlit-based interface covering:

- Vendor Performance Overview
- Service Request Explorer
- AI Vendor Assistant
- SLA Document Explorer
- Data Quality Monitoring
- Data Synchronization
- Audit History

The application integrates traditional analytical dashboards with AI-assisted question answering.

---

## System Architecture

VendSight uses a modular architecture that separates data processing, analytics, document intelligence, and AI orchestration.

**Structured Data Pipeline**

Excel Reports → Data Validation & Transformation → SQLite → Analytics Services

**Document Intelligence Pipeline**

SLA PDFs → Text Extraction → Chunking → Embeddings → ChromaDB → Verified Retrieval

**AI Intelligence Layer**

User Question → Intent Analyzer → Tool Orchestrator → Structured Analytics / Document Retrieval → Local Qwen3 → Evidence-Grounded Answer

**Presentation Layer**

Streamlit + Plotly → Interactive Dashboards & AI Vendor Assistant

### Architectural Highlights

- **Local-first processing:** Core AI inference and data processing run locally rather than relying on hosted LLM APIs.
- **Separation of concerns:** Dedicated services for ingestion, analytics, document retrieval, and orchestration.
- **Traceability:** Operational and document-based answers can reference underlying records and sources.
- **Data integrity:** File hashing, version tracking, validation, and auditing support reliable processing.
- **Extensibility:** Modular components provide a foundation for future enterprise integration and deployment.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python 3.13, SQL |
| Local LLM | Ollama, Qwen3 4B Instruct |
| RAG & Embeddings | Sentence Transformers, all-MiniLM-L6-v2 |
| Vector Database | ChromaDB |
| Structured Database | SQLite |
| Data Engineering | pandas, openpyxl |
| Document Processing | PyMuPDF |
| Data Visualization | Streamlit, Plotly |
| AI Orchestration | Custom Python tool orchestration |
| Data Integrity | SHA-256, audit logging, SQLite backups |
| Development | Git, GitHub, VS Code |

---

## Engineering Challenges & Solutions

| Challenge | Implemented Approach |
|---|---|
| Retrieving contractual facts accurately | RAG with source-file verification and document references |
| Answering operational questions reliably | SQLite-backed analytical functions |
| Questions requiring multiple data sources | Hybrid AI tool orchestration |
| Preventing invented incident records | SR identity validation and Python-based counting |
| Processing changing vendor reports | Data synchronization, validation, and file tracking |
| Maintaining historical reporting consistency | Opening-year attribution and existing-record updates |
| Tracking contractual document changes | SHA-256 verification and SLA version management |

These design decisions reflect the project's emphasis on **reliability, traceability, and practical AI integration**.

---

## Testing & Technical Validation

VendSight has undergone targeted development testing using synthetic datasets.

Successfully exercised scenarios include:

- AI intent classification across six representative questions.
- Structured vendor analytics and SLA performance queries.
- Verified contractual SLA document retrieval.
- Analytics-only and hybrid tool-plan execution.
- AI-assisted incident categorization with verified SR references.
- Six-stage data synchronization.
- Historical service request reporting.
- SQLite backup and isolated restore verification.

**Testing
