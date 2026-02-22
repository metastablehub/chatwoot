# Chatwoot - OneUptime Integration

A middleware service that lets Chatwoot support agents create and track OneUptime incidents directly from conversations.

## How It Works

```
Chatwoot Agent                  Integration Service              OneUptime
     |                                |                              |
     |  posts /oncall private note    |                              |
     |-----(webhook)----------------->|                              |
     |                                |  creates incident            |
     |                                |----------------------------->|
     |                                |  incident created (id, url)  |
     |                                |<-----------------------------|
     |  private note + custom attrs   |                              |
     |<-------------------------------|                              |
     |                                |                              |
     |                                |  polls status (background)   |
     |                                |----------------------------->|
     |                                |  status changed              |
     |                                |<-----------------------------|
     |  status update note            |                              |
     |<-------------------------------|                              |
```

## Agent Command Format

In any Chatwoot conversation, an agent can type a **private note** (not visible to customers) with the following format:

```
/oncall
severity: Critical
team: Backend Engineering
title: Database connection pool exhausted
```

### Fields

| Field | Required | Description |
|-------|----------|-------------|
| `severity` | Yes | Incident severity. Must match a severity configured in your OneUptime project (e.g. Critical, Major, Minor). Case-insensitive. |
| `team` | No | On-call policy/team name in OneUptime. If provided, the matched on-call policy will be attached to the incident. Case-insensitive substring match. |
| `title` | No | Custom incident title. If omitted, an auto-generated title is used: `[Chatwoot #<id>] Support escalation - <severity>`. |

### What happens next

1. The integration creates an incident in OneUptime with the conversation context (customer info, recent messages, link back to conversation).
2. A private note is posted back into the conversation with the incident ID, severity, status, team, and a link to the OneUptime dashboard.
3. Custom attributes are set on the conversation:
   - `oneuptime_incident_id`
   - `oneuptime_incident_status`
   - `oneuptime_incident_severity`
   - `oneuptime_incident_url`
4. A background poller watches the incident. When the status changes (e.g. Acknowledged, Resolved), the conversation is updated automatically.

## Setup

### Prerequisites

- Node.js >= 18
- A running Chatwoot instance
- A OneUptime account with API key

### 1. Install dependencies

```bash
cd chatwoot-oneuptime-integration
npm install
```

### 2. Configure environment

```bash
cp .env.example .env
# Edit .env with your actual values
```

### 3. Configure Chatwoot webhook

1. Log in to Chatwoot as an administrator.
2. Go to **Settings > Integrations > Webhooks**.
3. Click **Add new webhook**.
4. Enter the URL: `http://<integration-host>:4000/webhook`
5. Subscribe to the `message_created` event.

### 4. Start the service

```bash
npm start
```

### Running as a systemd service

```bash
sudo cp chatwoot-oneuptime.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now chatwoot-oneuptime
```

## Health Check

```bash
curl http://localhost:4000/health
```

Returns:
```json
{
  "status": "ok",
  "tracked_incidents": 0,
  "uptime": 42.5
}
```

## Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `CHATWOOT_BASE_URL` | Yes | - | URL of your Chatwoot instance |
| `CHATWOOT_API_TOKEN` | Yes | - | Chatwoot user/agent API access token |
| `CHATWOOT_ACCOUNT_ID` | Yes | - | Numeric Chatwoot account ID |
| `ONEUPTIME_BASE_URL` | Yes | - | OneUptime base URL |
| `ONEUPTIME_API_KEY` | Yes | - | OneUptime API key |
| `ONEUPTIME_PROJECT_ID` | Yes | - | OneUptime project ID |
| `PORT` | No | 4000 | Port for the integration server |
| `POLL_INTERVAL_MS` | No | 30000 | How often to poll OneUptime for status changes (ms) |
