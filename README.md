# n8n AI Automation Portfolio

A collection of production-ready AI automation workflows built with **n8n**, **Google Workspace**, **Meta Graph API (WhatsApp, Messenger & Instagram)**, **Telegram**, and **LLMs (Gemini & Groq)**.

## Live Project Website
- **Live Demo:** https://ahmedgamal474.github.io/N8nProtfolio/

---

## Project 1: AHMD People — End-to-End AI HR Automation

| Workflow | Trigger | Description |
| :--- | :--- | :--- |
| **01 - Recruitment Intake** | Form Trigger | Validates PDF CVs, prevents duplicate applications, stores CVs in Google Drive, and logs records in Google Sheets. |
| **02 - AI Screening** | Schedule (Hourly) | Evaluates new applicants against role requirements using AI, updates scores in Sheets, and emails interview invites or declines. |
| **03 - Error Handler** | Error Trigger | Captures execution failures across workflows, logs error details to Google Sheets, and sends email alerts. |
| **04 - Policy Loader** | Startup / Daily / Manual | Syncs HR policy documents from Google Drive into the in-memory vector store for up-to-date RAG retrieval. |
| **05 - RAG HR Assistant** | Chat Trigger | Answers employee policy questions strictly grounded in the uploaded HR documents. |
| **06 - Job Application Coach** | Form Trigger | Analyzes a candidate's CV against a target job description and emails a personalized coaching report. |

---

## Project 2: Dawaa دواء — Smart Pharmacy WhatsApp & Telegram Assistant

| Workflow | Trigger | Description |
| :--- | :--- | :--- |
| **DawaaResv** | WhatsApp & Telegram Triggers | Reads medicine requests or prescription photos via Gemini Vision, fuzzy-matches against the Google Sheets catalog, auto-reserves OTC items for 2 hours, and routes controlled/unclear items to a pharmacist on Telegram with inline Approve/Reject buttons. |
| **Dawaa2Error** | Schedule & Error Triggers | Runs a 15-minute sweep to expire uncollected reservations and restore stock, sends a nightly low-stock reorder list at 22:00, and classifies/logs runtime errors. |

---

## Project 3: Fenjan فنجان — Café DM Ordering & Kitchen Automation

| Workflow | Trigger | Description |
| :--- | :--- | :--- |
| **Fenjan 1 · DM Orders (Messenger + Instagram)** | Facebook & Instagram Triggers | Handles customer DMs in Egyptian Arabic, English, and Franco-Arabic using Gemini 3.5 Flash, manages persistent carts in Google Sheets, enforces operating hours, logs confirmed orders, and alerts the kitchen on Telegram. |
| **Fenjan 2 · Kitchen, Daily Special & Errors** | Form, Schedule & Error Triggers | Updates order statuses via a kitchen web form and notifies customers on Messenger/Instagram, publishes scheduled daily specials to the Facebook Page at 09:00, and logs/alerts runtime errors. |

---

## Required Services & Credentials
- **n8n** (Self-hosted via Docker or Cloud)
- **Google Cloud OAuth2** (Google Sheets, Google Drive, Gmail)
- **Google Gemini API** (Embeddings, Vision & LLM reasoning)
- **Groq API** (Fast LLM inference for screening and agents)
- **Meta Graph API** (WhatsApp Cloud API, Facebook Messenger & Instagram Messaging)
- **Telegram Bot API** (Staff approvals, kitchen alerts & error notifications)

## How to Import & Run
1. Download the sanitized JSON files from this repository.
2. In your n8n instance, create a project folder and import each `.json` file via **Import from File**.
3. Configure your own **Google OAuth2**, **Gemini**, **Groq**, **Meta Graph API**, and **Telegram** credentials in n8n.
4. Replace the placeholder IDs (`YOUR_ID`, `YOUR_CHATID`) in Google Sheets, Google Drive, and Telegram nodes with your own IDs.
5. Link the respective Error Handler workflow in the workflow settings and activate (Publish) all workflows.