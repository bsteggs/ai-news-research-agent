# Autonomous AI Research Agent (n8n + Perplexity)

## Overview

This project is a fully autonomous AI research agent that monitors the latest developments in artificial intelligence, generates structured summaries, and delivers daily email briefings automatically.

The system integrates the Perplexity API with n8n workflow automation to perform real-time research, prevent duplicate reporting, and maintain a persistent historical log of findings.

This project demonstrates practical AI engineering, workflow automation, and production-style system integration.

---

## Features

- Automated daily AI news research
- AI-generated structured summaries
- Duplicate detection to prevent redundant reporting
- Automated email delivery via Gmail
- Persistent research logging in Google Sheets
- Fully autonomous scheduled execution
- Modular and scalable workflow design

---

## Architecture

Schedule Trigger  
→ Perplexity AI Research  
→ Deduplication Check  
→ Email Delivery (Gmail API)  
→ Research Logging (Google Sheets API)

---

## Workflow Screenshot

![Workflow](images/workflow.png)

---

## Example Email Output

![Email Output](images/email-output.png)

---

## Technologies Used

- n8n
- Perplexity API
- Large Language Models (LLMs)
- Gmail API
- Google Sheets API
- REST APIs
- JSON
- Docker

---

## How It Works

1. A schedule trigger activates the workflow daily.
2. The Perplexity API retrieves and summarizes the latest AI news.
3. The system checks historical logs to prevent duplicate reporting.
4. A formatted research digest is sent automatically via email.
5. The results are logged in Google Sheets for persistent tracking.

---

## Use Cases

- AI industry monitoring
- Automated research workflows
- Intelligent news aggregation
- Autonomous information systems

---

## Installation

### Requirements

- Docker
- n8n
- Perplexity API key
- Gmail account
- Google Sheets account

---

### Steps

1. Install Docker

2. Run n8n container

3. Import the workflow JSON file

4. Add credentials for:

   - Perplexity API
   - Gmail
   - Google Sheets

5. Activate the workflow

---

## Future Improvements

- Real-time news monitoring
- Web dashboard for visualization
- Vector database integration
- Multi-topic research tracking
- Slack and Discord integration

---

## Project Impact

This project demonstrates the ability to design and deploy a production-style autonomous AI system capable of:

- AI integration
- Workflow automation
- API orchestration
- Persistent data management

---

## Author

Brendan Stegner

---

## License

MIT License
