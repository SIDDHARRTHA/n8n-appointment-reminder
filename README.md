# 🤖 AI-Powered Appointment Reminder (n8n Workflow)

This project is an **AI-powered appointment reminder system** built with **n8n**, **Google Calendar API**, **Retell AI**, and **Twilio**.  
It automatically fetches upcoming calendar events, calls clients using an AI voice assistant, and handles rescheduling requests by transferring calls to a human.

---

## 🚀 Features
- ⏰ **Automatic Scheduling** – Uses Google Calendar API to fetch upcoming appointments.  
- 🤖 **AI Agent** – Powered by Retell AI + Ollama for natural conversation.  
- 📞 **Voice Calls** – Clients receive appointment reminders via Twilio phone calls.  
- 🔄 **Human Escalation** – If client wants changes, the AI transfers the call to a human.  
- 🛠️ **Workflow Automation** – Built entirely with n8n, making it modular and easy to customize.  

---

## 🖼️ Workflow Overview
![Workflow](./assets/workflow.png)

---

## 🛠️ Tech Stack
- **n8n** – Workflow automation  
- **Google Calendar API** – Fetch appointments  
- **Retell AI** – Conversational AI voice agent  
- **Ollama Chat Model** – Language model processing  
- **Twilio** – Phone call integration  

---

## ⚡ Setup Instructions
1. Clone this repo:  
   ```bash
   git clone https://github.com/SIDDHARRTHA/n8n-appointment-reminder.git
   cd n8n-appointment-reminder
