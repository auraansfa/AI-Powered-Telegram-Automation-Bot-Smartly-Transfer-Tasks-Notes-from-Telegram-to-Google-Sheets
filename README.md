# AI-Powered Telegram Automation Bot

An intelligent **n8n** automation workflow that captures casual messages from **Telegram**, classifies intent using an **AI Agent (OpenRouter)**, formats the output with **JavaScript**, and dynamically routes tasks or notes into **Google Sheets** in real time.

## 📌 Background
This project was born out of pure frustration with the tedious, manual process of logging study notes and assignments into Google Sheets one by one. Instead of switching tabs and typing manually, this system lets you send a casual text via Telegram and lets AI handle the heavy lifting.

## 🎯 Goal
Automatically process and categorize incoming Telegram messages using an AI Agent, then route the structured data to the right Google Sheet in real time.

## 🛠️ Tools & Architecture
- **[n8n](https://n8n.io/)** — Central workflow orchestrator
- **Telegram Trigger** — Captures incoming bot messages instantly
- **AI Agent ([OpenRouter](https://openrouter.ai/))** — Analyzes context and intent, and extracts structured data using built-in Memory & Tools
- **Code Node (JavaScript)** — Cleans, formats, and standardizes the AI's raw output
- **Switch Node** — Evaluates category rules to route data to the target destination
- **Google Sheets** — Automatically appends rows to `catatan sehari hari` or `tugas aura`

## ⚙️ How It Works
1. **Capture:** A new message on the Telegram bot triggers the n8n workflow.
2. **AI Parse:** The AI Agent determines whether the message is a casual note or an assignment.
3. **Format:** A JavaScript node normalizes the response into a clean payload.
4. **Route:** The Switch node directs the item based on its assigned category.
5. **Log:** The record is appended to the matching Google Sheet (`catatan sehari hari` or `tugas aura`) in real time.

## 🚀 Setup & Usage
1. Import the workflow JSON file from this repository into **n8n**.
2. Add credentials for **Telegram Bot**, **OpenRouter**, and **Google Sheets**.
3. Verify the target spreadsheet ID and sheet names (`catatan sehari hari` and `tugas aura`).
4. Activate the workflow and send a note or task to your Telegram bot.

## ✨ Result
No more manual copy-pasting drama. Messages are understood by AI, sorted, and logged into the right spreadsheet automatically.

---
**Aura Nursyafa**  
AI Automation Engineer Specialist | Web Development  
[LinkedIn](https://www.linkedin.com/in/aura-nursyafa/)
