# New Hire Onboarding Automation (n8n, no code)

An onboarding workflow I designed and built in **n8n**. HR fills in **one form** when an offer is accepted, and the workflow does the rest: it works out the key onboarding dates, sets the right equipment and system access, logs the hire in a Google Sheets tracker, and emails both the new hire and their hiring manager.

![Workflow canvas](workflow.png)

## Watch the demo

▶️ [Watch the New Hire Onboarding Automation demo](https://www.loom.com/share/18c7c58c6e8a45b7b0e3117945b2e6a2)

See one form update the tracker and send the onboarding emails.

▶️ Related project: [Watch the New Hire Q&A Agent demo](https://www.loom.com/share/e8f018894c5f4f278722317bf55b2582)

---

## The problem

In many People Operations teams, onboarding a new hire means the same manual hand-offs every time:

- working out IT setup, training and 30/60/90-day check-in dates by hand
- telling IT what equipment to prepare and which systems to give access to
- updating an onboarding tracker
- writing a welcome email to the new hire and a checklist email to the manager

These steps are repetitive, easy to forget and slow when several people start at once.

## What the workflow does

1. **HR submits one form** with the new hire's name, email, job title, department, manager, start date, work location and employment type.
2. **Key dates are calculated** from the start date:

   | Milestone | When |
   |---|---|
   | IT setup due | 5 days before the start date |
   | First day | start date |
   | Mandatory training due | 4 days after the start date |
   | 30-day check-in | start date + 30 days |
   | 60-day check-in | start date + 60 days |
   | 90-day review | start date + 90 days |

3. **Equipment is set by work location.** Remote hires get *"Ship laptop and equipment to home address"*. Office and hybrid hires get *"Set up desk, laptop and building access badge"*.
4. **System access is set by department.** Each department gets its own access list:

   | Department | System access |
   |---|---|
   | Engineering | Company email, Slack, HR portal, GitHub, Jira |
   | Human Resources | Company email, Slack, HR portal, Workday, ServiceNow |
   | Sales | Company email, Slack, HR portal, CRM, LinkedIn Sales Navigator |
   | Product | Company email, Slack, HR portal, Jira, Figma |
   | Finance | Company email, Slack, HR portal, ERP finance system, Expense tool |
   | IT | Company email, Slack, HR portal, Admin console, ServiceNow |
   | Any other department (fallback) | Company email, Slack, HR portal |

   The fallback path is a safety net: if a new department is added to the form before it gets its own rule, the hire still receives standard access.

5. **The hire is logged** as a new row in a Google Sheets onboarding tracker with the status *Onboarding initiated*.
6. **Two emails are sent:**
   - a **welcome email** to the new hire with their first day, location, manager and training deadline
   - an **onboarding plan email** to the hiring manager with a dated checklist: IT setup, accounts, first-day welcome, mandatory training (Health and Safety Awareness, Accessibility for Ontarians with Disabilities Act (AODA), Workplace Harassment Prevention) and the 30/60/90-day check-ins

## How it is built

| Part of the canvas | n8n nodes | What it does |
|---|---|---|
| 1. Form and key dates | n8n Form trigger, Edit Fields (Set) | Collects the hire's details and calculates six dates |
| 2. Remote or office equipment | If, Edit Fields (Set) x2 | Routes remote vs office hires and sets the equipment task |
| 3. Department access rules | Switch, Edit Fields (Set) x7 | Routes each hire by department and sets system access |
| 4. Tracker and emails | No Operation, Google Sheets, Gmail x2 | Joins all paths, logs the hire, sends both emails |

The workflow uses n8n's visual nodes. The date calculations are short n8n expressions (one-line formulas), for example:

```
{{ $json['Start Date'].toDateTime().plus({ days: 30 }).toFormat('MMM d, yyyy') }}
```

which reads as: *take the start date, add 30 days, and show it as a date like Feb 3, 2027.*

## Tools

- **n8n Cloud**: workflow automation
- **Google Sheets**: onboarding tracker
- **Gmail**: welcome and manager emails

## Files in this repository

| File | What it is |
|---|---|
| `new-hire-onboarding-automation.json` | The n8n workflow. Import it into n8n to see or reuse it. |
| `workflow.png` | Screenshot of the workflow canvas |
| `new-hire-tracker-template.csv` | Column headers for the Google Sheets tracker, with one sample row |

## How to use it

1. In n8n, create a new workflow, open the **⋯** menu and choose **Import JSON**. Select `new-hire-onboarding-automation.json`.
2. Create a Google Sheet with a tab named **New Hires**. Import `new-hire-tracker-template.csv` or copy its headers into row 1.
3. Open the **Log to Tracker**, **Send Welcome Email** and **Notify Hiring Manager** nodes and connect your own Google account.
4. In **Log to Tracker**, choose your sheet and the **New Hires** tab.
5. Click **Execute**, submit the form with a test hire, and check the sheet and your inbox.

The workflow file contains no passwords. Google connections are stored separately in n8n and have to be set up by each user.

## Testing

I tested every path with sample hires, including:

- an **office** hire in **Engineering** (office equipment, Engineering access)
- a **remote** hire in **Product** (remote equipment, Product access)
- a **remote** hire in **Finance** (remote equipment, Finance access)

While testing I found and fixed real issues, such as a hidden leading space in a dropdown option that sent hires down the fallback path, and a node that dropped earlier fields until *Include Other Input Fields* was turned on.

## What I would add next (version 2)

- **AI-written welcome emails**: an AI step that writes a personal welcome message based on the hire's role and team
- **New hire Q&A agent**: a chat agent that answers questions like *"When is my 30-day check-in?"* using the tracker and an onboarding FAQ
- **Calendar invites** for each check-in date
- **A Slack message to IT** when accounts need to be created
- **Reminder emails** to the manager a few days before each check-in

## About this project

I designed the onboarding process from my own experience in People Operations and HR across Canada, the US and India, and built every node myself in n8n. I used Claude as a guide while learning n8n.

**Swati Sabharwal**, HR / People Operations professional, Toronto
[LinkedIn: Swati Sabharwal](https://www.linkedin.com/in/swati-m-28aa1a97/)
