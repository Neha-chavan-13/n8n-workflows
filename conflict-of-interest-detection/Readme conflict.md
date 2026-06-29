# Conflict of Interest Detection Workflow

## 1. Summary TL;DR

This workflow automatically detects potential conflicts of interest by comparing employee data with supplier records using scoring logic and AI-generated explanations. It runs weekly, identifies risky relationships, sends alerts for high-risk cases, and logs all findings in Google Sheets for audit and tracking.

### Quick Implementation Steps

1. Configure Schedule Trigger (weekly run)
2. Connect Google Sheets (Employees & Suppliers)
3. Run conflict detection logic (Code node)
4. Enable AI explanation (Groq model)
5. Set Slack alerts for high-risk cases
6. Store results in Google Sheets

---

## 2. What It Does

This workflow helps organizations identify potential conflicts of interest between employees and suppliers. It compares key attributes such as names, emails, phone numbers, and addresses to detect direct matches. It also evaluates indirect indicators like shared last names, city matches, and unusual transaction activity to uncover hidden relationships.

A scoring mechanism assigns a risk score to each employee-supplier pair. Based on this score, cases are categorized into risk levels such as High, Medium, or Low Review. Only cases above a defined threshold are considered for further review.

To support compliance teams, the workflow uses AI to generate clear, neutral explanations for each flagged case. High-risk cases trigger instant Slack alerts, while all identified cases are stored in Google Sheets for audit and tracking purposes.

---

## 3. Who’s It For

- Procurement teams
- Compliance and audit departments
- Finance and risk management teams
- Organizations handling vendor relationships
- Enterprises requiring transparency in supplier interactions

---

## 4. Requirements

To use this workflow, you need:

- n8n instance (self-hosted or cloud)
- Google Sheets account with:
  - Employee data sheet
  - Supplier data sheet
  - Conflict cases sheet
- Slack account with channel access
- Groq API credentials for AI model
- Proper OAuth credentials configured in n8n

---

## 5. How It Works & How To Set Up

### Step 1: Schedule Trigger

- Configure the **Start Weekly Conflict Check** node
- Set it to run weekly (Monday at 9 AM as per current setup)

### Step 2: Fetch Data

- **Fetch Employee Data** node retrieves employee records
- **Fetch Supplier Data** node retrieves supplier records
- Both use Google Sheets

### Step 3: Combine Data

- **Merge node** combines employee and supplier datasets
- Ensures both datasets are available for comparison

### Step 4: Conflict Detection Logic

- **Code node (Find Potential Conflict Matches)**:
  - Normalizes data (names, emails, phone numbers)
  - Compares employee and supplier attributes
  - Assigns scores based on:
    - Exact matches (name, email, phone, address)
    - Partial matches (last name, city)
    - Transaction behavior (activity & spend)
  - Outputs only cases with score ≥ 30

### Step 5: AI Explanation

- **AI Agent node** generates:
  - Summary
  - Reason for review
  - Recommended next step
- Uses Groq model

### Step 6: Prepare Data

- **Set node** structures final output:
  - Employee & supplier details
  - Risk score & level
  - AI explanation
  - Status

### Step 7: Risk Evaluation

- **IF node** checks:
  - If RiskScore ≥ 70 → High Risk
  - Else → Medium/Review cases

### Step 8: Actions

- High Risk:
  - Send Slack alert
  - Save in Google Sheets (High-Risk log)
- Medium Risk:
  - Save in Google Sheets (General log)

---

## 6. How To Customize Nodes

- **Code Node (Scoring Logic)**
  - Adjust scoring weights (e.g., email match = 40 → change as needed)
  - Modify risk thresholds (e.g., High Risk ≥ 80)

- **IF Node**
  - Change high-risk threshold from 70 to desired value

- **AI Node**
  - Customize prompt for more detailed or shorter explanations

- **Slack Node**
  - Modify message format or channel

- **Google Sheets**
  - Add/remove columns as per reporting needs

---

## 7. Add-ons

You can extend this workflow with:

- Email notifications for compliance teams
- Dashboard integration (Power BI / Tableau)
- Approval workflow for flagged cases
- Automatic case status updates (Resolved / Investigating)
- Historical trend analysis of conflicts

---

## 8. Use Case Examples

1. Detecting employees linked to supplier ownership
2. Identifying suspicious vendor relationships in procurement
3. Monitoring high-spend suppliers for conflicts
4. Supporting internal audit investigations
5. Ensuring compliance with corporate governance policies

> There can be many more use cases depending on business needs and data availability.

---

## 9. Troubleshooting Guide

| Issue                              | Possible Cause                       | Solution                                   |
| ---------------------------------- | ------------------------------------ | ------------------------------------------ |
| No data fetched from Google Sheets | Wrong Sheet ID or permissions issue  | Verify document ID and OAuth credentials   |
| Workflow not triggering            | Schedule not configured properly     | Check trigger timing and activate workflow |
| No conflicts detected              | Data mismatch or normalization issue | Verify input data format and fields        |
| AI node not responding             | Missing or invalid API key           | Reconfigure Groq credentials               |
| Slack message not sent             | Wrong channel ID or permissions      | Check Slack credentials and channel access |
| Data not saved in Sheets           | Column mismatch                      | Ensure column names match mapping          |

---


