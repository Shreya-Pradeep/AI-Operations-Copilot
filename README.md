# AI Operations Investigation Copilot — Starter Dataset

# AI Operations Copilot

### An AI-powered logistics investigation and decision-support system using RAG

## Overview

AI Operations Copilot is an AI-powered system designed to help logistics companies investigate delayed shipments, identify potential operational issues, retrieve relevant company policies, and generate structured investigation reports.

The system combines operational data analysis, semantic search, FAISS vector storage, and Google's Gemini models to provide evidence-based recommendations.

## Problem Statement

Logistics companies handle large volumes of shipment records, delivery delays, and customer support tickets. Investigating these issues manually can be time-consuming.

This project aims to simplify the investigation process by combining shipment data with company policies and generating structured, policy-aware reports.

## Key Features

- Shipment and customer support data analysis
- Identification of operational delay patterns
- Shipment-specific investigation context generation
- Policy document processing and text chunking
- Semantic embeddings using Gemini
- FAISS-based vector similarity search
- Retrieval-Augmented Generation (RAG)
- AI-generated operational investigation reports
- Evidence-based recommendations and escalation guidance

## System Architecture

1. **Data Input:** Shipment records and customer support tickets are loaded using Pandas.
2. **Data Analysis:** Operational patterns are analysed to identify potential delay factors.
3. **Context Preparation:** Relevant shipment details and associated customer tickets are collected.
4. **Policy Processing:** Company policy documents are divided into meaningful sections.
5. **Embedding Generation:** Gemini embedding models convert policy sections into vector representations.
6. **Vector Storage:** FAISS stores and retrieves relevant policy sections through similarity search.
7. **RAG Pipeline:** Retrieved policies and shipment information are combined into a structured prompt.
8. **Report Generation:** Gemini generates an operational investigation report with findings and recommendations.

## Technologies Used

- Python
- Pandas
- NumPy

---

**Developed as an AI/ML and Generative AI engineering project.**

