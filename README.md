# 🤖 GTH Institute AI Chatbot — n8n Demo

> An AI-powered chatbot agent built with **n8n** for **GTH Institute** — automating student/visitor queries using Google Gemini, Google Sheets, and Gmail integration.

---

## 📌 Project Overview

This is a **demo project** showcasing an intelligent chatbot workflow built on [n8n](https://n8n.io/), an open-source workflow automation platform. The bot is designed to handle queries related to GTH Institute — answering questions automatically and escalating to an administrator via email when it can't find an answer.

---

## ✨ Features

- 🧠 **AI Agent** powered by **Google Gemini API** for natural language understanding
- 📊 **Google Sheets Integration** — GTH Institute details (courses, fees, contacts, etc.) used as a live knowledge base
- 📧 **Gmail Integration** — If the bot can't answer, it asks for the user's email and forwards the query to the administrator
- 💬 **Conversational Flow** — Handles multi-turn conversations gracefully
- 🔁 **Trigger-based Architecture** — Webhook trigger initiates the agent workflow

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| [n8n](https://n8n.io/) | Workflow automation platform |
| Google Gemini API | LLM / AI Agent backbone |
| Google Sheets | Knowledge base for GTH Institute data |
| Gmail | Email escalation to administrator |
| Webhook Trigger | Entry point for the chatbot |

---

## 🔄 Workflow Architecture

```
User Query (Webhook Trigger)
        ↓
   AI Agent (Google Gemini)
        ↓
  ┌─────────────────────┐
  │  Tool: Google Sheets │  ← GTH Institute Info
  └─────────────────────┘
        ↓
  Answer Found? 
  ├── YES → Return Answer to User
  └── NO  → Ask User for Email
              ↓
         Send Query + User Email to Admin (Gmail)
              ↓
         Inform User: "Your query has been forwarded to the administrator"
```

---

## 🚀 Getting Started

### Prerequisites

- [n8n](https://docs.n8n.io/hosting/) installed (self-hosted or cloud)
- Google Cloud account with:
  - Gemini API key enabled
  - Google Sheets API enabled
  - Gmail API / OAuth credentials

### Setup Steps

1. **Clone this repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/gth-institute-chatbot.git
   cd gth-institute-chatbot
   ```

2. **Import the workflow**
   - Open your n8n instance
   - Go to **Workflows → Import from File**
   - Select `gth_chatbot_workflow.json`

3. **Configure Credentials in n8n**
   - Add your **Google Gemini API Key**
   - Connect **Google Sheets** OAuth
   - Connect **Gmail** OAuth

4. **Update the Google Sheet ID**
   - In the Google Sheets node, replace the Sheet ID with your own GTH Institute data sheet

5. **Activate the Workflow**
   - Toggle the workflow to **Active**
   - Copy the Webhook URL and use it as your chatbot endpoint

---

## 📁 Repository Structure

```
gth-institute-chatbot/
├── gth_chatbot_workflow.json   # n8n workflow export
├── README.md                   # Project documentation
└── demo/
    └── demo_video.mp4          # Demo recording
```

---

## ⚠️ Disclaimer

This project is built for **demonstration purposes only**. It is not a production deployment for GTH Institute. Data in the Google Sheet is sample/mock data used for showcasing the workflow.

---

## 📬 Contact

Built by **[Your Name]**
- LinkedIn: [Your LinkedIn]
- GitHub: [Your GitHub]

---

## 📜 License

MIT License — feel free to fork and build upon this for your own institution!
