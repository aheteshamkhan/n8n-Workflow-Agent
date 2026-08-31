# n8n-Workflow-Agent
🤖 AI Email Classifier &amp; Auto-Draft Generator | Gmail + OpenAI + n8n

# 🤖 AI-Powered Gmail Email Classifier & Auto-Draft Generator

An intelligent email automation workflow built with **n8n, Gmail, and OpenAI** that automatically analyzes incoming emails, classifies them based on their content and priority, and generates appropriate email draft responses.

## 🚀 Workflow

Gmail Trigger
      ↓
Text Classifier
      ↓
   ┌───────────────┐
   ↓               ↓
Sponsorship    High Priority
   ↓               ↓
OpenAI          OpenAI
   ↓               ↓
Gmail Draft     Gmail Draft

## ✨ Features

- 📩 Automatically detects new Gmail emails
- 🧠 Uses OpenAI for intelligent text classification
- 🏷️ Categorizes emails into different types/priorities
- 💼 Identifies sponsorship-related emails
- 🚨 Handles high-priority emails separately
- ✍️ Generates AI-powered email responses
- 📝 Creates response drafts directly in Gmail
- ⚡ Fully automated using n8n
- 🔄 Reduces manual email processing

## 🛠️ Technologies Used

- **n8n** – Workflow automation
- **Gmail** – Email trigger and draft creation
- **OpenAI** – Email classification and response generation
- **AI Text Classification** – Intelligent email routing

## 🔄 How It Works

1. Gmail Trigger detects a new incoming email.
2. The email content is sent to the **Text Classifier**.
3. OpenAI analyzes the email and determines its category.
4. Sponsorship emails are routed through a dedicated AI response flow.
5. High-priority emails are routed through a separate response flow.
6. OpenAI generates an appropriate response.
7. The generated response is automatically saved as a **Gmail Draft**.
8. The user can review and send the draft manually.

## 🎯 Use Case

This workflow is useful for professionals, freelancers, creators, and businesses who receive a large number of emails and want to automate email classification and response preparation while keeping human control over the final message.

## 🔐 Human-in-the-Loop

The workflow creates **draft emails instead of automatically sending messages**, allowing the user to review, edit, and approve every AI-generated response before sending.

## 📌 Project Goal

The goal of this project is to demonstrate how **Generative AI + Workflow Automation + Email APIs** can be combined to build a practical AI-powered email management system.
