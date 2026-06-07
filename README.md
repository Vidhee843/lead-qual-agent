# Lead Qualification Agentic System

Built as part of my AI & Automation Fellowship at Community Works LLC — a Vermont-based home services startup. Production system, actively deployed.

## What it does
A 5-stage agentic pipeline that qualifies incoming leads from multiple channels before they reach a human, then pushes qualified leads directly into the Jobber CRM.

## Pipeline stages
1. **Intake** — collects leads from 5 channels (SMS, web form, email, WhatsApp, phone) via Twilio and Chatwoot
2. **Normalizer** — standardizes raw input into a consistent schema
3. **Completeness Check** — flags missing required fields (name, address, service type, urgency)
4. **LLM Follow-up Loop** — uses Anthropic API to ask targeted follow-up questions via SMS until the lead is complete
5. **Jobber Push** — pushes qualified leads to Jobber CRM via REST API

## Tech stack
- **Anthropic API** (Claude) — conversational follow-up logic
- **Python** — core orchestration and business logic
- **n8n** — workflow automation and routing
- **Twilio** — SMS communication layer
- **Chatwoot** — multi-channel inbox management
- **Supabase** — lead data storage and schema management
- **Jobber** — CRM for field service management

## Status
Active production build — started May 2026. Working directly with the founder.

> Note: Code is proprietary to Community Works LLC. This repo documents the system architecture and my contributions.
