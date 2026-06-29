# Smart Financial Health Tracker with AI Insights

## 🚀 Quick Start Summary (TL;DR)

This workflow collects user financial data via a form, validates inputs, calculates financial health scores, and generates personalized AI insights. It also monitors expenses, stores results in Google Sheets, and sends real-time updates to Slack.

### ⚡ Quick Implementation Steps

- Configure the form fields for financial input
- Connect your Groq AI credentials
- Set up Google Sheets with required columns
- Connect Slack and select a channel
- Activate the workflow

---

## What It Does

This workflow helps users track and evaluate their financial habits by collecting key inputs such as income, savings, investments, and expenses. It processes this data to calculate saving, investment, and expense scores, and combines them into a final financial health score.

Based on the calculated score, the workflow determines the user's financial status (Excellent, Good, or Needs Improvement). It then generates short personalized advice using AI. It also monitors spending behavior and provides alerts if expenses are too high.

All data is stored in Google Sheets for record-keeping, and a formatted summary is sent to Slack for quick and real-time insights.

---

## Who’s It For

- Individuals tracking personal finances
- Finance teams monitoring basic financial metrics
- Startups building financial tools
- Students learning n8n automation
- Developers exploring AI workflows

---

## Requirements

- n8n (self-hosted or cloud)
- Groq API credentials
- Google Sheets account with required columns
- Slack account with channel access

---

## How It Works & Setup Guide

### Form Setup

Create a form to collect:

- Monthly Income
- Amount Saved
- Amount Invested
- Expenses

### Data Preparation

The Set node organizes incoming data into structured fields like income, saved, invested, and expenses.

### Input Validation

The IF node checks whether all required values are present and valid before processing.

### Score Calculation

The Code node calculates:

- Saving Score
- Investment Score
- Expense Score
- Final Financial Score
- Financial Status

### AI Insights

The AI node generates short personalized financial advice based on the user’s data.

### Expense Monitoring

Another Code node checks spending levels and generates alerts if expenses are high.

### Processing Delay

The Wait node adds a small delay to ensure smooth workflow execution.

### Data Storage

The Google Sheets node stores all financial data and computed results.

### Output Formatting

The Set node prepares a clean summary including score, status, advice, and alerts.

### Slack Notification

The Slack node sends the final summary as a plain text message to a channel.

---

## How To Customize

- Modify form fields to include debt, EMI, or goals
- Adjust scoring logic in the Code node
- Update AI prompt for different advice styles
- Add more columns in Google Sheets
- Change Slack message format or destination
- Adjust Wait node timing

---

## Add-ons

- Email notifications
- Financial dashboards
- Historical trend tracking
- Integration with budgeting tools
- Advanced expense anomaly detection

---

## Use Case Examples

- Personal financial tracking
- Employee financial wellness programs
- Small business budget monitoring
- Financial advisory tools
- Learning automation projects

There can be many more use cases depending on your needs.

---

## Troubleshooting Guide

| Issue                           | Possible Cause                   | Solution                                     |
| ------------------------------- | -------------------------------- | -------------------------------------------- |
| No data in Google Sheets        | Incorrect mapping or credentials | Check Google Sheets setup and column mapping |
| Slack message not sent          | Wrong channel or credentials     | Verify Slack API and channel ID              |
| AI response missing             | API not configured               | Reconnect Groq credentials                   |
| Workflow stops after validation | Missing input values             | Ensure all form fields are filled            |
| Incorrect scores                | Data type issues                 | Ensure numeric values are properly handled   |

---


