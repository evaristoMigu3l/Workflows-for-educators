# 📋 Workflow Documentation Template

> Use this template when adding a new workflow to the repository.

---

## How to Use This Template

1. **Copy this file** to your new workflow folder
2. **Rename it** to `README.md`
3. **Fill in** all sections below
4. **Remove** this instruction block

---

# [Emoji] Workflow Name

> **One-line description of what this workflow does.**

---

## 📝 Purpose

Describe what problem this workflow solves:

- What manual task does it automate?
- Who is the target user?
- How much time/effort does it save?

---

## ⚙️ Setup Requirements

### Credentials Needed

| Service | Credential Type | What You Need |
|---|---|---|
| Service 1 | OAuth2 / API Key | Description |
| Service 2 | OAuth2 / API Key | Description |

### External Configuration

Describe any external setup needed (Google Sheets structure, database tables, etc.)

### Step-by-Step Setup

1. **Import the workflow** — Open n8n → Workflows → Import from File
2. **Configure credentials** — List each credential to set up
3. **Update configuration** — List nodes that need customization
4. **Test** — Run the workflow manually
5. **Activate** — Enable the workflow

---

## 🔄 Triggers & Actions

### Trigger

| Type | Schedule/Event | Details |
|---|---|---|
| Trigger Type | When it fires | Additional info |

### Workflow Flow

```
Trigger
    │
    ▼
Step 1 ──► Description
    │
    ▼
Step 2 ──► Description
    │
    ▼
Output ──► What happens at the end
```

---

## 🎨 Customization Tips

- **Tip 1** — How to customize X
- **Tip 2** — How to customize Y
- **Tip 3** — How to customize Z

---

## ⚠️ Important Notes

- Note 1
- Note 2
- Note 3

---

## 📊 Workflow Metadata

| Field | Value |
|---|---|
| **Category** | Category name |
| **Complexity** | Beginner / Intermediate / Advanced |
| **Nodes Used** | Number |
| **Estimated Runtime** | Duration |

---

> *Brief motivational or descriptive closing line.*
