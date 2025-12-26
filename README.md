# Senior-AI-Engineer  
Agentic AI App Review Trend Analysis

## Overview
This project implements an Agentic AI system to analyze Google Play Store app reviews over time and generate a trend analysis report highlighting key issues, feature requests, and user feedback.

The system processes daily batches of reviews starting from June 1, 2024, consolidates semantically similar feedback into unified topics, and tracks how frequently each topic appears over a rolling time window. This enables product teams to identify emerging issues and trends effectively.

---

## Problem Statement
User reviews often contain:
- Noisy language  
- Synonyms and paraphrased complaints  
- Repeated feedback expressed differently  

**Example:**
- “Delivery guy was rude”  
- “Delivery partner behaved badly”  
- “Delivery person was impolite”  

These must be treated as a **single topic** to avoid fragmented trend analysis.

Traditional topic modeling approaches (LDA, TopicBERT) struggle with this requirement due to low semantic recall. Therefore, this solution uses an **Agentic AI approach combined with semantic embeddings**.

---

## Key Features
- 📅 Daily batch processing of app reviews  
- 🧠 Agentic AI architecture for review understanding  
- 🔗 Semantic topic consolidation using embeddings  
- 📈 Trend analysis table (Topics × Dates)  
- 🧩 Extensible design (LLM-based or offline processing)  
- 💰 Zero-cost offline mode (no API dependency required)

---

## System Architecture
