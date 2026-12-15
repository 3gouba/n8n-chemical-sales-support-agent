# B2B Chemical Sales & Customer Support AI Agent

An AI-powered sales and customer support agent built with **n8n** and **Google Gemini**. It helps chemical distribution businesses automate daily customer inquiries, take supply orders, log complaints, and schedule factory visits using **Google Sheets** as a database and **Gmail** for order confirmations.

## Overview

In B2B chemical supply, sales and support teams often spend hours answering repetitive pricing questions, manually typing orders into spreadsheets, and tracking support tickets.

I built this workflow to act as a reliable digital assistant that speaks natural Egyptian Arabic, fetches accurate prices directly from a live sheet, validates customer details before saving anything, and sends confirmation emails only after records are properly stored.

## What It Does

* **Live Product & Price Lookup:** Checks real-time cash and credit prices in EGP directly from the `Products` sheet without making up numbers.

* **Order Processing:** Collects customer details, validates Egyptian phone numbers (`01XXXXXXXXX`), summarizes the order total for confirmation, and saves new orders (`ORD-XXXX`) with a `new` status.

* **Complaint Tracking:** Logs customer issues and contact info into the `Complaints` sheet under a unique reference ID (`CMP-XXXX`).

* **Factory Visit Booking:** Schedules factory inspection appointments (`VIS-XXXX`) with visitor and facility details.

* **Multi-Request Handling:** Understands compound messages where a customer asks about prices, places an order, and books a visit all at once.

* **Automated Email Confirmations:** Sends clean confirmation emails via Gmail immediately after a record is written to Google Sheets.

## Tech Stack

* **Workflow Engine:** n8n (Self-Hosted v2.50+)

* **AI Model:** Google Gemini (`models/gemini-3.5-flash-lite`, temperature `0.2`)

* **Memory:** Window Buffer Memory for multi-turn conversation context

* **Database:** Google Sheets (`Chemical_Company_DB`)

* **Email:** Gmail API (OAuth 2.0)

### How It Works

```
Customer Message -> AI Agent (Gemini + Memory)
                      |-> Get_Products (Google Sheets)
                      |-> Create_Order (Google Sheets)
                      |-> Log_Complaint (Google Sheets)
                      |-> Schedule_Visit (Google Sheets)
                      |-> Send_Confirmation_Email (Gmail)

```

## Database Structure

The Google Sheet (`Chemical_Company_DB`) consists of four tabs:

| Tab Name | Columns | 
| ----- | ----- | 
| **Products** | Product ID, Product Name, Category, Unit, Cash Price, Credit Price, Stock Status | 
| **Orders** | Order ID, Customer Name, Phone, Address, Products Items, Status, Order Date, Delivery Date | 
| **Complaints** | Complaint ID, Customer Name, Phone, Details, Status | 
| **Visit_Requests** | Visit ID, Full Name, Phone, Email, Factory Name, Visit Datetime, Status | 

You can check `database/schema_template.md` for detailed column formatting notes.

## Project Files

```
n8n-chemical-sales-support-agent/
├── README.md
├── workflow/
│   └── chemical_ai_agent_v5.3.json    # Exported n8n workflow
├── database/
│   └── schema_template.md             # Google Sheets column setup
├── prompts/
│   └── system_prompt.md               # Agent instructions and rules
└── docs/
    ├── architecture.png               # Workflow screenshot
    └── demo_execution.png             # Chat and tool execution screenshot

```

## Setup Guide

1. **Import the Workflow**
   Open your n8n dashboard and import `workflow/chemical_ai_agent_v5.3.json`.

2. **Add Your Credentials**

   * **Google Gemini API:** Paste your API key from Google AI Studio and select `models/gemini-3.5-flash-lite`.

   * **Google Sheets OAuth2:** Connect your Google account (make sure Google Sheets and Drive APIs are enabled).

   * **Gmail OAuth2:** Connect your Gmail account and turn off **Append n8n Attribution**.

3. **Set Up Google Sheets**

   * Create a spreadsheet matching `database/schema_template.md` and replace `YOUR_GOOGLE_SHEET_ID` in the four Sheets nodes.

   * Set the phone number and date columns to **Plain Text** format so leading zeros and dates stay intact.

4. **Check Expressions**
   Make sure n8n expressions start directly with `{{ $fromAI(...) }}` without a leading `=` sign so Google Sheets does not treat text values as formulas.

## Testing

The workflow was tested against four end-to-end scenarios (both separately and combined in one message):

* **Pricing Check:** Returned exact cash and credit prices from the `Products` tab.

* **New Order:** Saved an `ORD-XXXX` entry with valid phone and date formatting, then sent a confirmation email.

* **Complaint Log:** Saved a `CMP-XXXX` ticket and sent an email receipt.

* **Visit Request:** Logged a `VIS-XXXX` appointment and confirmed via email.

---

## Project Screenshots

### Workflow Architecture
![Workflow Architecture](docs/architecture.png)

### Test Execution 1
![Test Execution 1](docs/test_1.png)

### Test Execution 2
![Test Execution 2](docs/test_2.png)



## Author

**Mohamed** — Computer Engineering & AI Automation Builder
