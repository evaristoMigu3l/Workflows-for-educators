# 🎨 Customization Tips

> How to adapt workflows for your specific use case, school, or institution.

---

## General Customization Principles

### 1. Always Test Before Activating

After making any changes:
1. Click **"Test Workflow"** to run it manually
2. Inspect each node's output
3. Fix any errors before activating

### 2. Use n8n's Built-in Expression Editor

Most node fields support **expressions** that allow dynamic values:

```
{{ $json.fieldName }}          // Access data from previous node
{{ $now.format('yyyy-MM-dd') }} // Current date
{{ $env.MY_VARIABLE }}          // Environment variable
```

### 3. Add Error Handling

For production workflows, always add:
- **Error Trigger** node to catch failures
- **Email/Slack notification** for error alerts
- **Retry logic** for API calls that might fail

---

## Common Customizations

### Change Email Recipients

In any email-sending node (Gmail, SMTP):
1. Click the node
2. Find the **"To"** field
3. Replace with your email address
4. You can use expressions for dynamic recipients: `{{ $json.email }}`

### Change the Schedule

In **Schedule Trigger** nodes:
1. Click the trigger node
2. Adjust the **interval** settings:
   - **Every hour** — for time-sensitive automations
   - **Daily at specific time** — for routine tasks
   - **Weekly** — for summary/report workflows
   - **Cron expression** — for complex schedules (e.g., weekdays only)

Example cron for weekdays at 7 AM:
```
0 7 * * 1-5
```

### Change the AI Model

In **OpenAI Chat Model** nodes:
1. Click the model node
2. Change the **Model** dropdown
3. Consider the trade-offs:

| Change | Effect |
|---|---|
| Cheaper model | Lower cost, slightly lower quality |
| Expensive model | Higher cost, better quality |
| Lower temperature | More consistent, predictable output |
| Higher temperature | More creative, varied output |

### Modify AI Prompts

The AI prompt is the most impactful thing to customize:

1. Open the **AI Agent** node
2. Find the prompt text
3. Key areas to modify:
   - **Target audience** — Change age, level, location
   - **Output format** — Modify the lesson structure
   - **Cultural context** — Replace local references
   - **Language** — Change support language from Portuguese

### Add New Output Channels

After your main processing, you can add parallel outputs:

```
Main Processing
    │
    ├──► Gmail (email)
    ├──► Google Drive (save file)
    ├──► Slack (team notification)
    ├──► Telegram (instant alert)
    └──► Notion (database entry)
```

---

## Adapting for Different Countries/Regions

### What to Change

| Element | Example Change |
|---|---|
| **Timezone** | `Africa/Luanda` → `America/New_York` |
| **Language** | Portuguese → Spanish, French, etc. |
| **Cultural references** | Luanda markets → your local context |
| **Currency** | Kwanza → Dollar, Euro, etc. |
| **School system** | Adapt grade levels and terminology |

### In the AI Prompt

Replace location-specific references:
```
❌ "Candongueiro, Zungueiras, Roque Santeiro"
✅ "Your local transportation, markets, landmarks"
```

---

## Scaling Workflows

### For Individual Teachers

- Single Google Sheet per subject
- One email recipient
- Basic scheduling

### For Departments

- Shared Google Sheet with multiple subjects
- Multiple email recipients (CC/BCC)
- Different schedules per subject

### For Institutions

- Central database instead of Google Sheets
- Role-based access to workflows
- Webhook triggers from LMS platforms
- Multiple workflow instances per department

---

## Performance Tips

| Tip | Why |
|---|---|
| Keep workflows simple | Fewer nodes = faster execution |
| Use caching where possible | Reduce API calls |
| Batch operations | Process multiple items at once |
| Set reasonable schedules | Don't over-trigger workflows |
| Monitor execution history | Identify bottlenecks early |

---

## Advanced Customizations

### Environment Variables

Store sensitive data as environment variables instead of hardcoding:

```bash
# In your n8n environment
export TEACHER_EMAIL=teacher@school.com
export OPENAI_MODEL=gpt-4o-mini
```

Then reference in n8n:
```
{{ $env.TEACHER_EMAIL }}
```

### Webhook Triggers

Replace schedule triggers with webhooks for on-demand execution:

1. Add a **Webhook** node as the trigger
2. Set a custom URL path
3. Call the webhook URL from your app, LMS, or form

### Sub-Workflows

Break complex automations into reusable sub-workflows:

1. Create small, focused workflows
2. Use the **Execute Workflow** node to call them
3. Pass data between workflows

---

## Next Steps

- 🚀 [n8n Setup Guide](./setup-guide.md)
- 🔑 [Credentials Guide](./credentials-guide.md)
- 💡 [Browse Workflow Categories](../categories/)

---

> *Need a specific customization? Open an issue and describe your use case!*
