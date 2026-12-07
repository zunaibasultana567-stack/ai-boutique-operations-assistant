# 👗 AI Boutique Business Operations Assistant (n8n)

![AI Boutique Operations Assistant banner](boutique-banner.jpg)

A daily AI business assistant for a small boutique owner. Every day it pulls the shop's **sales, payments, expenses and inventory** from Google Sheets, calculates the key numbers, has AI write a short **daily business brief**, and sends it to the owner on **WhatsApp**.

Built with **n8n**, a **Groq LLM**, **Google Sheets** and the **Green API** WhatsApp gateway.

---

## ✨ What it does

- ⏰ **Runs automatically every day** on a schedule
- 📊 **Collects data from 4 sheets:** sales, payments, expenses and inventory
- 🧮 **Calculates key business metrics** from the combined data with a JavaScript Code node
- 🧠 **AI writes a daily brief** in plain language: what went well, what needs attention
- 📱 **Sends the brief on WhatsApp**, so the owner sees it without opening a dashboard

## 🔄 How it works

```
Schedule trigger (daily)
      │
      ▼
Get payment data ┐
Get sales data   ├─► Merge all sheets data
Get expense data │
Get inventory    ┘
      │
      ▼
Calculate business metrics (Code node)
      │
      ▼
Generate daily brief (Groq LLM)
      │
      ▼
Send WhatsApp brief (Green API)
```

### 🧩 Workflow in n8n

![AI Boutique Operations Assistant n8n workflow](boutique-workflow.png)

## 🛠️ Tech Stack

| Tool | Used for |
|---|---|
| n8n | Workflow automation and scheduling |
| Google Sheets | Sales, payments, expenses and inventory data |
| JavaScript (Code node) | Business metric calculations |
| Groq (LLM) | Writing the daily brief |
| Green API | Sending WhatsApp messages |

## 🚀 How to use

1. Import `workflow.json` into n8n (**Workflows → Import from file**).
2. Add your Google Sheets and Groq credentials.
3. Replace `YOUR_SHEET_ID` with your own sheets.
4. In the **Send WhatsApp Brief** node, replace `YOUR_INSTANCE_ID`, `YOUR_API_TOKEN` and the phone number with your own Green API details.
5. Activate the workflow.

> 🔒 All credentials, API tokens, phone numbers and sheet IDs have been removed from this file.

---

Built by **[Zunaiba Sheikh](https://github.com/zunaibasultana567-stack)** · [Portfolio](https://zunaiba-portfolio-new.vercel.app) · [LinkedIn](https://www.linkedin.com/in/zunaiba-sheikh)
