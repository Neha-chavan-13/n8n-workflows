# Supplier Contract Renewal Prediction Workflow

## Summary TL;DR — Automate Contract Risk Detection & Renewal Decisions

This workflow automatically evaluates supplier contracts on a weekly basis by combining contract data with supplier performance metrics. It calculates a risk score, detects silent value leakage, generates AI-driven insights, and recommends actions such as renew, renegotiate, or terminate. High-risk contracts trigger Slack alerts, while all results are stored in Google Sheets for tracking.

### Quick Implementation Steps

1. Connect Google Sheets (Contracts + Performance data)
2. Configure weekly Schedule Trigger
3. Set up Groq API credentials
4. Connect Slack for alerts
5. Run workflow and monitor results in Google Sheets

## What It Does

This workflow helps procurement teams make smarter contract renewal decisions by analyzing supplier contracts using real operational data. It pulls contract details and supplier performance metrics from Google Sheets, merges them, and evaluates risk using a custom scoring logic. The system calculates multiple factors such as delivery performance, quality scores, SLA breaches, price changes, and usage efficiency. It also identifies silent value leakage, where contracts appear active but deliver low value. To enhance decision-making, an AI model generates structured insights including risk level, business reasoning, and negotiation advice. Based on the risk score, the workflow automatically determines whether a contract should be renewed, renegotiated, or terminated, and triggers alerts for high-risk contracts.

## Who’s It For

- Procurement Managers
- Supply Chain Analysts
- Vendor Management Teams
- Operations Leaders
- Finance & Cost Optimization Teams

## Requirements to Use This Workflow

- n8n instance (cloud or self-hosted)
- Google Sheets account with contract data sheet and supplier performance sheet
- Groq API credentials for AI insights
- Slack workspace for alerts
- Proper column structure in sheets (e.g., supplier_name, contract_value, usage, etc.)

## How It Works & How To Set Up

### Step 1: Schedule Trigger

Configure "Run Weekly Contract Evaluation" node and set it to run weekly.

### Step 2: Fetch Data from Google Sheets

Use "Fetch Contract Data" to connect contract spreadsheet and "Fetch Supplier Performance Data" to connect performance sheet.

### Step 3: Merge Data

Use "Merge Contract & Performance Data" node and match using supplier_name.

### Step 4: Risk Analysis

"Analyze Risk & Detect Value Leakage" Code Node calculates risk score using delivery rate, quality score, SLA breaches, price increase, and usage ratio. It also detects silent value leakage and generates recommendation (Renew / Renegotiate / Do Not Renew).

### Step 5: AI Insight Generation

"Generate AI Contract Insights" uses structured prompt and "AI Model (Groq)" generates risk level, final decision, business reasoning, and negotiation advice.

### Step 6: Merge AI Output

Use "Merge AI Insights with Data" to combine AI output with computed data.

### Step 7: Decision Logic

"Is Contract High Risk?" IF Node checks condition risk_score >= 40.

### Step 8: High Risk Flow

Send Slack alert using "Send High Risk Alert", determine action using Set Node, and store in Google Sheets using "Save High Risk Contracts".

### Step 9: Low Risk Flow

Determine action using Set Node and store results in "Save Low Risk Contracts".

## How To Customize Nodes

- Modify thresholds and scoring weights in Code Node
- Customize AI prompt format and output
- Change IF node condition threshold
- Enhance Slack message with additional fields
- Extend Google Sheets mapping with more columns

## Add-ons (Enhancements)

- Email alerts for stakeholders
- Dashboard integration (Power BI / Looker Studio)
- Jira or task creation for high-risk contracts
- Supplier performance trend tracking
- Multi-level approval workflows

## Use Case Examples

1. Identify underperforming supplier contracts before renewal deadlines
2. Detect hidden financial losses due to low contract usage
3. Automate vendor performance monitoring across departments
4. Trigger proactive renegotiation discussions
5. Improve procurement decisions using AI insights  
   There can be many more use cases depending on business needs.

## Troubleshooting Guide

| Issue                      | Possible Cause         | Solution                           |
| -------------------------- | ---------------------- | ---------------------------------- |
| Data not merging correctly | supplier_name mismatch | Ensure exact matching field names  |
| Risk score always 0        | Missing numeric values | Verify numeric fields in sheets    |
| AI output not generated    | Groq API issue         | Check credentials and connection   |
| Slack alerts not sent      | Wrong channel ID       | Reconnect Slack and verify channel |
| Data not saving            | Column mismatch        | Ensure correct mapping             |
| Workflow not triggering    | Schedule issue         | Verify trigger configuration       |


