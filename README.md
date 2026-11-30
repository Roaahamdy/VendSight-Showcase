# VendSight
### Local AI-Powered IT Vendor Intelligence Platform

**AI Engineering · Data Engineering · Python · RAG · Local LLMs**

**Project Status:** Completed Functional Prototype | Enterprise Readiness in Progress

VendSight is an independently developed AI-powered application designed to help IT Vendor Relationship Management teams analyze SLA compliance, service requests, vendor performance, and contractual documents.

The application combines structured SQL analytics with Retrieval-Augmented Generation (RAG) and local language models to provide evidence-based vendor intelligence.

## Application Preview

![VendSight Overview Dashboard](overview.png)

![VendSight Service Request Analytics](service_requests.png)

*Screenshots from the working application using synthetic data.*

## Key Features

- **Hybrid AI Architecture:** Combines SQLite analytics with ChromaDB document retrieval.
- **Local AI Assistant:** Uses Ollama and Qwen3 for natural-language vendor questions.
- **Intelligent Tool Orchestration:** Routes questions to appropriate analytics and document-retrieval functions.
- **RAG Document Intelligence:** Extracts and retrieves contractual SLA information from PDFs.
- **Data Engineering Pipelines:** Processes vendor Excel reports, surveys, and SLA documents.
- **SLA Analytics:** Calculates vendor compliance, incident severity, resolution times, and historical trends.
- **Incident Intelligence:** Categorizes recurring service request issues and verifies associated records.
- **Data Integrity:** Includes SHA-256 source verification, audit logging, and SQLite backups.
- **Interactive Dashboards:** Provides vendor reporting and analytics through Streamlit and Plotly.

## Technology Stack

| Area | Technologies |
|---|---|
| AI / LLM | Ollama, Qwen3 |
| RAG | ChromaDB, Sentence Transformers |
| Backend | Python |
| Data Engineering | pandas, openpyxl, SQLite |
| Visualization | Streamlit, Plotly |
| Document Processing | PyMuPDF |
| Data Integrity | SHA-256, audit logging |

## Architecture

**Structured Data:** Excel → Validation & Ingestion → SQLite → Analytics

**Unstructured Data:** SLA PDFs → Text Extraction → Embeddings → ChromaDB → Verified Retrieval

**AI Layer:** Intent Analysis → Tool Orchestration → Local Qwen3 → Evidence-Grounded Answers

**Application:** Streamlit Dashboard and AI Vendor Assistant

## Engineering Highlights

This project demonstrates practical experience with local LLM inference, RAG architecture, AI orchestration, ETL pipelines, SQL analytics, document verification, and modular Python application development.

Targeted tests have validated selected AI routing, hybrid retrieval, synchronization, and analytics scenarios.

## Current Limitations

VendSight is a functional prototype using synthetic data, not a production-deployed enterprise application. Enterprise authentication, scalability testing, comprehensive automated testing, and deployment hardening remain future work.

**Source code:** Maintained in a separate private development repository during security and publication review.

---

**Independent AI & Data Engineering Portfolio Project**
