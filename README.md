# -AI_Meeting_Preparation-_Assistant-
# AI Meeting Preparation Assistant (n8n + Groq + Gmail + Telegram)

## Overview

This workflow automatically prepares meeting briefs for upcoming calendar events and delivers them directly to Telegram.

The assistant:

- Monitors upcoming meetings in Google Calendar
- Extracts attendee information from event descriptions
- Retrieves recent email communication from Gmail
- Generates attendee research and conversation starters using Groq
- Builds a concise meeting preparation brief
- Sends the briefing directly to Telegram

---

# Architecture

```text
Schedule Trigger
        ↓
Google Calendar
        ↓
Extract Attendee Information
        ↓
Attendees To List

        ├──────────── Email Intelligence ────────────┐
        │                                            │
        ▼                                            │
Set Route Email                                      │
        ↓                                            │
Get Last Correspondence                              │
        ↓                                            │
Has Emails?                                          │
        ├── FALSE → Return Email Error               │
        │                                            │
        └── TRUE                                     │
                ↓                                   │
        Get Message Contents                         │
                ↓                                   │
        Simplify Emails                              │
                ↓                                   │
        Email Recap Agent (Groq)                     │
                ↓                                   │
        Return Email Success                         │
                                                    ▼
                                            Merge Results
                                                    ▲
                                                    │
        ┌────────── Attendee Research ──────────────┘
        │
        ▼
Set Route Linkedin
        ↓
Attendee Enrichment Agent (Groq)
        ↓
Return LinkedIn Success

                ↓
        Merge Attendee Data
                ↓
        Aggregate Attendees
                ↓
        Meeting Brief Agent (Groq)
                ↓
        Telegram Bot
```

---

# Features

## Calendar Monitoring

Uses Google Calendar to identify upcoming meetings.

The workflow checks:

- Meeting title
- Meeting description
- Start time
- Attendees
- Meeting links

---

## Automatic Attendee Extraction

The workflow extracts:

```json
{
  "name": "",
  "email": "",
  "linkedin_url": ""
}
```

from meeting descriptions and attendee information.

---

## Gmail Intelligence

For each attendee:

1. Searches Gmail for previous communication
2. Retrieves the latest conversation
3. Summarizes:
   - discussion points
   - commitments
   - decisions
   - action items

Example:

```text
Client requested implementation timeline.

Need follow-up next Tuesday.

Proposal document was shared.
```

---

## AI Attendee Research

Instead of LinkedIn scraping and cookie-based automation, attendee intelligence is generated using Groq.

Generated insights include:

### Attendee Profile

```text
Background
Industry
Likely interests
Responsibilities
```

### Conversation Starters

```text
Relevant icebreakers
Industry topics
Experience-related questions
```

### Discovery Questions

```text
Business challenges
Current goals
Growth priorities
Decision-making process
```

### Meeting Objectives

```text
Potential outcomes
Topics to cover
Useful next steps
```

---

## Final Meeting Brief

The Meeting Brief Agent combines:

### Meeting Context

```text
Meeting title
Date
Time
Meeting link
```

### Email Intelligence

```text
Previous conversations
Open actions
Important reminders
```

### Attendee Intelligence

```text
Profile summary
Conversation starters
Questions to ask
Objectives
```

Output example:

```text
📅 Meeting Brief

Who:
Archana Kirloskar

Email Recap:
Last interaction was a Google Meet invitation.

Conversation Starters:
• What projects are currently most exciting?
• What challenges are you facing?

Questions:
• Current priorities?
• Growth objectives?

Meeting Objective:
Understand requirements and define next steps.
```

---

# Integrations

## Google Calendar

Used for:

- Upcoming meetings
- Event metadata
- Meeting links

---

## Gmail

Used for:

- Searching previous correspondence
- Retrieving email threads
- AI-generated summaries

---

## Groq

Model used:

```text
openai/gpt-oss-20b
```

Used for:

- Email summarization
- Attendee research
- Meeting brief generation

---

## Telegram

Used for:

- Delivering final meeting brief
- Mobile-friendly notifications
- Real-time meeting preparation

---

# Why This Version

The original workflow relied on:

```text
LinkedIn
↓
Cookies
↓
Apify Scraping
↓
HTML Parsing
```

This implementation replaces that process with:

```text
Meeting Context
↓
Groq Research Agent
↓
Attendee Intelligence
```

Benefits:

✅ Simpler architecture

✅ No LinkedIn cookies

✅ No scraping maintenance

✅ Lower operational cost

✅ More reliable execution

✅ Faster processing

---

# Setup Requirements

## Credentials

Configure:

### Google Calendar OAuth

Required for:

```text
Check For Upcoming Meetings
```

### Gmail OAuth

Required for:

```text
Get Last Correspondence
Get Message Contents
```

### Groq API

Required for:

```text
Email Recap Agent
Attendee Enrichment Agent
Meeting Brief Agent
```

### Telegram Bot

Required for:

```text
Telegram Notification Node
```

---

# Telegram Bot Setup

1. Create bot using BotFather
2. Retrieve Bot Token
3. Obtain Chat ID
4. Configure Telegram credentials in n8n
5. Use:

```javascript
{{ $json.text }}
```

as Telegram message content

---

# Future Improvements

- CRM integration
- Company website research
- News enrichment
- Multi-attendee prioritization
- Meeting scoring
- Follow-up email drafting
- Meeting notes generation

---

# Result

A fully automated AI Meeting Assistant that:

- Finds upcoming meetings
- Reviews past communication
- Generates attendee insights
- Creates actionable meeting briefings
- Delivers them directly to Telegram before the meeting
