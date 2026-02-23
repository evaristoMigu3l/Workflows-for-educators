# 🎙️ Student Pronunciation Assessment System

> **Automated English pronunciation analysis and feedback generator using Google Gemini AI.**

---

## 📝 Purpose

This workflow solves the problem of **manually reviewing and grading dozens of student audio recordings**. It automatically:

- Provides a secure web form for students to submit their audio recordings
- Uses Google Gemini 2.5 Pro to analyze spoken English for accuracy, rhythm, and clarity
- Generates a beautifully formatted HTML report in A1-level Portuguese
- Emails the personalized feedback directly to the student within minutes
- Saves the assessment scores and analysis to a Notion database for the teacher's records

**Time saved:** Instantly grades pronunciation tasks, saving hours of manual listening and rubric grading per week.

---

## ⚙️ Setup Requirements

### Credentials Needed

| Service | Credential Type | What You Need |
|---|---|---|
| **Google Gemini** | API Key | Google AI Studio API key |
| **Gmail** | OAuth2 | Google Cloud project with Gmail API enabled |
| **Notion** | Internal Integration / OAuth2 | Notion account with access to your class database |
| **Google Sheets** *(Optional)* | OAuth2 | (Available in the workflow layout for secondary logging) |

### External Configuration

1. **Notion Database:** You need a Notion database named "Homeworks" or similar, with the following properties:
   - `Student name` (Title/Text)
   - `Date` (Date)
   - `Exercise Number` (Number/Text)
   - `score` (Number)
   - `languageDetected` (Text)
   - `pronunciationErrors` (Text)
   - `intonationRhythm` (Text)
   - `clarityFluency` (Text)
   - `overallAnalysis` (Text)

### Step-by-Step Setup

1. **Import the workflow** — Open n8n → Workflows → Import from File → Select `Student English Pronunciation Assessment and Feedback System.json`
2. **Configure Gemini credentials** — Add your Google Gemini(PaLM) API key
3. **Configure Gmail credentials** — Connect your Gmail account for sending the feedback emails
4. **Configure Notion credentials** — Connect your Notion integration or OAuth2 account
5. **Update the Notion Node** — Re-select your database and map the properties based on your setup
6. **Customize the Webhook Form** — You can update the form URL path or fields by editing the "Student Submission Form" node
7. **Test the Workflow** — Submit a sample audio file through the form to ensure everything connects
8. **Activate** — Toggle the workflow on and share the form link with your students

---

## 🔄 Triggers & Actions

### Trigger

| Type | Event | Details |
|---|---|---|
| 📝 **Form Trigger** | On Form Submission | Triggers when a student uploads their audio and submits the form |

### Workflow Flow

```
Student Submission Form (Collects Audio & Email)
    │
    ▼
Analyze Audio Pronunciation ──► Uses Gemini to extract a score, detect errors, and analyze fluency
    │
    ▼
Report Generator Agent ──► Formats the raw analysis into A1-level Portuguese HTML (using Gemini)
    │
    ├─► Send Email to Student ──► Sends the final HTML report via Gmail
    │
    └─► Create a database page ──► Logs all data into Notion
```

---

## 🎨 Customization Tips

- **Change Report Language** — Open the "Report Generator Agent" node and edit the prompt to generate the HTML report in Spanish, French, or English instead of Portuguese.
- **Adjust the Assessment Criteria** — Open the "Analyze Audio Pronunciation" node to tweak how strictly Gemini grades the student or what specific common errors to look for (e.g. emphasize "th" sounds).
- **Add Your School Logo** — Modify the prompt in the "Report Generator Agent" node to include an `<img>` tag pointing to your school's logo in the HTML string header.
- **Form URL** — Change the `path` parameter under Form Settings in the Trigger node to make a custom link (e.g. `your-n8n.com/form/english-speaking-test-1`).

---

## ⚠️ Important Notes

- **Audio Size Limits:** n8n form triggers and API nodes have memory and file size limits. Ensure students are submitting reasonably sized audio files (e.g. short 1-3 minute answers).
- **Gemini Audio Support:** This workflow specifically utilizes Gemini 2.5 Pro because of its robust native multimodel capability to process audio files (`.wav`, `.mp3`, etc.). Avoid switching to text-only models.
- **Gmail Limits:** If you are testing this with hundreds of students on the same day, ensure you don't hit Gmail's daily sending limits (500/day for free Gmail).

---

## 📊 Workflow Metadata

| Field | Value |
|---|---|
| **Workflow Name** | Student English Pronunciation Assessment and Feedback System |
| **Category** | Assessment & Grading |
| **Complexity** | Advanced |
| **Nodes Used** | 6 (Main path) |
| **Estimated Runtime** | ~10-20 seconds per submission |

---

> *Let AI handle the repetitive grading so you can focus on building meaningful connections with your students.*
