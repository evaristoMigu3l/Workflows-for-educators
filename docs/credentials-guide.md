# 🔑 Credentials Configuration Guide

> How to set up API credentials for each service used in the workflows.

---

## Overview

Most workflows connect to external services that require authentication. This guide walks you through setting up each credential type used across this repository.

> **Security Tip:** Never share your API keys or credentials publicly. If you accidentally commit credentials to a repository, revoke and regenerate them immediately.

---

## Google Sheets

**Used in:** Lesson Planner Agent, Data Processing workflows

### Steps

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project (or select an existing one)
3. Enable the **Google Sheets API**:
   - Navigate to **APIs & Services → Library**
   - Search for "Google Sheets API" → Click **Enable**
4. Create **OAuth2 credentials**:
   - Go to **APIs & Services → Credentials**
   - Click **Create Credentials → OAuth Client ID**
   - Application type: **Web application**
   - Add redirect URI: `https://your-n8n-url/rest/oauth2-credential/callback`
5. Copy the **Client ID** and **Client Secret**
6. In n8n: **Settings → Credentials → Add Credential → Google Sheets OAuth2 API**
7. Paste the Client ID and Client Secret
8. Click **Connect** and authorize with your Google account

---

## Gmail

**Used in:** Lesson Planner Agent, Communication workflows

### Steps

1. Use the same Google Cloud project from above
2. Enable the **Gmail API**:
   - Navigate to **APIs & Services → Library**
   - Search for "Gmail API" → Click **Enable**
3. Use the same OAuth2 credentials (or create new ones)
4. In n8n: **Settings → Credentials → Add Credential → Gmail OAuth2 API**
5. Paste the Client ID and Client Secret
6. Click **Connect** and authorize with your Google account
7. Grant permission to send emails on your behalf

### Important Notes

- Gmail has **daily sending limits**:
  - Free Gmail: 500 emails/day
  - Google Workspace: 2,000 emails/day
- For high-volume sending, consider using a dedicated email service

---

## OpenAI

**Used in:** Lesson Planner Agent, AI-powered workflows

### Steps

1. Go to [platform.openai.com](https://platform.openai.com/)
2. Sign in or create an account
3. Navigate to **API Keys** (Settings → API Keys)
4. Click **Create new secret key**
5. Copy the key immediately (it won't be shown again)
6. In n8n: **Settings → Credentials → Add Credential → OpenAI API**
7. Paste your API key

### Cost Management

| Model | Speed | Quality | Cost |
|---|---|---|---|
| gpt-4o-mini | ⚡ Fast | Good | $ Low |
| gpt-4o | Medium | Excellent | $$ Medium |
| gpt-4 | Slow | Excellent | $$$ High |

> **Tip:** Start with `gpt-4o-mini` for testing, then upgrade to `gpt-4o` for production quality.

### Set Usage Limits

1. Go to [platform.openai.com/usage](https://platform.openai.com/usage)
2. Set a **monthly budget limit** to avoid unexpected charges
3. Monitor usage regularly

---

## PostgreSQL

**Used in:** Lesson Planner Agent (Chat Memory)

### Option A: Local PostgreSQL

```bash
# Install PostgreSQL (Ubuntu/Debian)
sudo apt update && sudo apt install postgresql postgresql-contrib

# Start the service
sudo systemctl start postgresql

# Create a database for n8n
sudo -u postgres psql -c "CREATE DATABASE n8n_memory;"
sudo -u postgres psql -c "CREATE USER n8n_user WITH PASSWORD 'your_password';"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE n8n_memory TO n8n_user;"
```

### Option B: Docker PostgreSQL

```bash
docker run -d \
  --name n8n-postgres \
  -e POSTGRES_DB=n8n_memory \
  -e POSTGRES_USER=n8n_user \
  -e POSTGRES_PASSWORD=your_password \
  -p 5432:5432 \
  postgres:16
```

### Option C: Cloud PostgreSQL

Use a managed service like:
- [Supabase](https://supabase.com/) (free tier available)
- [Neon](https://neon.tech/) (free tier available)
- [Railway](https://railway.app/)

### n8n Configuration

In n8n: **Settings → Credentials → Add Credential → PostgreSQL**

| Field | Value |
|---|---|
| Host | `localhost` (or your cloud URL) |
| Port | `5432` |
| Database | `n8n_memory` |
| User | `n8n_user` |
| Password | `your_password` |

---

## Google Classroom (Future Workflows)

### Steps

1. Use your Google Cloud project
2. Enable the **Google Classroom API**
3. Create or reuse OAuth2 credentials
4. In n8n, use the HTTP Request node with OAuth2 authentication

---

## Credential Security Best Practices

| Practice | Why |
|---|---|
| 🔒 Use environment variables | Keep credentials out of workflow JSON files |
| 🔄 Rotate keys regularly | Minimize risk if a key is compromised |
| 📊 Monitor API usage | Detect unauthorized access early |
| 🚫 Never commit credentials | Add `.env` to `.gitignore` |
| 👥 Use separate accounts | Don't use personal accounts for production |

---

## Next Steps

- 🚀 [n8n Setup Guide](./setup-guide.md)
- 🎨 [Customization Tips](./customization-tips.md)
- 💡 [Browse Workflow Categories](../categories/)

---

> *Having trouble with credentials? Open an issue for support.*
