# AI Lead Qualification System

An AI-powered lead qualification and management automation system built using **n8n, Google Gemini, Google Sheets, and Gmail**.

The system automatically evaluates incoming business leads, assigns priority levels and lead scores, generates AI-based recommendations, updates a Google Sheets database, and sends personalized email responses based on lead priority.

## Project Overview

Businesses receive enquiries from potential customers, but manually reviewing each lead and deciding which prospects need immediate attention can be time-consuming.

This project automates that process using AI and workflow automation.

It analyzes lead information, identifies potential business opportunities, categorizes leads based on priority, and automates follow-up communication.

## Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | AI-powered lead analysis |
| Google Sheets | Lead collection and database |
| Gmail | Automated email communication |
| JavaScript | JSON parsing and data processing |

## Workflow Architecture

Google Sheets Trigger  
↓  
Edit Fields  
↓  
Google Gemini (AI Lead Qualification)  
↓  
Code in JavaScript (Parse AI Response)  
↓  
IF Node (High Priority Check)  
↓  
Gmail (High Priority Email)  

If not High Priority:  
↓  
IF Node (Medium Priority Check)  
↓  
Gmail (Medium Priority Email)  

If not Medium Priority:  
↓  
Gmail (Low Priority Email)

The workflow also appends qualified lead information to a dedicated Google Sheets database.

## Key Features

- **Automated Lead Collection:** Captures incoming lead information from Google Sheets.
- **AI-Based Lead Qualification:** Uses Google Gemini to evaluate business requirements, budget, industry, and purchase intent.
- **Lead Scoring:** Assigns a numerical score to each lead.
- **Priority Classification:** Categorizes leads into High, Medium, and Low priority.
- **AI-Generated Insights:** Provides reasoning behind the assigned priority and recommends the next action.
- **Automated Email Communication:** Sends personalized emails through Gmail based on lead priority.
- **Lead Database Management:** Stores qualified lead information and AI-generated insights in Google Sheets.

## Lead Qualification Output

For each lead, the AI generates the following information:

| Field | Description |
|---|---|
| Lead Name | Name of the potential customer |
| Priority | High / Medium / Low |
| Lead Score | Numerical qualification score |
| Reason | Explanation for the qualification |
| Recommended Action | Suggested next step for the sales team |

### Sample AI Output

```json
{
  "lead_name": "Oliver Smith",
  "priority": "Medium",
  "lead_score": 68,
  "reason": "The lead has specific business requirements for AI automation but is currently exploring pricing and available solutions.",
  "recommended_action": "Send a service brochure and standardized pricing, then follow up to schedule a discovery call."
}
```

## Email Automation

The system uses Gmail to send different email responses based on the lead's priority.

- **High Priority:** Sends an immediate follow-up email encouraging a discovery call.
- **Medium Priority:** Sends relevant service information and pricing details.
- **Low Priority:** Sends a helpful introductory email with relevant resources.

## Google Sheets Integration

The project uses Google Sheets for two purposes:

1. Collecting incoming lead information.
2. Maintaining a separate database of qualified leads with AI-generated scores, priorities, reasoning, and recommended actions.

## How to Set Up

1. Create an n8n account.
2. Connect Google Sheets and configure the incoming lead trigger.
3. Connect Google Gemini and configure the AI qualification prompt.
4. Add a JavaScript Code node to parse the AI-generated JSON response.
5. Configure IF nodes to route leads based on priority.
6. Connect Gmail and configure the three email templates.
7. Configure Google Sheets to append qualified lead records.
8. Execute the workflow and test it using sample leads.

**Note:** Google Sheets, Gemini, and Gmail credentials must be configured separately in your n8n instance.

## Testing

The workflow was tested using multiple sample leads with different business requirements, budgets, industries, and implementation timelines.

Testing covered:

- High-priority lead identification.
- Medium-priority lead identification.
- Low-priority lead identification.
- AI-generated lead scores and recommendations.
- Priority-based email routing.
- Google Sheets database updates.
- Automated email delivery.

## Project Structure

```text
ai-lead-qualification-system/
│
├── README.md
├── workflow.json
│
└── screenshots/
    ├── workflow-overview.png
    ├── ai-qualification.png
    ├── high-priority-email.png
    ├── medium-priority-email.png
    ├── low-priority-email.png
    └── google-sheets-database.png
```

## Skills Demonstrated

- No-Code / Low-Code Automation
- n8n Workflow Development
- Generative AI Integration
- Prompt Engineering
- Google Gemini API Integration
- JavaScript and JSON Processing
- Conditional Workflow Logic
- Google Workspace Integration
- Business Process Automation

## Future Enhancements

- Integrate a CRM such as HubSpot or Salesforce.
- Add duplicate lead detection.
- Introduce automated follow-up reminders.
- Build a lead analytics dashboard.
- Improve lead scoring using historical conversion data.

---
## Project Screenshots

### Workflow Overview
![Workflow Overview](screenshots/workflow-overview.png)

### AI Lead Qualification
![AI Qualification](screenshots/ai-qualification.png)

### AI Scoring Rules
![AI Scoring Rules](screenshots/ai-scoring-rules.png)

### High Priority Email
![High Priority Email](screenshots/high-priority-email.png)

### Medium Priority Email
![Medium Priority Email](screenshots/medium-priority-email.png)

### Qualified Leads Dashboard
![Qualified Leads](screenshots/qualified-leads.png)

## Workflow Documentation

For a detailed explanation of every node, configuration, and workflow decision, see [Workflow Documentation](docs/workflow.md).
**Built as a practical AI automation project to demonstrate how generative AI and workflow automation can improve business lead management and sales operations.**
