# VendSight
### AI-Powered IT Vendor Management & SLA Analytics Platform

**Personal Project | AI Engineering · Data Engineering · Python**

VendSight is a local-first platform designed to support IT vendor management through intelligent SLA document retrieval, structured service request analytics, and automated Excel data processing.

## Technology Stack

**AI Engineering:** RAG, Ollama (Qwen2.5), Sentence Transformers, ChromaDB

**Data Engineering:** Python, SQL, pandas, openpyxl, ETL

**Database:** SQLite

**Tools:** Git, GitHub, DB Browser for SQLite

## Implemented Features

- Multi-vendor SLA document ingestion, embeddings, and semantic search.
- Local LLM-powered question answering with source references.
- Deterministic extraction of SLA response and resolution times.
- Relational database for vendors, service requests, and SLA definitions.
- SQL analytics for SR counts, severity, closure rates, and resolution times.
- Initial automated Excel-to-SQL ingestion with validation and upsert logic.

## System Architecture

**AI Pipeline**

PDF Documents → Text Processing → Embeddings → ChromaDB → RAG → Local LLM

**Data Engineering Pipeline**

Excel Reports → pandas → Validation & Transformation → SQLite → SQL Analytics

## Development Roadmap

- [x] Local RAG prototype
- [x] Multi-vendor document retrieval
- [x] Relational SQL database foundation
- [x] Excel extraction and transformation
- [ ] Verify repeat-import idempotency
- [ ] Multi-vendor Excel ingestion
- [ ] Automated SLA breach evaluation
- [ ] SQL + RAG integration
- [ ] Web dashboard and REST API
- [ ] Automated testing and deployment

## Development Status

**Active Development — Prototype**

The project currently uses synthetic vendor agreements and service request records. The core document-retrieval workflow is functional, and the initial Excel-to-SQL import has executed successfully. Database verification and additional ETL testing remain in progress.

## Security & Source Code

VendSight is developed locally, with the full implementation maintained in a private repository.

This public repository provides project documentation and development milestones without exposing private source code, databases, or vendor information.

**Developed by Roaahamdy | 2026**
