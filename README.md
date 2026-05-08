# SEO Intelligence & AI-Assisted WordPress Content Platform

## Project Overview

This project is an SEO intelligence and content generation platform developed during HackCamp at the University of Salford, in collaboration with an industry client (TilePlan UK). The goal was to design and implement a system that collects competitor SEO data, processes it into structured insights, and generates SEO-optimised content that can be published to WordPress.

The platform demonstrates how data processing, keyword gap analysis, and AI-driven insight generation can be combined into a scalable SEO workflow for real business use.

---

## Problem Statement

SEO teams often rely on fragmented tools for competitor analysis, keyword tracking, and insight generation. This leads to inconsistent data, slow decision-making, and manual processing overhead.

This project addresses that by providing:

- Automated cleaning and normalisation of competitor SEO datasets
- Keyword gap analysis comparing client rankings against competitor metadata
- On-page SEO evaluation across slugs, headings, and metadata
- Structured output formatted for AI insight generation and content creation

---

## My Role — Backend SEO Processing

I was responsible for the **SEO Processing Engine** — the layer that sits between raw competitor data and the AI insight generation system.

This involved:

- Defining the SEO data models used across the processing pipeline
- Implementing data cleaning and normalisation logic to standardise competitor datasets
- Developing keyword gap detection to identify opportunities competitors are not targeting
- Building on-page processing rules for slugs, H1/H2 compliance, and metadata quality
- Constructing structured JSON outputs for downstream AI and frontend use

---

## Key Features

- Automated normalisation of competitor SEO datasets into a consistent schema
- Keyword gap analysis — identifies what competitors rank for that the client doesn't, and vice versa
- On-page SEO scoring across URL slugs, heading structure, and keyword usage
- Structured output pipeline feeding AI insight generation and the frontend dashboard
- AI-formatted payloads ready for the page builder endpoint
- Full pipeline orchestration from data fetch through to structured output

---

## SEO Processing Pipeline

```
fetchCompetitorsFromAPI.js
        ↓
normalizeCompetitorData.js   ← cleans and unifies competitor datasets
        ↓
onPageProcessor.js           ← analyses titles, meta descriptions, keyword usage
slugRules.js                 ← scores URL slug quality
h1h2Rules.js                 ← checks heading compliance against main keyword
        ↓
keywordGapV2.js              ← detects gaps between client and competitor rankings
        ↓
seoOutputV2.js               ← builds the final structured SEO output object
        ↓
aiPayloadFormatter.js        ← formats insights for the AI Page Builder endpoint
        ↓
run_final_pipeline.js        ← production entry point
```

---

## Tech Stack

| Layer | Technologies |
|---|---|
| SEO Processing | JavaScript (ES Modules) |
| Backend Integration | Node.js, REST APIs |
| Supplementary Analysis | PHP |
| Frontend | React, Recharts |
| Automation | n8n |
| Database | MySQL |
| AI Insights | LLM-powered generation via structured prompts |

---

## System Architecture

The full platform is built as a modular, service-based system:

1. Automation workflows collect SEO and SERP data from external providers
2. Backend APIs validate and store data in a relational database
3. **The SEO processing engine cleans, analyses, and structures that data**
4. AI processes use the structured output to generate insights and content recommendations
5. Generated pages are exposed via API for frontend visualisation and optional WordPress publishing

My work sits at step 3 — transforming raw data into something the rest of the system can reliably use.

---

## Project Context

- **Client:** TilePlan UK
- **Setting:** University of Salford HackCamp — 2-week sprint
- **Team size:** 6 people
- **Methodology:** Agile Scrum with short sprints, daily stand-ups, sprint reviews, and retrospectives
- **Tools:** JIRA, Notion, GitHub, Microsoft Teams

---

## Running the Pipeline

```bash
# Install dependencies
npm install

# Run the production pipeline
node seo-processing-engine/run_final_pipeline.js
```

> **Note:** The pipeline connects to an internal University of Salford hosted API. Mock data in `/data-engine` can be used for local testing without live API access.
