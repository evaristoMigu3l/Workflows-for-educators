# 🚀 n8n Setup Guide

> Everything you need to get n8n running and ready to import workflows.

---

## What is n8n?

[n8n](https://n8n.io) is a free and open-source workflow automation tool. It allows you to connect different services and automate tasks using a visual drag-and-drop interface — no coding required for basic workflows.

---

## Option 1: n8n Cloud (Easiest)

The fastest way to get started. No server setup required.

### Steps

1. Go to [n8n.io/cloud](https://n8n.io/cloud)
2. Create a free account
3. Your n8n instance will be ready in seconds
4. Navigate to **Workflows** in the left sidebar

### Pros & Cons

| ✅ Pros | ❌ Cons |
|---|---|
| No server management | Monthly cost after free trial |
| Automatic updates | Less control over infrastructure |
| Built-in SSL | Data hosted externally |

---

## Option 2: Self-Hosted with Docker (Recommended)

Best for full control and privacy. Requires a server or local machine.

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed
- [Docker Compose](https://docs.docker.com/compose/install/) installed

### Quick Start

```bash
# Create a directory for n8n
mkdir ~/n8n && cd ~/n8n

# Create docker-compose.yml
cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
  n8n:
    image: n8nio/n8n
    restart: always
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=your_secure_password
      - N8N_HOST=localhost
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - GENERIC_TIMEZONE=Africa/Luanda
    volumes:
      - n8n_data:/home/node/.n8n

volumes:
  n8n_data:
EOF

# Start n8n
docker-compose up -d
```

### Access n8n

Open your browser and go to: `http://localhost:5678`

### Pros & Cons

| ✅ Pros | ❌ Cons |
|---|---|
| Full control | Requires Docker knowledge |
| Free forever | Manual updates |
| Data stays local | Server maintenance needed |

---

## Option 3: Self-Hosted with npm

For running directly on your machine without Docker.

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or later
- npm (comes with Node.js)

### Installation

```bash
# Install n8n globally
npm install n8n -g

# Start n8n
n8n start
```

### Access n8n

Open your browser and go to: `http://localhost:5678`

---

## Post-Installation Steps

Once n8n is running, follow these steps before importing workflows:

### 1. Set Up Your First Credentials

Most workflows require API credentials. Go to:

**Settings → Credentials → Add Credential**

Common credentials for educator workflows:

| Service | Type | Guide |
|---|---|---|
| Google Sheets | OAuth2 | [Credentials Guide](./credentials-guide.md#google-sheets) |
| Gmail | OAuth2 | [Credentials Guide](./credentials-guide.md#gmail) |
| OpenAI | API Key | [Credentials Guide](./credentials-guide.md#openai) |
| PostgreSQL | Connection | [Credentials Guide](./credentials-guide.md#postgresql) |

### 2. Import Your First Workflow

1. Go to **Workflows** in the left sidebar
2. Click the **"+"** button or **"Add Workflow"**
3. Click **"..."** (menu) → **"Import from File"**
4. Select the `.json` workflow file
5. Review the nodes and update any credentials
6. Click **"Save"** then **"Activate"**

### 3. Test Before Activating

Always test a workflow before enabling it in production:

1. Click **"Test Workflow"** (play button) to run it once manually
2. Check each node's output for errors
3. Verify credentials are working
4. Once satisfied, toggle the workflow **Active**

---

## Troubleshooting

| Issue | Solution |
|---|---|
| Can't access localhost:5678 | Ensure n8n is running, check Docker logs with `docker-compose logs` |
| Credential errors | Re-authenticate the credential in n8n Settings |
| Workflow won't activate | Check for missing credentials or configuration errors in nodes |
| Docker container keeps restarting | Check logs: `docker-compose logs n8n` |

---

## Next Steps

- 📖 [Configure API Credentials](./credentials-guide.md)
- 🎨 [Customization Tips](./customization-tips.md)
- 💡 [Browse Workflow Categories](../categories/)

---

> *Need help setting up? Open an issue or reach out for support.*
