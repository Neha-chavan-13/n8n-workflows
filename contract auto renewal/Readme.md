# Contract Auto-Renewal Intelligence Workflow using n8n, Google Sheets, Groq AI & Slack

## Summary TL;DR

This workflow automatically reviews supplier contracts stored in Google Sheets, calculates renewal risk based on contract conditions, generates AI-powered renewal recommendations using Groq AI, alerts the procurement team through Slack, and logs all review activities for audit purposes. It helps procurement teams identify contracts that may auto-renew soon and require attention before renewal deadlines are missed.

### Quick Implementation Steps

1. Import the workflow into n8n.
2. Connect Google Sheets credentials.
3. Connect Groq AI credentials.
4. Connect Slack credentials.
5. Update the Google Sheet IDs and Slack channel.
6. Add your contract data to the source spreadsheet.
7. Activate the workflow.
8. The workflow will run daily at 9:00 AM and automatically notify the procurement team when Medium or High-risk contracts are detected.

---

# What It Does

Managing supplier contracts manually can become difficult when organizations handle multiple agreements with different renewal dates, notice periods, supplier ratings, and usage levels. Missing a renewal deadline can result in unwanted auto-renewals and unnecessary costs.

This workflow automates contract monitoring by retrieving contract information from Google Sheets and calculating renewal risk based on predefined business rules. It evaluates factors such as auto-renewal clauses, remaining contract duration, supplier ratings, and usage levels.

When a contract is classified as Medium or High risk, the workflow uses AI to generate a short procurement recommendation. The procurement team receives a Slack notification containing the contract details and recommendation. All alert activities are then recorded in Google Sheets for future tracking and auditing.

---

# Who's It For

This workflow is ideal for:

- Procurement teams
- Vendor management teams
- Contract administrators
- Supply chain managers
- Operations teams
- Small and medium businesses managing supplier contracts
- Organizations that maintain contract records in Google Sheets

---

# Requirements to Use This Workflow

Before using this workflow, ensure the following requirements are available:

## n8n Environment

- Self-hosted n8n instance or n8n Cloud account

## Google Sheets

A Google Sheet containing contract information with columns similar to:

| Column Name       |
| ----------------- |
| ContractID        |
| SupplierName      |
| ContractEndDate   |
| AutoRenewalClause |
| NoticePeriodDays  |
| UsageLevel        |
| SupplierRating    |

## Google Sheets Credentials

- Google Sheets OAuth2 credentials configured in n8n

## Groq AI Credentials

- Active Groq API account
- Connected Groq credential in n8n

## Slack Credentials

- Slack workspace access
- Slack API credentials configured in n8n
- Existing channel for procurement alerts

---

# How It Works & How To Set Up

## Step 1: Import the Workflow

1. Open n8n.
2. Select **Import Workflow**.
3. Upload the workflow JSON file.
4. Save the workflow.

---

## Step 2: Configure Google Sheets Source

Open the **Fetch Contracts** node.

Configure:

- Google Sheets credential
- Spreadsheet ID
- Sheet containing contract data

Ensure the sheet includes:

- ContractID
- SupplierName
- ContractEndDate
- AutoRenewalClause
- NoticePeriodDays
- UsageLevel
- SupplierRating

---

## Step 3: Configure Schedule Trigger

Open **Start Contract Review**.

Current configuration:

- Runs daily
- Trigger time: 9:00 AM

Modify the schedule if required.

---

## Step 4: Review Contract Data Preparation

The **Prepare Contract Data** node standardizes incoming fields and prepares them for processing.

Mapped fields:

- contractId
- SupplierName
- ContractEndDate
- AutoRenewalClause
- NoticePeriodDays
- UsageLevel
- SupplierRating

No additional setup is normally required.

---

## Step 5: Configure Risk Assessment Logic

The **Calculate Renewal Risk** code node calculates:

- Remaining days until contract expiration
- Auto-renewal status
- Supplier performance indicators
- Overall renewal risk level

Current Risk Rules:

### High Risk

When all conditions are true:

- Auto-renewal clause = Yes
- Remaining days <= Notice period
- Supplier rating < 3
- Usage level = Low

### Medium Risk

When:

- Auto-renewal clause = Yes
- Remaining days <= Notice period

### Low Risk

All other contracts

---

## Step 6: Configure Procurement Review Filter

The **Requires Procurement Review?** IF node only forwards:

- Medium Risk contracts
- High Risk contracts

Low Risk contracts are ignored.

---

## Step 7: Configure AI Recommendation Generation

Open **Generate Renewal Recommendation**.

The AI agent receives:

- Contract ID
- Supplier Name
- Contract End Date
- Auto-renewal status
- Notice period
- Usage level
- Supplier rating
- Days remaining
- Risk level

Expected AI output:

```text
Decision:
Reason:
Risk:
Recommended Action:
```

---

## Step 8: Configure Groq AI Model

Open **Chat Model**.

Current model:

```text
openai/gpt-oss-safeguard-20b
```

Replace with another Groq-supported model if preferred.

---

## Step 9: Configure Slack Alerts

Open **Notify Procurement Team**.

Configure:

- Slack credential
- Target channel

The alert contains:

- Contract ID
- Supplier name
- Contract end date
- Risk level
- Remaining days
- AI recommendation

---

## Step 10: Configure Alert Logging

Open **Log Review Activity**.

Specify:

- Spreadsheet ID
- Alert log sheet

Logged fields:

- ContractID
- SupplierName
- RiskLevel
- DaysToEnd
- AlertDate
- Action

---

## Step 11: Activate Workflow

After testing:

1. Save workflow.
2. Enable workflow.
3. Monitor executions.

The workflow will begin automatic daily contract reviews.

---

# How To Customize Nodes

## Schedule Trigger

Customize:

- Hour
- Frequency
- Business days only scheduling

---

## Calculate Renewal Risk

Adjust risk criteria:

- Supplier rating thresholds
- Notice period rules
- Usage level conditions

Example:

```javascript
supplierRating < 4;
```

instead of

```javascript
supplierRating < 3;
```

---

## Procurement Review Filter

Add additional risk categories:

- Critical
- Escalated
- Strategic

---

## AI Recommendation Node

Enhance prompts with:

- Contract value
- Spend history
- Supplier performance metrics
- Renewal budget information

---

## Slack Notification

Customize message format:

- Add emojis
- Mention procurement managers
- Include direct links to contracts

---

## Alert Logging

Store additional information:

- AI recommendation
- Contract value
- Reviewer name
- Approval status

---

# Add-ons

The workflow can be extended with:

## Email Notifications

Send alerts via Gmail or Outlook in addition to Slack.

---

## Approval Workflow

Add manager approval before renewal decisions.

---

## Microsoft Teams Integration

Replace or supplement Slack notifications.

---

## Contract Dashboard

Build Power BI or Looker Studio dashboards using logged contract data.

---

## Escalation Workflow

Escalate unresolved High-risk contracts after a defined period.

---

## Multi-Level Risk Scoring

Introduce:

- Low
- Medium
- High
- Critical

risk classifications.

---

# Use Case Examples

## 1. Prevent Unwanted Auto-Renewals

Identify contracts approaching expiration before notice periods are missed.

---

## 2. Vendor Performance Review

Highlight contracts involving low-rated suppliers for procurement review.

---

## 3. Contract Optimization

Detect contracts with low usage and unnecessary renewal costs.

---

## 4. Procurement Team Alerting

Automatically notify responsible teams about contracts requiring attention.

---

## 5. Audit and Compliance Tracking

Maintain a complete record of contract review activities and alerts.

---

Additional use cases can be built by extending the workflow with custom business rules, approval chains, reporting systems, and procurement platforms.

---

# Troubleshooting Guide

| Issue                                      | Possible Cause                        | Solution                                       |
| ------------------------------------------ | ------------------------------------- | ---------------------------------------------- |
| No contracts retrieved                     | Incorrect spreadsheet configuration   | Verify Spreadsheet ID and Sheet Name           |
| Workflow does not start                    | Trigger disabled                      | Enable workflow and verify schedule            |
| Risk level not calculated                  | Missing contract fields               | Ensure required columns exist in Google Sheets |
| AI recommendation missing                  | Groq credential issue                 | Reconnect Groq API credentials                 |
| Slack alert not delivered                  | Invalid Slack channel or credentials  | Verify Slack credential and channel selection  |
| Alert log not updated                      | Incorrect logging sheet configuration | Verify destination spreadsheet and sheet       |
| Incorrect days remaining                   | Invalid contract date format          | Use valid date values in ContractEndDate       |
| Medium or High-risk contracts not detected | Risk conditions not satisfied         | Review risk calculation logic and source data  |
| Workflow execution fails                   | Missing credentials                   | Reconnect all required integrations            |
| AI output format inconsistent              | Prompt modification                   | Restore expected AI prompt structure           |

---


