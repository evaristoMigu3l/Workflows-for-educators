# 🤖 Lesson Planner Agent

> **AI-powered automated lesson plan generator for ESL teachers in Angola**

---

## 📝 Purpose

This workflow solves the problem of **spending hours creating daily lesson plans** from scratch. It automatically:

- Reads topics from a Google Sheets curriculum tracker
- Uses AI (OpenAI GPT) to generate complete, classroom-ready lesson plans
- Contextualizes content for **A1-level ESL learners in Luanda, Angola**
- Remembers previously taught topics to avoid repetition
- Emails the finished lesson plan directly to the teacher
- Marks the topic as completed in the spreadsheet

**Time saved:** ~45-60 minutes per lesson plan, every single day.

---

## ⚙️ Setup Requirements

### Credentials Needed

| Service | Credential Type | What You Need |
|---|---|---|
| **Google Sheets** | OAuth2 | Google Cloud project with Sheets API enabled |
| **OpenAI** | API Key | OpenAI API key with GPT access |
| **Gmail** | OAuth2 | Google Cloud project with Gmail API enabled |
| **PostgreSQL** | Connection String | PostgreSQL database for chat memory |

### Google Sheets Structure

Create a Google Spreadsheet with the following columns:

| Column | Type | Description |
|---|---|---|
| `Topics` | Text | The lesson topic (e.g., "Greetings and Introductions") |
| `Wentover` | Boolean | `FALSE` = not yet taught, `TRUE` = completed |

### PostgreSQL Setup

You need a PostgreSQL database to store conversation memory. This allows the AI agent to remember what topics have been covered and build progressive lesson plans.

### Step-by-Step Setup

1. **Import the workflow** — Open n8n → Workflows → Import from File → Select `Lesson Planner agent.json`
2. **Configure Google Sheets credential** — Connect your Google account with Sheets API access
3. **Configure Gmail credential** — Connect your Gmail account for sending lesson plans
4. **Configure OpenAI credential** — Add your OpenAI API key
5. **Configure PostgreSQL credential** — Add your database connection details
6. **Update the Google Sheet ID** — Replace the document ID in the "Get row(s) in sheet" and "Update row in sheet" nodes with your own spreadsheet ID
7. **Update the recipient email** — Change the email address in the "Send a message" node to your own
8. **Populate your spreadsheet** — Add your curriculum topics to the `Topics` column, set `Wentover` to `FALSE`
9. **Activate the workflow** — Toggle it on and let automation handle the rest

---

## 🔄 Triggers & Actions

### Trigger

| Type | Schedule | Details |
|---|---|---|
| ⏰ **Schedule Trigger** | Daily at 7:00 AM | Runs automatically every morning |

### Workflow Flow

```
Schedule Trigger (7 AM daily)
    │
    ▼
Get row(s) in sheet ──► Read all topics from Google Sheets
    │
    ▼
Code in JavaScript ──► Find the FIRST topic where Wentover = FALSE
    │
    ▼
AI Agent ──► Generate a complete lesson plan using:
    │         ├── OpenAI Chat Model (GPT)
    │         └── Postgres Chat Memory (remembers past topics)
    │
    ├──► Update row in sheet ──► Mark topic as Wentover = TRUE
    │
    └──► Send a message ──► Email the lesson plan via Gmail
```

### What the AI Generates

Each lesson plan includes:

1. **Lesson Title** — Clear, descriptive title
2. **Objective** — Measurable learning outcome
3. **Warm-up** — Interactive activity using Luanda-based context
4. **Vocabulary Section** — Table with words, Portuguese meanings, local examples
5. **Grammar Focus** — Simple English + Portuguese support + common mistakes
6. **Pronunciation Focus** — Difficult sounds, mouth guidance, drills
7. **Controlled Practice** — Fill-in-the-blanks, matching, transformation exercises
8. **Communicative Practice** — Role-plays and pair discussions (Luanda scenarios)
9. **Cultural Humor** — Classroom-safe funny sentences
10. **Quick Assessment** — 5 short questions
11. **Homework** — Based on real Luanda daily life
12. **Teacher Notes** — Simplification tips, extension activities, lesson connections

---

## 🎨 Customization Tips

### Change the Target Audience

Edit the AI Agent's prompt to modify:
- **Location** — Replace "Luanda, Angola" with your city
- **Level** — Change from A1 to A2, B1, etc.
- **Native language** — Replace Portuguese with your students' L1
- **Cultural context** — Replace Luanda-specific references with your local context

### Change the Schedule

Modify the **Schedule Trigger** node to run at a different time or frequency:
- Weekdays only
- Multiple times per day
- Weekly instead of daily

### Change the AI Model

In the **OpenAI Chat Model** node, you can switch to:
- `gpt-4o` for higher quality output
- `gpt-4o-mini` for faster, cheaper generation
- Any other compatible model

### Add More Delivery Channels

After the AI Agent, you can add nodes to:
- Send to **Slack** or **Telegram**
- Save to **Google Drive** as a PDF
- Post to a **Notion** database
- Push to **Google Classroom**

### Modify the Lesson Structure

Edit the prompt inside the **AI Agent** node to add or remove sections. For example:
- Add a "Digital Resources" section with links
- Add a "Student Handout" section
- Remove the humor section for more formal contexts

---

## ⚠️ Important Notes

- The workflow requires an active internet connection for all API calls
- OpenAI API usage incurs costs — monitor your usage dashboard
- The PostgreSQL memory grows over time — consider periodic cleanup
- Gmail has daily sending limits (500/day for regular, 2000/day for Workspace)

---

## 📊 Workflow Metadata

| Field | Value |
|---|---|
| **Workflow ID** | `RG8F3eNE4PZHezLL` |
| **n8n Version** | Compatible with v1.x+ |
| **Category** | AI & Intelligent Automation |
| **Complexity** | Intermediate |
| **Nodes Used** | 7 |
| **Estimated Runtime** | ~30-60 seconds per execution |

---

> *Automate the planning. Focus on the teaching.* 🎓
