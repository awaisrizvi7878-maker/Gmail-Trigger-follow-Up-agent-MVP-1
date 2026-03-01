# Roofing Company Follow-Up Agent - n8n Workflow Architecture

## Overview

Production-ready n8n workflow that automatically follows up with roofing leads who received a quote but have not committed. Each lead runs an independent, parallel follow-up sequence with AI-powered reply classification.

---

## Connection Flow Diagram

```
[Gmail Trigger - New Lead Email]
        |
        v
[Set Configuration] <-- All delays, templates, manager email configured here
        |
        v
[Parse Lead Data] -- Extracts Name, Email, Address, Quote from email body
        |
        v
[Store Lead in Google Sheets] -- Creates lead record with status "Active"
        |
        v
[Wait - Follow-Up 1 Delay] -- Configurable (default: 2 days)
        |
        v
[Prepare Follow-Up 1] -- Fills template with lead variables
        |
        v
[Send Follow-Up Email 1] ---- ERROR? --> [Error Log] --> [Log to Sheet]
        | (success)
        v
[Update Sheet - Step 1 Sent]
        |
        v
[Wait Before Reply Check 1] -- Configurable (default: 4 days)
        |
        v
[Check Reply After FU1] -- Gmail search for replies from lead
        |
        v
[Has Reply? (After FU1)]
   |               |
 YES               NO
   v                v
[AI Classify]    [Prepare Follow-Up 2] ------+
   |                                         |
   v                                         |
[Is INTERESTED?]                             |
  |          |                               |
YES          NO                              |
  v           v                              |
[Notify    [Is NEGATIVE?]                    |
 Manager]    |         |                     |
  |        YES         NO                    |
  v          v          v                    |
[Update   [Update    [Continue to FU2] ------+
 Sheet     Sheet                             |
 STOP]     STOP]                             |
                                             |
+--------------------------------------------+
|
v (Same pattern repeats for Follow-Up 2, 3, Final)

[Send FU2] -> [Wait] -> [Check Reply] -> [AI Classify] -> Route
[Send FU3] -> [Wait] -> [Check Reply] -> [AI Classify] -> Route
[Send Final] -> [Update Sheet - Sequence Complete] (TERMINATE)
```

---

## Node-by-Node Breakdown

### 1. Gmail Trigger - New Lead Email
- **Type:** gmailTrigger
- **Purpose:** Polls Gmail every minute for new unread emails with structured lead data
- **Expected Input Format:**
```
Name: John Smith
Email: john@example.com
Address: 123 Main St, Springfield IL
Quote Provided: $8,500
```

### 2. Set Configuration (CENTRAL CONFIG NODE)
- **Type:** set
- **Purpose:** Single source of truth for ALL configurable values

| Variable | Default | Description |
|----------|---------|-------------|
| Followup_1_Delay_Days | 2 | Days before first follow-up |
| Followup_2_Delay_Days | 4 | Days before second follow-up |
| Followup_3_Delay_Days | 7 | Days before third follow-up |
| Final_Followup_Delay_Days | 10 | Days before final follow-up |
| Manager_Email_Address | manager@yourroofingcompany.com | Where interest alerts go |
| Company_Name | Your Roofing Company | Used in templates |
| Company_Phone | (555) 123-4567 | Used in templates |
| Followup_Email_1_Subject | Configurable | Subject line template |
| Followup_Email_1_Template | Configurable | Body template |
| Followup_Email_2_Subject | Configurable | Subject line template |
| Followup_Email_2_Template | Configurable | Body template |
| Followup_Email_3_Subject | Configurable | Subject line template |
| Followup_Email_3_Template | Configurable | Body template |
| Final_Email_Subject | Configurable | Subject line template |
| Final_Email_Template | Configurable | Body template |
| Manager_Notification_Subject | Configurable | Alert subject |
| Manager_Notification_Template | Configurable | Alert body |

### 3. Parse Lead Data
- **Type:** code (JavaScript)
- **Purpose:** Extracts structured fields from email body using regex
- **Outputs:** lead_id, name, email, address, quote_amount, status, created_at, thread_id
- **Validation:** Throws error if Name or Email cannot be extracted

### 4. Store Lead in Google Sheets
- **Type:** googleSheets (append)
- **Purpose:** Creates the lead record for tracking

### 5-8. Follow-Up Cycle (repeats 4 times)
Each cycle consists of:
1. **Wait Node** - Pauses execution for configured number of days
2. **Prepare Follow-Up** - Code node that fills template variables
3. **Send Follow-Up Email** - Gmail send with error output
4. **Update Sheet** - Records current step and timestamp
5. **Wait for Reply Window** - Pauses before checking for replies
6. **Check Reply** - Gmail search for replies from the lead
7. **Has Reply? (IF)** - Routes based on whether a reply exists
8. **AI Classify Reply** - OpenAI classification (INTERESTED/NEUTRAL/NEGATIVE)
9. **Route INTERESTED** - Sends manager notification, updates sheet, STOPS
10. **Route NEGATIVE** - Updates sheet, STOPS
11. **Route NEUTRAL** - Continues to next follow-up

### Error Handling Nodes
- **Error Log nodes** - Capture Gmail send failures per step
- **Central Error Logger** - Aggregates all errors
- **Log Error to Sheet** - Persists errors to ErrorLog sheet

---

## AI Classification Prompt

```
You are a customer reply classifier for a roofing company.
Classify the customer reply into EXACTLY one of the following categories:

INTERESTED - The customer wants to proceed, asks about next steps,
scheduling, shows buying intent, asks questions about the service,
wants to negotiate, or expresses any positive inclination.

NEUTRAL - The customer is delaying, says they need to think about it,
talk to someone, mentions timing issues, gives vague responses,
or neither commits nor declines.

NEGATIVE - The customer clearly declines, says they went with another
company, says they're not interested, asks to stop contacting them,
or gives any clear rejection.

Return ONLY one word: INTERESTED, NEUTRAL, or NEGATIVE. Nothing else.
```

Settings: Temperature = 0, Max Tokens = 10 (ensures deterministic single-word output)

---

## Variable Architecture

### Template Variables (available in all email templates)
| Variable | Source |
|----------|--------|
| {{name}} | Parsed from incoming lead email |
| {{email}} | Parsed from incoming lead email |
| {{address}} | Parsed from incoming lead email |
| {{quote_amount}} | Parsed from incoming lead email |
| {{company_name}} | Set Configuration node |
| {{company_phone}} | Set Configuration node |
| {{reply_text}} | Manager notification only - customer reply |

### Internal Tracking Variables
| Variable | Purpose |
|----------|---------|
| lead_id | Unique identifier (base64 of email + timestamp) |
| current_step | Tracks which follow-up was last sent (0-4) |
| status | Active / Stopped - Negative / Closed - Interested / Completed |
| thread_id | Gmail thread ID for reply matching |

---

## Google Sheets Database Schema

### Sheet: "Leads"
| Column | Type | Description |
|--------|------|-------------|
| lead_id | String | Unique identifier |
| name | String | Lead full name |
| email | String | Lead email address |
| address | String | Property address |
| quote_amount | String | Quote provided |
| status | String | Active / Stopped - Negative / Closed - Interested / Completed - No Response |
| current_step | Number | 0-4 (which follow-up was last sent) |
| last_email_sent | DateTime | Timestamp of last email sent |
| reply_classification | String | INTERESTED / NEUTRAL / NEGATIVE / empty |
| manager_notified | String | Yes / No |
| created_at | DateTime | When lead entered the system |
| thread_id | String | Gmail thread ID for reply matching |

### Sheet: "ErrorLog"
| Column | Type | Description |
|--------|------|-------------|
| error_type | String | gmail_send_failure / ai_classification_failure |
| step | String | Which follow-up step failed |
| lead_email | String | Affected lead email |
| timestamp | DateTime | When the error occurred |
| error_details | String | Full error JSON |

---

## How Multi-Lead Parallel Sequences Work

Each lead triggers a completely independent workflow execution. n8n execution model ensures:

1. **Lead A** enters today - starts its own sequence with its own Wait timers
2. **Lead B** enters tomorrow - starts a separate execution, independent of Lead A
3. **Lead C** enters same day as Lead A - also runs independently

The Wait nodes use n8n built-in execution persistence, meaning each execution is suspended and resumed independently. There is no shared state between lead sequences.

Key architectural decisions that enable this:
- Each execution carries its own lead data through the entire pipeline
- Google Sheets stores state per lead_id (unique per lead + timestamp)
- Gmail reply checks filter by the specific lead email address
- No global variables or shared counters

---

## Setup Instructions

### Prerequisites
1. n8n instance (self-hosted or cloud)
2. Gmail account with OAuth2 credentials configured
3. Google Sheets API credentials configured
4. OpenAI API key configured

### Step-by-Step Setup

1. **Import the workflow:** Go to n8n > Workflows > Import > paste the JSON from `roofing-followup-agent.json`

2. **Create Google Sheet:** Create a new Google Sheet with two tabs:
   - Leads - with columns: lead_id, name, email, address, quote_amount, status, current_step, last_email_sent, reply_classification, manager_notified, created_at, thread_id
   - ErrorLog - with columns: error_type, step, lead_email, timestamp, error_details

3. **Update Sheet ID:** Replace YOUR_GOOGLE_SHEET_ID in all Google Sheets nodes with your actual Sheet ID

4. **Configure Credentials:**
   - Gmail OAuth2: Replace GMAIL_CREDENTIAL_ID with your credential
   - Google Sheets OAuth2: Replace GOOGLE_SHEETS_CREDENTIAL_ID
   - OpenAI API: Replace OPENAI_CREDENTIAL_ID

5. **Customize Configuration:** Edit the Set Configuration node to:
   - Set your actual manager email address
   - Adjust follow-up delays (in days)
   - Customize email templates and subject lines
   - Set your company name and phone number

6. **Activate the workflow**

### Sending Lead Data
Forward or send an email to the connected Gmail account with this format:
```
Name: John Smith
Email: john@example.com
Address: 123 Main St, Springfield IL 62704
Quote Provided: $8,500
```

---

## Optimization Suggestions

1. **Rate Limiting:** For 50+ leads/week, add a 30-second delay between email sends to avoid Gmail rate limits
2. **Deduplication:** Add a check at Parse Lead Data to verify the email does not already exist in Leads sheet with status Active
3. **Business Hours:** Wrap send nodes in an IF condition that checks if current time is within business hours (8 AM - 6 PM)
4. **A/B Testing:** Duplicate template variables and add a random splitter node before the Prepare step

## Scaling Recommendations

1. **0-50 leads/week:** Current architecture is sufficient
2. **50-200 leads/week:** Move from Google Sheets to Airtable or Postgres for better query performance
3. **200+ leads/week:** Split into sub-workflows connected via Execute Workflow node
4. **Enterprise:** Add webhook-based trigger instead of Gmail polling for real-time intake from CRM systems
