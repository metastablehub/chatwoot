# Chatwoot - OneUptime Integration

An integration between [Chatwoot](https://www.chatwoot.com/) (customer support platform) and [OneUptime](https://oneuptime.com/) (incident management) that enables support agents to create and track incidents directly from conversations.

## What This Does

1. **Incident creation from conversations** -- Agents type `/oncall` as a private note in any Chatwoot conversation to create an incident in OneUptime
2. **Conversation context flows into incidents** -- Customer info, recent messages, and a link back to the conversation are included in the incident description
3. **Configurable severity and team** -- Agents specify incident severity (Critical/Major/Minor) and optionally target an on-call team
4. **Real-time status tracking** -- Incident ID, status, and severity are displayed in the Chatwoot conversation sidebar, with automatic updates as the incident progresses (Identified → Acknowledged → Resolved)
5. **UI-based configuration** -- OneUptime credentials (Base URL, Project ID, API Key) are configured through the Chatwoot Settings > Integrations UI, not hardcoded files

## Repository Structure

```
├── README.md                  # This file
├── oneuptime-integration.md   # Detailed build documentation
├── middleware/                 # Node.js integration service
│   ├── src/
│   │   ├── index.js           # Express server entry point
│   │   ├── config.js          # Environment configuration
│   │   ├── services/
│   │   │   ├── chatwoot.js    # Chatwoot API client
│   │   │   ├── oneuptime.js   # OneUptime API client
│   │   │   └── hook-settings.js  # Dynamic credential loader
│   │   ├── handlers/
│   │   │   └── webhook.js     # Webhook handler & /oncall command parser
│   │   └── workers/
│   │       ├── incident-tracker.js  # In-memory incident state tracker
│   │       └── incident-poller.js   # Background status sync worker
│   ├── .env.example
│   ├── package.json
│   └── chatwoot-oneuptime.service   # Systemd unit file
└── chatwoot-changes/          # Files modified in the Chatwoot codebase
    ├── config/integration/apps.yml             # Integration definition
    ├── config/locales/en.yml                   # i18n translations
    ├── app/.../integrationApps.json            # Frontend i18n
    ├── public/.../oneuptime.png                # Integration logo
    ├── public/.../oneuptime-dark.png           # Dark mode logo
    └── oneuptime-integration.patch             # Git patch of all changes
```

## Setup

### 1. Apply Chatwoot Changes

Copy the modified files from `chatwoot-changes/` into your Chatwoot installation, or apply the git patch:

```bash
cd /path/to/chatwoot
git apply /path/to/chatwoot-changes/oneuptime-integration.patch
cp /path/to/chatwoot-changes/public/dashboard/images/integrations/oneuptime*.png \
   public/dashboard/images/integrations/
```

Restart Chatwoot after applying changes.

### 2. Connect OneUptime in Chatwoot UI

1. Go to **Settings > Integrations** in Chatwoot
2. Find **OneUptime** and click **Configure**
3. Click **Connect** and enter:
   - **Base URL** -- Your OneUptime instance URL
   - **Project ID** -- From OneUptime Project Settings
   - **API Key** -- From OneUptime Project Settings > API Keys

### 3. Deploy the Middleware Service

```bash
cd middleware
npm install
cp .env.example .env
# Edit .env with your Chatwoot connection details
npm start
```

Or as a systemd service:

```bash
sudo cp chatwoot-oneuptime.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now chatwoot-oneuptime
```

### 4. Register the Webhook in Chatwoot

Go to **Settings > Integrations > Webhooks** and add:
- **URL**: `http://localhost:4000/webhook`
- **Events**: `message_created`

## Agent Usage

In any conversation, type a **private note**:

```
/oncall
severity: Critical
title: Database connection pool exhausted
team: Backend Engineering
```

| Field | Required | Description |
|-------|----------|-------------|
| `severity` | Yes | Critical, Major, or Minor |
| `title` | No | Custom incident title |
| `team` | No | On-call policy name |

## Architecture

```
Chatwoot ──webhook──> Middleware ──API──> OneUptime
                      Service
Chatwoot <──API────── (poller)  ──API──> OneUptime
```

The middleware reads OneUptime credentials from Chatwoot's integration settings database (configured via UI), not from environment files. Credentials are cached and refreshed every 5 minutes.

## Documentation

See [oneuptime-integration.md](oneuptime-integration.md) for the complete build documentation including all file changes, troubleshooting, and architecture details.
