# Workflow Documentation – AI Lead Qualification System

## 1. Overview

The AI Lead Qualification System is an automated workflow built using n8n, Google Sheets, Google Gemini, and Gmail.

It captures incoming business leads, evaluates them using AI, assigns a priority level, stores the qualification results, and sends a personalized email based on the lead's priority.

## 2. Workflow Architecture

```text
Google Sheets Trigger
        |
        v
Edit Fields
        |
        v
Google Gemini – Lead Analysis
        |
        v
JavaScript – Parse AI Response
        |
        v
Google Sheets – Save Qualified Lead
        |
        v
IF – Is Priority High?
        |
   +----+----+
   |         |
  Yes        No
   |         |
   v         v
High Email   IF – Is Priority Medium?
                 |
            +----+----+
            |         |
           Yes        No
            |         |
            v         v
       Medium Email  Low Email
```

## 3. Node-by-Node Explanation

### Node 1: Google Sheets Trigger

**Purpose:** Detect new lead submissions.

- Monitors the `Form responses 1` worksheet.
- Checks for newly added rows.
- Polling interval: Every minute.
- Starts the workflow when a new lead is detected.

### Node 2: Edit Fields

**Purpose:** Clean and standardize incoming lead information.

The node maps the original spreadsheet columns into consistent field names.

| Input field | Standardized field |
|---|---|
| Full Name | full_name |
| Email Address | email |
| Phone Number | phone |
| Company Name | company_name |
| Company Website | company_website |
| Industry | industry |
| Service Interested In | service |
| Budget | budget |
| Requirements | requirements |

This makes the information easier to process in subsequent nodes.

### Node 3: Google Gemini – Message a Model

**Purpose:** Analyze and qualify each lead using AI.

Gemini evaluates the lead using:

- Budget
- Business requirements
- Urgency
- Service fit
- Purchase intent

It returns a structured JSON response containing:

- `lead_name`
- `priority`
- `lead_score`
- `reason`
- `recommended_action`

#### Lead Priority Rules

| Priority | Score | Qualification |
|---|---:|---|
| High | 75–100 | Strong purchase intent, clear requirements, defined timeline, and reasonable budget or business opportunity |
| Medium | 40–74 | Genuine interest, with some requirements defined or budget/timeline needing clarification |
| Low | 0–39 | Vague requirements, no clear purchase intent, or no defined timeline or budget |

Additional classification rules prevent a lead from being marked High based on budget or industry alone.

### Node 4: Code in JavaScript

**Purpose:** Parse Gemini's JSON response and combine it with the original lead information.

The JavaScript node:

1. Retrieves the original lead data.
2. Extracts the AI response.
3. Parses the JSON.
4. Combines the original lead fields with the AI-generated qualification results.

This creates one structured record for the next steps.

### Node 5: Append Row in Sheet

**Purpose:** Store the qualification results.

The workflow appends the processed lead to the `Qualified Leads` worksheet.

Stored information includes:

- Contact details
- Company information
- Service and budget
- Requirements
- Priority
- Lead score
- AI reason
- Recommended action

### Node 6: IF – High Priority Check

**Purpose:** Identify high-priority leads.

Checks whether the AI-generated priority equals `High`.

- True: Sends the lead to the High Priority Gmail node.
- False: Passes the lead to the next IF node.

### Node 7: IF – Medium Priority Check

**Purpose:** Identify medium-priority leads.

Checks whether the priority equals `Medium`.

- True: Sends the lead to the Medium Priority Gmail node.
- False: Sends the lead to the Low Priority Gmail node.

### Node 8: Gmail – High Priority Email

**Purpose:** Send a high-priority lead notification.

The email includes the lead's details, score, AI analysis, and recommended next action.

### Node 9: Gmail – Medium Priority Email

**Purpose:** Send a personalized follow-up email.

The email acknowledges the lead's interest, summarizes their requirements, and invites them to schedule a discovery call.

### Node 10: Gmail – Low Priority Email

**Purpose:** Send a general introductory email.

The email provides an overview of available services and encourages the lead to get in touch when ready.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Sheets | Lead collection and storage |
| Google Gemini | AI-powered lead analysis |
| JavaScript | JSON parsing and data transformation |
| Gmail | Automated email communication |

## 5. Workflow Outcome

The completed workflow automates the lead qualification process:

1. Detects new lead submissions.
2. Standardizes lead information.
3. Uses AI to evaluate each lead.
4. Assigns a priority and score.
5. Stores the results in Google Sheets.
6. Sends an email based on the assigned priority.

## 6. Potential Improvements

- Add duplicate lead detection.
- Add error handling for failed AI responses.
- Add retry logic for failed email delivery.
- Introduce a unique lead ID.
- Add a dashboard to monitor lead conversion and qualification trends.
- Connect the workflow to a CRM platform.
