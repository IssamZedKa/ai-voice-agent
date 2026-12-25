# AI Voice Agent

![Cover](cover.jpg)

**Live demo:** https://issamzedka.github.io/ai-voice-agent/
**Portfolio:** https://issamzedka.github.io/issam-services/

## Problem

Businesses miss calls outside working hours and repeat the same answers all day.

## Solution

Interactive demo of a voice agent that answers common questions, captures caller intent and hands over to a human when needed.

## Features

- Simulated call flow with intent detection
- Appointment/lead capture
- Human handoff path
- Call summary for the team

## How it works

1. Caller asks a question
2. Agent answers or captures details
3. Summary sent to the team / human handoff

## Tech stack

HTML, CSS, JavaScript (static demo); production: telephony + LLM + CRM

## Repository structure

```text
.
├── index.html          # Live demo (GitHub Pages entry point)
├── docs/
│   ├── architecture.md # System design and data flow
│   └── setup.md        # Local run + production setup
├── .gitignore
└── README.md
```

## Running locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Production version

This repository is the interactive demo. The production build connects the
same flow to real systems (store platform, WhatsApp Business API, CRM/Sheets,
n8n workflows) with the client's own credentials — see
[docs/setup.md](docs/setup.md). No real customer data or credentials are
stored in this repository.

## Author

**Issam ZedKa — ZedKa Automation**
AI automation for e-commerce: WhatsApp orders, COD confirmation, automatic
invoices and fast customer replies for Shopify and WordPress/WooCommerce.
