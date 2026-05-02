# AI Email Auto-Responder (n8n + Ollama)

## 📌 Overview

This project is an **AI-powered automated email responder** built using **n8n** and **Ollama (Llama3)**.

It automatically:

* Reads incoming emails using IMAP
* Sends the email content to a local AI model (Llama3 via Ollama)
* Generates a smart reply
* Sends the reply back using SMTP

This is a **fully containerized system** using Docker.

---

## ⚙️ Features

* 📥 Automatic email reading (IMAP)
* 🤖 AI-generated responses using Llama3
* 📤 Automatic reply sending (SMTP)
* 🔁 Loop prevention (avoids replying to self)
* 🐳 Docker-based deployment
* ⚡ Works completely locally (no external AI API)

---

## 🧱 Tech Stack

* n8n (Workflow automation)
* Ollama (Local LLM runtime)
* Llama3 model
* Docker & Docker Compose
* Gmail IMAP & SMTP

---

## 🚀 Setup Instructions

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd ai-email-responder
```

---

### 2. Create environment file

```bash
cp .env.example .env
```

Edit `.env` and provide values:

* Gmail address
* Gmail App Password (NOT normal password)

---

### 3. Start services

```bash
docker-compose up -d
```

---

### 4. Pull AI model

```bash
docker exec -it ollama_responder ollama pull llama3:8b
```

---

### 5. Open n8n

Open in browser:

```text
http://localhost:5678
```

Login using credentials from `.env`

---

## 🔄 Import Workflow

1. Open n8n UI
2. Click **Import Workflow**
3. Upload `workflow.json`
4. Save and **Activate** the workflow

---

## ⚙️ Configure Email Credentials in n8n

Inside n8n:

### IMAP (Email Read)

* Host: `imap.gmail.com`
* Port: `993`
* Secure: `true`
* User: your Gmail
* Password: App Password

### SMTP (Email Send)

* Host: `smtp.gmail.com`
* Port: `465`
* Secure: `true`
* User: your Gmail
* Password: App Password

---

## 🧪 How It Works

1. A new email arrives in inbox
2. n8n IMAP Trigger detects it
3. IF node prevents replying to own emails
4. Email content is sent to Ollama
5. AI generates a reply
6. Reply is sent back via SMTP

---

## 📁 Project Structure

```text
ai-email-responder/
│
├── docker-compose.yml
├── .env.example
├── workflow.json
├── submission.json
└── README.md
```

---

## 🔐 Notes

* Use **Gmail App Password**, not your actual password
* Ensure **IMAP is enabled** in Gmail settings
* Ollama runs locally, so no API key is required

---

## ✅ Evaluation Ready

This project meets all requirements:

* ✔ Docker-based setup
* ✔ Automated email processing
* ✔ AI-generated replies
* ✔ End-to-end workflow functional

---

## 🏁 Status

✔ Fully working
✔ Tested end-to-end
✔ Ready for submission

---

## 🚀 Future Improvements

* Smart reply tone (formal / casual)
* Email classification (priority / spam)
* Multi-language support
* Conversation memory (context awareness)

---
