# SDR Enrichment Automation – MVP
End-to-end SDR lead enrichment MVP using n8n, OpenAI, and Google Sheets to automate research, reduce manual effort, and generate evidence-grounded sales briefs.

## Overview

The system ingests new leads, enriches company data, generates structured SDR research briefs, and distributes outputs via email and CRM updates.

It is designed to reduce manual research time and standardize lead intelligence.

## Architecture

The workflow consists of four stages:

1. Lead Intake & Validation
2. Data Enrichment & Caching
3. AI-Based Research Generation
4. Distribution & Reporting

See `/docs` for detailed diagrams.

## Key Features

- Lead deduplication and validation
- Domain-level caching to reduce cost
- Evidence-grounded LLM outputs
- Strict JSON schema enforcement
- Automated email notifications

## Tech Stack

- n8n (workflow orchestration)
- Google Sheets (mock CRM)
- OpenAI API (research generation)
- Gmail (notifications)

## Repository Structure

- `/n8n` – Workflow exports
- `/docs` – Architecture and workflow docs
- `/screenshots` – Example outputs
- `/notes` – Design decisions

## MVP Scope

This is a functional prototype intended to demonstrate core architecture and feasibility.

Some fields may return "Unknown" when source data is incomplete. Future enhancements are outlined in the documentation.

## Setup

1. Import the workflow JSON into n8n
2. Configure credentials (Sheets, OpenAI, Gmail)
3. Update webhook URLs
4. Run test payloads
<img width="1752" height="504" alt="image" src="https://github.com/user-attachments/assets/972e07b3-a561-46e9-96d6-372061fff979" />

## Author

Venkata Naidu
