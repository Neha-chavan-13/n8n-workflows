# Contract Expiry & Renewal Radar Workflow

## Summary TL;DR – Automate Contract Renewal Tracking & Alerts

This workflow automatically tracks contract expiry, prioritizes renewals, and alerts teams using Slack. It reads contract data from Google Sheets, filters unprocessed records, validates required fields, calculates expiry timelines, and assigns a priority score. High-priority contracts trigger AI-generated renewal strategies and Slack alerts, while others are monitored. Invalid data is flagged and updated back in the sheet.

### Quick Implementation Steps

1. Connect Google Sheets and Slack credentials in n8n
2. Import the workflow JSON
3. Configure your Google Sheet (Contract Tracker)
4. Set up Slack channel integration
5. Activate the Schedule Trigger (weekly execution)
6. Run and monitor results

---

## What It Does

This workflow automates the complete lifecycle of contract renewal monitoring. It ensures that contracts nearing expiry are identified early and prioritized based on business impact. By combining expiry timelines, contract value, risk level, and performance score, it calculates a structured priority score.

For high-priority contracts, the workflow uses an AI agent to generate clear and actionable renewal strategies. These insights help procurement teams decide whether to renew, renegotiate, or review contracts. Slack alerts ensure that critical contracts are not missed.

Additionally, the workflow maintains data quality by detecting invalid or incomplete records. These are flagged, reported, and updated in Google Sheets, ensuring the system remains reliable and accurate over time.

---

## Who’s It For

- Procurement Teams
- Vendor Management Teams
- Contract Administrators
- Finance & Operations Teams
- Organizations managing multiple supplier contracts

---

## Requirements

To use this workflow, you need:

- n8n (self-hosted or cloud)
- Google Sheets account (Contract Tracker sheet)
- Slack workspace with API access
- Groq/OpenAI-compatible AI model access
- Proper credentials configured in n8n:
  - Google Sheets OAuth2
  - Slack API
  - Groq API

---

## How It Works & How To Set Up

### Step 1: Schedule Trigger

- Node: **Run Weekly Contract Renewal Check**
- Runs every week (Monday at 9 AM)
- Can be modified as per requirement

### Step 2: Fetch Data

- Node: **Fetch Contract Tracker Data**
- Reads contract records from Google Sheets

### Step 3: Filter Unprocessed Records

- Node: **Check Unprocessed Contracts**
- Processes only rows where `Processed` is empty

### Step 4: Validate Required Fields

- Node: **Validate Required Contract Fields**
- Ensures:
  - ContractID is present
  - SupplierName is present
  - ExpiryDate is present

If invalid:

- Sends Slack alert
- Marks record as processed with error message

### Step 5: Calculate Days to Expiry

- Node: **Calculate Days to Expiry**
- Computes remaining days using current date

### Step 6: Calculate Priority Score

- Node: **Calculate Renewal Priority Score**

Scoring logic:

- Expiry urgency (≤30 days = high weight)
- Contract value (higher value = higher priority)
- Risk level (High/Medium impact)
- Performance score (low performance increases priority)

### Step 7: Identify High Priority Contracts

- Node: **Check High Priority Renewal**
- Filters contracts with `PriorityLevel = High`

### Step 8A: High Priority Flow

- Node: **Generate Renewal Strategy (AI)**
- Generates:
  - Recommendation
  - Reason
  - Risk
  - Next Steps

- Node: **Prepare Final Alert Data**
- Structures data for alerting

- Node: **Send Renewal Alert to Slack**
- Sends formatted alert to Slack channel

- Node: **Update High Priority Contract**
- Updates Google Sheet:
  - PriorityLevel
  - Recommendation
  - Processed = Yes

### Step 8B: Medium/Low Priority Flow

- Node: **Prepare Monitor Recommendation**
- Adds default monitoring message

- Node: **Update Monitored Contract**
- Updates sheet with monitoring recommendation

### Step 9: Invalid Data Handling

- Node: **Send Invalid Data Alert**
- Alerts about missing fields

- Node: **Mark Invalid Contract Data**
- Updates sheet with failure message

---

## How To Customize Nodes

- **Schedule Trigger**
  - Change frequency (daily/hourly)

- **Priority Scoring Logic**
  - Modify scoring weights in Code node

- **Slack Messages**
  - Customize alert format and content

- **AI Prompt**
  - Adjust tone, format, or decision rules

- **Google Sheet Columns**
  - Add/remove fields as needed

---

## Add-ons

You can extend this workflow with:

- Email notifications (Gmail node)
- Dashboard integration (Power BI / Looker)
- Auto-renewal approval system
- Risk trend analytics
- Contract owner reminders via email

---

## Use Case Examples

1. **Vendor Contract Monitoring**  
   Track supplier contracts and avoid missed renewals

2. **Procurement Risk Management**  
   Identify high-risk contracts before expiry

3. **Financial Planning**  
   Plan budgets based on upcoming renewals

4. **Performance-Based Renewal Decisions**  
   Use performance score to renegotiate contracts

5. **Compliance Tracking**  
   Ensure contracts are reviewed before expiry

There can be many more use cases depending on business needs.

---

## Troubleshooting Guide

| Issue                 | Possible Cause                 | Solution                                          |
| --------------------- | ------------------------------ | ------------------------------------------------- |
| No data processed     | Processed field already filled | Clear "Processed" column for testing              |
| Slack alert not sent  | Slack credentials incorrect    | Reconnect Slack API                               |
| Invalid data errors   | Missing required fields        | Ensure ContractID, SupplierName, ExpiryDate exist |
| AI output empty       | Model or API issue             | Check Groq/OpenAI credentials                     |
| Sheet not updating    | Matching column issue          | Ensure ContractID exists and matches              |
| Wrong priority levels | Scoring logic mismatch         | Adjust Code node logic                            |

---


