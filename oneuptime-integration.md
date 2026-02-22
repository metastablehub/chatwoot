# Chatwoot - OneUptime Integration: Build Documentation

This document captures the complete process of building an integration between **Chatwoot** (support platform) and **OneUptime** (incident management) on a GCP Linux VM.

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Infrastructure Setup](#infrastructure-setup)
4. [Integration Development](#integration-development)
5. [File-by-File Breakdown](#file-by-file-breakdown)
6. [Chatwoot Configuration](#chatwoot-configuration)
7. [Troubleshooting & Fixes](#troubleshooting--fixes)
8. [End-to-End Verification](#end-to-end-verification)
9. [Agent Usage Guide](#agent-usage-guide)

---

## Overview

### Goal

Enable support agents in Chatwoot to create incidents in OneUptime directly from conversations, with bi-directional status synchronization.

### Capabilities

1. Agents type a `/oncall` command as a **private note** in any Chatwoot conversation.
2. The integration creates an incident in OneUptime, flowing conversation details (customer info, recent messages, link) into the incident description.
3. Agents specify the **severity** (Critical, Major, Minor) and optionally a **team** (on-call policy) and custom **title**.
4. Once the incident is created, the **incident ID**, **status**, **severity**, and a **direct link** are displayed inside the Chatwoot conversation (as a private note and custom sidebar attributes).
5. A background poller syncs status changes (Identified -> Acknowledged -> Resolved) from OneUptime back into Chatwoot automatically.

### Environment

| Component | Host | Details |
|-----------|------|---------|
| GCP VM | `35.225.52.21` | Ubuntu 24.04 LTS |
| Chatwoot | `http://35.225.52.21:3000` | Self-hosted, installed via official Linux VM script |
| OneUptime | `http://104.154.89.5` | Self-hosted instance |
| Integration Service | `localhost:4000` | Node.js/Express middleware running as systemd service |

---

## Architecture

```
Chatwoot Agent                  Integration Service              OneUptime
     |                                |                              |
     |  posts /oncall private note    |                              |
     |-----(webhook)----------------->|                              |
     |                                |  fetches severities, states  |
     |                                |----------------------------->|
     |                                |  fetches conversation detail |
     |  <-- Chatwoot API -------------|                              |
     |                                |  creates incident            |
     |                                |----------------------------->|
     |                                |  incident created (id, url)  |
     |                                |<-----------------------------|
     |  private note + custom attrs   |                              |
     |<-------------------------------|                              |
     |                                |                              |
     |                                |  polls status (every 30s)    |
     |                                |----------------------------->|
     |                                |  status changed              |
     |                                |<-----------------------------|
     |  status update note + attrs    |                              |
     |<-------------------------------|                              |
```

### Components

- **Webhook handler** (`POST /webhook`): Receives `message_created` events from Chatwoot, detects `/oncall` commands in private notes, orchestrates incident creation.
- **OneUptime API client**: Lists severities, states, on-call policies; creates incidents; fetches incident details.
- **Chatwoot API client**: Fetches conversation details, sends private notes, updates custom attributes.
- **Incident tracker**: In-memory map linking Chatwoot conversation IDs to OneUptime incident IDs and their last known state.
- **Incident poller**: Background worker that polls OneUptime every 30 seconds for status changes and syncs them back to Chatwoot.

---

## Infrastructure Setup

### Step 1: Install Chatwoot

The VM had Ubuntu 24.04 but was missing `gnupg`, which the Chatwoot install script requires for adding APT repositories.

```bash
# Fix missing dependency
apt-get update && apt-get install -y gnupg gnupg2

# Download and run the official installer
wget https://get.chatwoot.app/linux/install.sh -O /root/install.sh
chmod +x /root/install.sh
./install.sh --install
```

During the interactive installation:
- **Custom domain?** No -- configured for the public IP `http://35.225.52.21`
- **Install dependencies (Redis, Postgres)?** Yes

After installation, updated the Chatwoot frontend URL:

```bash
# In /root/chatwoot/.env
sed -i 's|FRONTEND_URL=.*|FRONTEND_URL=http://35.225.52.21:3000|' /root/chatwoot/.env
```

Restarted Chatwoot services:

```bash
systemctl restart chatwoot.target
```

### Step 2: Verify Chatwoot

Confirmed Chatwoot was accessible at `http://35.225.52.21:3000` with the admin account created during setup.

---

## Integration Development

### Step 3: Scaffold the Node.js project

```bash
mkdir -p /root/chatwoot-oneuptime-integration/src/{services,handlers,workers}
cd /root/chatwoot-oneuptime-integration
npm init -y
npm install express dotenv
```

### Step 4: Create all source files

The project structure:

```
chatwoot-oneuptime-integration/
├── package.json
├── .env
├── .env.example
├── chatwoot-oneuptime.service
├── README.md
└── src/
    ├── config.js
    ├── index.js
    ├── services/
    │   ├── oneuptime.js
    │   └── chatwoot.js
    ├── handlers/
    │   └── webhook.js
    └── workers/
        ├── incident-tracker.js
        └── incident-poller.js
```

### Step 5: Configure Chatwoot for the integration

Three things were configured in Chatwoot programmatically:

**a) Retrieved the API access token** using Rails runner:

```bash
cd /root/chatwoot
sudo -u chatwoot GEM_HOME=/root/chatwoot/vendor/bundle/ruby/3.3.0 \
  BUNDLE_PATH=/root/chatwoot/vendor/bundle \
  SECRET_KEY_BASE=$(grep SECRET_KEY_BASE /root/chatwoot/.env | cut -d= -f2) \
  RAILS_ENV=production \
  bundle exec rails runner /tmp/get_token.rb
```

Where `/tmp/get_token.rb` contained:

```ruby
u = User.find_by(email: 'ravithewinner4all@gmail.com')
puts u.access_token.token
```

**b) Registered the webhook** in Chatwoot:

```bash
curl -X POST \
  -H "api_access_token: $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"webhook":{"url":"http://localhost:4000/webhook","subscriptions":["message_created"]}}' \
  http://35.225.52.21:3000/api/v1/accounts/3/webhooks
```

**c) Created custom attribute definitions** for the conversation sidebar:

```bash
for attr in \
  '{"attribute_display_name":"OneUptime Incident ID","attribute_display_type":"text","attribute_description":"Linked OneUptime incident ID","attribute_key":"oneuptime_incident_id","attribute_model":"conversation_attribute"}' \
  '{"attribute_display_name":"OneUptime Incident Status","attribute_display_type":"text","attribute_description":"Current status of the linked incident","attribute_key":"oneuptime_incident_status","attribute_model":"conversation_attribute"}' \
  '{"attribute_display_name":"OneUptime Incident Severity","attribute_display_type":"text","attribute_description":"Severity of the linked incident","attribute_key":"oneuptime_incident_severity","attribute_model":"conversation_attribute"}' \
  '{"attribute_display_name":"OneUptime Incident URL","attribute_display_type":"link","attribute_description":"Direct link to the incident in OneUptime","attribute_key":"oneuptime_incident_url","attribute_model":"conversation_attribute"}'
do
  curl -X POST \
    -H "api_access_token: $TOKEN" \
    -H "Content-Type: application/json" \
    -d "$attr" \
    http://35.225.52.21:3000/api/v1/accounts/3/custom_attribute_definitions
done
```

### Step 6: Deploy as a systemd service

```bash
cp chatwoot-oneuptime.service /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now chatwoot-oneuptime
```

---

## File-by-File Breakdown

### `package.json`

```json
{
  "name": "chatwoot-oneuptime-integration",
  "version": "1.0.0",
  "description": "Middleware integration between Chatwoot and OneUptime for incident management",
  "main": "src/index.js",
  "scripts": {
    "start": "node src/index.js",
    "dev": "node --watch src/index.js"
  },
  "engines": { "node": ">=18.0.0" },
  "private": true,
  "dependencies": {
    "dotenv": "^17.3.1",
    "express": "^5.2.1"
  }
}
```

Uses Node.js built-in `fetch` (available since Node 18) instead of adding `axios` or `node-fetch`. Express v5 for the HTTP server. `dotenv` for environment variable loading.

---

### `.env.example`

```
# --- Chatwoot Configuration ---
CHATWOOT_BASE_URL=http://35.225.52.21:3000
CHATWOOT_API_TOKEN=your_chatwoot_api_access_token
CHATWOOT_ACCOUNT_ID=1

# --- OneUptime Configuration ---
ONEUPTIME_BASE_URL=https://oneuptime.com
ONEUPTIME_API_KEY=your_oneuptime_api_key
ONEUPTIME_PROJECT_ID=your_oneuptime_project_id

# --- Integration Server ---
PORT=4000

# --- Polling interval for incident status sync (ms) ---
POLL_INTERVAL_MS=30000
```

---

### `src/config.js`

Loads `.env` and validates that all required variables are present. Centralizes configuration into a single export.

```javascript
const path = require("node:path");

require("dotenv").config({ path: path.resolve(__dirname, "../.env") });

function required(name) {
  const value = process.env[name];
  if (!value) {
    throw new Error(`Missing required environment variable: ${name}`);
  }
  return value;
}

module.exports = {
  chatwoot: {
    baseUrl: required("CHATWOOT_BASE_URL").replace(/\/+$/, ""),
    apiToken: required("CHATWOOT_API_TOKEN"),
    accountId: required("CHATWOOT_ACCOUNT_ID"),
  },
  oneuptime: {
    baseUrl: required("ONEUPTIME_BASE_URL").replace(/\/+$/, ""),
    apiKey: required("ONEUPTIME_API_KEY"),
    projectId: required("ONEUPTIME_PROJECT_ID"),
  },
  port: parseInt(process.env.PORT, 10) || 4000,
  pollIntervalMs: parseInt(process.env.POLL_INTERVAL_MS, 10) || 30_000,
};
```

---

### `src/index.js`

Entry point. Sets up Express with two routes (`/webhook` and `/health`) and starts the background poller.

```javascript
const express = require("express");
const config = require("./config");
const { handleWebhook } = require("./handlers/webhook");
const poller = require("./workers/incident-poller");
const tracker = require("./workers/incident-tracker");

const app = express();

app.use(express.json({ limit: "1mb" }));

app.post("/webhook", handleWebhook);

app.get("/health", (_req, res) => {
  res.json({
    status: "ok",
    tracked_incidents: tracker.size(),
    uptime: process.uptime(),
  });
});

app.listen(config.port, () => {
  console.log(
    "[integration] Chatwoot-OneUptime integration listening on port " +
      config.port
  );
  console.log(
    "[integration] Configure Chatwoot webhook URL: http://<this-host>:" +
      config.port +
      "/webhook"
  );
  poller.start();
});
```

---

### `src/services/oneuptime.js`

API client for OneUptime. Key design decisions:

- **Authentication**: Uses the `ApiKey` header with the secret API key value.
- **Typed value unwrapping**: OneUptime returns ID fields wrapped in `{ _type: "ObjectID", value: "..." }` objects. The `unwrap()` helper extracts plain string values for comparison.
- **Endpoints used**:
  - `POST /api/incident-severity/get-list` -- list severities
  - `POST /api/incident-state/get-list` -- list states (Identified, Acknowledged, Resolved)
  - `POST /api/on-call-duty-policy/get-list` -- list on-call policies
  - `POST /api/incident` -- create incident
  - `POST /api/incident/:id/get-item` -- get incident details

```javascript
const config = require("../config");

const BASE = `${config.oneuptime.baseUrl}/api`;
const HEADERS = {
  "Content-Type": "application/json",
  ApiKey: config.oneuptime.apiKey,
};

function unwrap(val) {
  if (val && typeof val === "object" && val.value !== undefined) {
    return val.value;
  }
  return val;
}

async function request(method, path, body) {
  const url = `${BASE}${path}`;
  const opts = { method, headers: HEADERS };
  if (body) opts.body = JSON.stringify(body);

  const res = await fetch(url, opts);
  const text = await res.text();

  if (!res.ok) {
    const err = new Error(`OneUptime ${method} ${path} → ${res.status}`);
    err.status = res.status;
    err.body = text;
    throw err;
  }

  return text ? JSON.parse(text) : {};
}

async function listIncidentSeverities() {
  const result = await request("POST", "/incident-severity/get-list?limit=50", {
    select: { name: true, color: true, order: true, projectId: true },
    query: { projectId: config.oneuptime.projectId },
    sort: { order: 1 },
  });
  return result.data || [];
}

async function listIncidentStates() {
  const result = await request("POST", "/incident-state/get-list?limit=50", {
    select: {
      name: true, isCreatedState: true, isAcknowledgedState: true,
      isResolvedState: true, color: true, order: true, projectId: true,
    },
    query: { projectId: config.oneuptime.projectId },
    sort: { order: 1 },
  });
  return result.data || [];
}

async function listOnCallPolicies() {
  const result = await request("POST", "/on-call-duty-policy/get-list?limit=50", {
    select: { name: true, description: true, projectId: true },
    query: { projectId: config.oneuptime.projectId },
    sort: { createdAt: -1 },
  });
  return result.data || [];
}

async function createIncident({
  title, description, incidentSeverityId,
  currentIncidentStateId, onCallDutyPolicyIds,
}) {
  const data = {
    projectId: config.oneuptime.projectId,
    title, description, incidentSeverityId,
    currentIncidentStateId,
    declaredAt: new Date().toISOString(),
  };
  if (onCallDutyPolicyIds && onCallDutyPolicyIds.length > 0) {
    data.onCallDutyPolicies = onCallDutyPolicyIds;
  }
  return request("POST", "/incident", { data });
}

async function getIncident(incidentId) {
  const raw = await request("POST", `/incident/${incidentId}/get-item`, {
    select: {
      title: true, currentIncidentStateId: true, incidentSeverityId: true,
      slug: true, projectId: true, incidentNumber: true,
      incidentNumberWithPrefix: true,
    },
  });
  raw.currentIncidentStateId = unwrap(raw.currentIncidentStateId);
  raw.incidentSeverityId = unwrap(raw.incidentSeverityId);
  raw.projectId = unwrap(raw.projectId);
  return raw;
}

module.exports = {
  listIncidentSeverities, listIncidentStates,
  listOnCallPolicies, createIncident, getIncident,
};
```

---

### `src/services/chatwoot.js`

API client for Chatwoot. Uses the `api_access_token` header for authentication.

```javascript
const config = require("../config");

const BASE = `${config.chatwoot.baseUrl}/api/v1/accounts/${config.chatwoot.accountId}`;
const HEADERS = {
  "Content-Type": "application/json",
  api_access_token: config.chatwoot.apiToken,
};

async function request(method, path, body) {
  const url = `${BASE}${path}`;
  const opts = { method, headers: HEADERS };
  if (body) opts.body = JSON.stringify(body);
  const res = await fetch(url, opts);
  const text = await res.text();
  if (!res.ok) {
    const err = new Error(`Chatwoot ${method} ${path} → ${res.status}`);
    err.status = res.status;
    err.body = text;
    throw err;
  }
  return text ? JSON.parse(text) : {};
}

async function getConversation(conversationId) {
  return request("GET", `/conversations/${conversationId}`);
}

async function sendMessage(conversationId, content, { isPrivate = true } = {}) {
  return request("POST", `/conversations/${conversationId}/messages`, {
    content,
    message_type: "outgoing",
    private: isPrivate,
  });
}

async function updateCustomAttributes(conversationId, customAttributes) {
  return request("POST", `/conversations/${conversationId}/custom_attributes`, {
    custom_attributes: customAttributes,
  });
}

module.exports = { getConversation, sendMessage, updateCustomAttributes };
```

---

### `src/handlers/webhook.js`

The core logic. Key design decisions:

- **HTML stripping**: Chatwoot wraps webhook content in HTML tags (`<p>...</p>`). The `stripHtml()` function recovers plain text before parsing.
- **Command parsing**: Extracts `severity`, `team`, and `title` from the multi-line `/oncall` command.
- **Fuzzy matching**: Severity and on-call policy names are matched case-insensitively with prefix/substring fallback.
- **Async processing**: Returns `202 Accepted` immediately, then processes the incident creation in the background. On failure, posts an error note back to the agent.
- **Incident description**: Builds markdown with customer info, conversation link, and last 5 public messages.

```javascript
const oneuptime = require("../services/oneuptime");
const chatwoot = require("../services/chatwoot");
const config = require("../config");
const tracker = require("../workers/incident-tracker");

const COMMAND_PREFIX = "/oncall";

function stripHtml(html) {
  return html
    .replace(/<br\s*\/?>/gi, "\n")
    .replace(/<\/p>/gi, "\n")
    .replace(/<[^>]+>/g, "")
    .replace(/&amp;/g, "&")
    .replace(/&lt;/g, "<")
    .replace(/&gt;/g, ">")
    .replace(/&quot;/g, '"')
    .replace(/&#39;/g, "'")
    .trim();
}

function parseCommand(text) {
  const lines = text.split("\n").map((l) => l.trim());
  if (!lines[0].toLowerCase().startsWith(COMMAND_PREFIX)) return null;
  const fields = {};
  for (let i = 1; i < lines.length; i++) {
    const match = lines[i].match(/^(\w[\w\s]*):\s*(.+)$/);
    if (match) fields[match[1].trim().toLowerCase()] = match[2].trim();
  }
  if (!fields.severity) return null;
  return {
    severity: fields.severity,
    team: fields.team || null,
    title: fields.title || null,
  };
}

function matchSeverity(severities, requested) {
  const lower = requested.toLowerCase();
  return (
    severities.find((s) => s.name.toLowerCase() === lower) ||
    severities.find((s) => s.name.toLowerCase().startsWith(lower)) ||
    null
  );
}

function matchOnCallPolicy(policies, requested) {
  const lower = requested.toLowerCase();
  return (
    policies.find((p) => p.name.toLowerCase() === lower) ||
    policies.find((p) => p.name.toLowerCase().includes(lower)) ||
    null
  );
}

function buildIncidentDescription(conversation, messages) {
  const cwBase = config.chatwoot.baseUrl;
  const acctId = config.chatwoot.accountId;
  const convId = conversation.id;
  const conversationUrl = cwBase + "/app/accounts/" + acctId + "/conversations/" + convId;

  const recentMessages = (messages || [])
    .filter((m) => !m.private && m.content)
    .slice(-5)
    .map((m) => {
      const who = m.message_type === 0 ? "Customer" : "Agent";
      return "> **" + who + ":** " + m.content;
    })
    .join("\n>\n");

  let md = "### Incident created from Chatwoot conversation #" + convId + "\n\n";
  md += "**Conversation link:** [Open in Chatwoot](" + conversationUrl + ")\n\n";

  if (conversation.meta && conversation.meta.sender) {
    const sender = conversation.meta.sender;
    md += "**Customer:** " + (sender.name || "Unknown");
    if (sender.email) md += " (" + sender.email + ")";
    md += "\n\n";
  }

  if (recentMessages) {
    md += "#### Recent conversation\n\n" + recentMessages + "\n";
  }
  return md;
}

async function handleWebhook(req, res) {
  const payload = req.body;

  if (payload.event !== "message_created") {
    return res.status(200).json({ ignored: true, reason: "not message_created" });
  }
  if (!payload.private) {
    return res.status(200).json({ ignored: true, reason: "not a private note" });
  }

  const rawContent = (payload.content || "").trim();
  const content = stripHtml(rawContent);
  if (!content.toLowerCase().startsWith(COMMAND_PREFIX)) {
    return res.status(200).json({ ignored: true, reason: "no /oncall command" });
  }

  const command = parseCommand(content);
  if (!command) {
    return res.status(200).json({
      ignored: true,
      reason: "could not parse command - severity is required",
    });
  }

  const conv = payload.conversation;
  const conversationId = conv ? (conv.id || conv.display_id) : null;
  if (!conversationId) {
    return res.status(400).json({ error: "missing conversation id" });
  }

  res.status(202).json({ status: "processing" });

  try {
    await processIncidentCreation(conversationId, command);
  } catch (err) {
    console.error(
      "[webhook] failed to create incident for conversation " +
        conversationId + ":", err
    );
    try {
      await chatwoot.sendMessage(
        conversationId,
        "**OneUptime Integration Error**\n\nFailed to create incident: " +
          err.message
      );
    } catch (notifyErr) {
      console.error("[webhook] could not notify agent of failure:", notifyErr);
    }
  }
}

async function processIncidentCreation(conversationId, command) {
  const [severities, states, policies, conversation] = await Promise.all([
    oneuptime.listIncidentSeverities(),
    oneuptime.listIncidentStates(),
    oneuptime.listOnCallPolicies(),
    chatwoot.getConversation(conversationId),
  ]);

  const severity = matchSeverity(severities, command.severity);
  if (!severity) {
    const available = severities.map((s) => s.name).join(", ");
    await chatwoot.sendMessage(
      conversationId,
      '**OneUptime:** Unknown severity "' + command.severity +
        '". Available: ' + available
    );
    return;
  }

  const createdState = states.find((s) => s.isCreatedState);
  if (!createdState) {
    await chatwoot.sendMessage(
      conversationId,
      "**OneUptime:** Could not find the Created incident state."
    );
    return;
  }

  let matchedPolicy = null;
  if (command.team) {
    matchedPolicy = matchOnCallPolicy(policies, command.team);
    if (!matchedPolicy) {
      const available = policies.map((p) => p.name).join(", ");
      await chatwoot.sendMessage(
        conversationId,
        '**OneUptime:** Unknown team/on-call policy "' + command.team +
          '". Available: ' + available
      );
      return;
    }
  }

  const title = command.title ||
    "[Chatwoot #" + conversationId + "] Support escalation - " + severity.name;

  const description = buildIncidentDescription(
    conversation, conversation.messages
  );

  const incident = await oneuptime.createIncident({
    title, description,
    incidentSeverityId: severity._id,
    currentIncidentStateId: createdState._id,
    onCallDutyPolicyIds: matchedPolicy ? [matchedPolicy._id] : undefined,
  });

  const incidentId = incident._id;
  const projectId = config.oneuptime.projectId;
  const ouBase = config.oneuptime.baseUrl;
  const incidentUrl = ouBase + "/dashboard/" + projectId + "/incidents/" + incidentId;

  const tableLines = [
    "**Incident Created in OneUptime**", "",
    "| Field | Value |", "|-------|-------|",
    "| **Incident ID** | `" + incidentId + "` |",
    "| **Severity** | " + severity.name + " |",
    "| **Status** | " + createdState.name + " |",
  ];
  if (matchedPolicy) {
    tableLines.push("| **On-Call Team** | " + matchedPolicy.name + " |");
  }
  tableLines.push("| **Link** | [View in OneUptime](" + incidentUrl + ") |");

  await Promise.all([
    chatwoot.updateCustomAttributes(conversationId, {
      oneuptime_incident_id: incidentId,
      oneuptime_incident_status: createdState.name,
      oneuptime_incident_severity: severity.name,
      oneuptime_incident_url: incidentUrl,
    }),
    chatwoot.sendMessage(conversationId, tableLines.join("\n")),
  ]);

  const stateMap = {};
  for (const s of states) stateMap[s._id] = s.name;
  tracker.track(conversationId, incidentId, createdState._id, stateMap);

  console.log(
    "[webhook] created incident " + incidentId +
      " for conversation " + conversationId
  );
}

module.exports = { handleWebhook, parseCommand };
```

---

### `src/workers/incident-tracker.js`

Simple in-memory Map that tracks which Chatwoot conversations are linked to which OneUptime incidents, along with their last known state and the state name lookup map.

```javascript
const tracked = new Map();

function track(conversationId, incidentId, initialStateId, stateMap) {
  tracked.set(incidentId, {
    conversationId,
    lastKnownStateId: initialStateId,
    stateMap,
  });
}

function untrack(incidentId) { tracked.delete(incidentId); }
function entries() { return tracked.entries(); }
function size() { return tracked.size; }

module.exports = { track, untrack, entries, size };
```

---

### `src/workers/incident-poller.js`

Background worker that runs on a configurable interval (default 30s). For each tracked incident, it fetches the current state from OneUptime. If the state has changed, it posts a status update note to Chatwoot and updates the custom attribute. If the incident reaches "Resolved", it stops tracking it.

```javascript
const oneuptime = require("../services/oneuptime");
const chatwoot = require("../services/chatwoot");
const config = require("../config");
const tracker = require("./incident-tracker");

let timerId = null;

async function poll() {
  if (tracker.size() === 0) return;

  for (const [incidentId, entry] of tracker.entries()) {
    try {
      const incident = await oneuptime.getIncident(incidentId);
      const newStateId = incident.currentIncidentStateId;

      if (newStateId && newStateId !== entry.lastKnownStateId) {
        const stateName = entry.stateMap[newStateId] || newStateId;
        const oldName = entry.stateMap[entry.lastKnownStateId] || "Unknown";
        const ouBase = config.oneuptime.baseUrl;
        const projectId = config.oneuptime.projectId;
        const url = ouBase + "/dashboard/" + projectId + "/incidents/" + incidentId;

        await Promise.all([
          chatwoot.updateCustomAttributes(entry.conversationId, {
            oneuptime_incident_status: stateName,
          }),
          chatwoot.sendMessage(
            entry.conversationId,
            "**OneUptime Incident Update**\n\n" +
              "Status changed: **" + oldName + "** -> **" + stateName + "**\n\n" +
              "[View incident](" + url + ")"
          ),
        ]);

        entry.lastKnownStateId = newStateId;

        const isResolved = entry.stateMap[newStateId]
          ? entry.stateMap[newStateId].toLowerCase().includes("resolved")
          : false;

        if (isResolved) {
          console.log("[poller] incident " + incidentId + " resolved, untracking");
          tracker.untrack(incidentId);
        }

        console.log(
          "[poller] incident " + incidentId +
            " state: " + oldName + " -> " + stateName
        );
      }
    } catch (err) {
      console.error(
        "[poller] error checking incident " + incidentId + ":", err.message
      );
    }
  }
}

function start() {
  if (timerId) return;
  const interval = config.pollIntervalMs;
  console.log("[poller] starting incident status poller (every " + interval + "ms)");
  timerId = setInterval(poll, interval);
}

function stop() {
  if (timerId) { clearInterval(timerId); timerId = null; }
}

module.exports = { start, stop };
```

---

### `chatwoot-oneuptime.service`

Systemd unit file to run the integration as a managed service.

```ini
[Unit]
Description=Chatwoot-OneUptime Integration Service
After=network.target chatwoot.target

[Service]
Type=simple
User=root
WorkingDirectory=/root/chatwoot-oneuptime-integration
ExecStart=/usr/bin/node src/index.js
Restart=on-failure
RestartSec=5
EnvironmentFile=/root/chatwoot-oneuptime-integration/.env

[Install]
WantedBy=multi-user.target
```

---

## Chatwoot Configuration

### Webhook Registration

```
URL:    http://localhost:4000/webhook
Events: message_created
```

Chatwoot delivers webhooks asynchronously via its Sidekiq background worker. The webhook payload includes the full message content, conversation metadata, and sender information.

### Custom Attribute Definitions

Four custom attributes were created on the `conversation_attribute` model so they appear in the conversation sidebar:

| Key | Display Name | Type |
|-----|-------------|------|
| `oneuptime_incident_id` | OneUptime Incident ID | text |
| `oneuptime_incident_status` | OneUptime Incident Status | text |
| `oneuptime_incident_severity` | OneUptime Incident Severity | text |
| `oneuptime_incident_url` | OneUptime Incident URL | link |

---

## Troubleshooting & Fixes

### Issue 1: Missing `gnupg` on the VM

The Chatwoot installer uses `gpg` to add APT repository keys. The base Ubuntu 24.04 image on GCP didn't have it installed.

**Fix**: `apt-get install -y gnupg gnupg2` before running the installer.

### Issue 2: OneUptime API returning "Invalid API Key"

The `.env` had `ONEUPTIME_BASE_URL=https://oneuptime.com` (the SaaS instance), but the actual OneUptime deployment was **self-hosted** at `http://104.154.89.5`. The API key was valid but was being sent to the wrong server.

**Fix**: Updated `ONEUPTIME_BASE_URL` to `http://104.154.89.5`.

### Issue 3: Chatwoot webhook content wrapped in HTML

Chatwoot's Sidekiq worker sends webhook payloads with the message content wrapped in HTML tags (e.g., `<p>/oncall\nseverity: Critical...</p>`). The parser was looking for content starting with `/oncall` but instead saw `<p>/oncall...`.

**Fix**: Added the `stripHtml()` function to the webhook handler that strips HTML tags and decodes common entities before parsing.

### Issue 4: OneUptime API returns wrapped typed objects

OneUptime API responses use wrapper objects for typed fields: `{ _type: "ObjectID", value: "uuid-here" }` instead of plain strings. This caused state ID comparisons to fail in the poller.

**Fix**: Added the `unwrap()` helper in `oneuptime.js` that extracts the `.value` property from wrapped objects, applied to `currentIncidentStateId`, `incidentSeverityId`, and `projectId` in `getIncident()`.

### Issue 5: Rails runner token extraction

Getting the Chatwoot API token via `rails runner` required careful handling -- the `AccessToken` object needed `.token` to extract the actual string value, and Ruby multiline scripts had to be written to a temp file to avoid shell quoting issues.

---

## End-to-End Verification

### Test 1: Conversation #2 (manual webhook trigger)

- **Command**: `/oncall` with `severity: Critical`, `title: Production DB connection timeouts`
- **Result**: Incident `INC-1` created in OneUptime (ID: `227da4d7-a29a-45eb-8ec4-8429b11fee3c`)
- **Verified**: Custom attributes set, private note posted with incident table, incident visible in OneUptime dashboard

### Test 2: Conversation #3 (natural Chatwoot webhook)

- **Command**: `/oncall` with `severity: Major`, `title: Checkout page 500 errors across all regions`
- **Result**: Incident created via natural Chatwoot webhook delivery (Sidekiq -> localhost:4000)
- **Verified**: Full round-trip -- Chatwoot webhook fired, integration processed, OneUptime incident created, Chatwoot conversation updated with custom attributes and private note

### OneUptime Project Data

| Type | Name | ID |
|------|------|----|
| Severity | Critical Incident | `c10ac228-58ed-4a05-bc2a-65d9b68767f5` |
| Severity | Major Incident | `c3edc179-2924-49c8-bd2e-3e7eaa491352` |
| Severity | Minor Incident | `43d172cc-9092-4f3e-8df5-1380d9a8f7bc` |
| State | Identified (created) | `ad6e4064-49ac-4a64-a115-55aa334ab9b3` |
| State | Acknowledged | `7e80df00-9089-4a09-9fb1-cbd78c47355c` |
| State | Resolved | `76d27683-7e71-498d-ad52-ea3dd0dfbe30` |

---

## Agent Usage Guide

### Creating an Incident

In any Chatwoot conversation, type a **private note** (toggle the lock icon so it's not visible to the customer):

```
/oncall
severity: Critical
title: Database connection pool exhausted
team: Backend Engineering
```

| Field | Required | Description |
|-------|----------|-------------|
| `severity` | Yes | Must match a OneUptime severity: `Critical`, `Major`, or `Minor` (case-insensitive, prefix match supported) |
| `title` | No | Custom incident title. Auto-generated if omitted. |
| `team` | No | On-call policy name in OneUptime. Substring match supported. |

### What Happens

1. A private note appears confirming the incident with a formatted table (ID, severity, status, link).
2. The conversation sidebar shows custom attributes: incident ID, status, severity, and a clickable link to OneUptime.
3. When the incident status changes in OneUptime (e.g., Acknowledged, Resolved), an automatic update note appears in the conversation and the sidebar status updates.

### Health Check

```bash
curl http://localhost:4000/health
# {"status":"ok","oneuptime_connected":true,"tracked_incidents":2,"uptime":1234.5}
```

---

## Chatwoot UI Integration (Phase 2)

### Problem

The initial implementation hardcoded the OneUptime Project ID, API Key, and Base URL in the middleware `.env` file. If the project or API key changes, an admin would need SSH access to update the file and restart the service.

### Solution

OneUptime was added as a native Chatwoot integration under **Settings > Integrations**. Users can now input the OneUptime credentials directly in the Chatwoot UI, and the middleware reads them dynamically.

### Implementation Pattern

Followed the same pattern as existing Chatwoot integrations (OpenAI, Dialogflow, Dyte) that use the generic **settings form** approach:

1. **No custom Vue component needed** -- the existing `IntegrationHooks` / `SingleIntegrationHooks` / `NewHook` components render the form dynamically from the `settings_form_schema`.
2. **No custom controller needed** -- the existing `HooksController` handles CRUD operations.
3. **The `:integration_id` catch-all route** in the frontend automatically handles `/settings/integrations/oneuptime`.

### Files Changed in Chatwoot

#### 1. `/home/chatwoot/chatwoot/config/integration/apps.yml`

Added the OneUptime integration definition with settings form schema:

```yaml
oneuptime:
  id: oneuptime
  logo: oneuptime.png
  i18n_key: oneuptime
  action: /oneuptime
  hook_type: account
  allow_multiple_hooks: false
  settings_json_schema:
    {
      'type': 'object',
      'properties':
        {
          'project_id': { 'type': 'string' },
          'api_key': { 'type': 'string' },
          'base_url': { 'type': 'string' },
        },
      'required': ['project_id', 'api_key', 'base_url'],
      'additionalProperties': false,
    }
  settings_form_schema:
    [
      {
        'label': 'OneUptime Base URL',
        'type': 'text',
        'name': 'base_url',
        'validation': 'required',
        'validationName': 'Base URL',
        'help': 'The URL of your OneUptime instance (e.g. https://oneuptime.com or http://your-host:port)',
      },
      {
        'label': 'Project ID',
        'type': 'text',
        'name': 'project_id',
        'validation': 'required',
        'validationName': 'Project ID',
        'help': 'Found in your OneUptime Project Settings',
      },
      {
        'label': 'API Key',
        'type': 'text',
        'name': 'api_key',
        'validation': 'required',
        'validationName': 'API Key',
        'help': 'Found in Project Settings > API Keys in OneUptime',
      },
    ]
  visible_properties: ['project_id', 'base_url']
```

Key design choices:
- `hook_type: account` -- one integration per Chatwoot account
- `allow_multiple_hooks: false` -- only one OneUptime project at a time
- `settings_json_schema` validates that all three fields are strings and required
- `visible_properties` shows project_id and base_url in the connected state (not the API key, for security)

#### 2. `/home/chatwoot/chatwoot/config/locales/en.yml`

Added i18n under `integration_apps.oneuptime`:

```yaml
oneuptime:
  name: 'OneUptime'
  short_description: 'Create and track incidents in OneUptime directly from conversations.'
  description: 'Connect OneUptime to create incidents directly from Chatwoot conversations. Agents can escalate customer issues to on-call engineering teams, specify incident severity, and track incident status updates in real time within the conversation.'
```

#### 3. `/home/chatwoot/chatwoot/app/javascript/dashboard/i18n/locale/en/integrationApps.json`

Added sidebar description:

```json
"ONEUPTIME": "OneUptime is an incident management platform. Connecting it with {installationName} lets support agents escalate conversations to on-call engineering teams by creating incidents directly from the conversation..."
```

#### 4. Logo images

Created `oneuptime.png` and `oneuptime-dark.png` (512x512 PNG) in:
`/home/chatwoot/chatwoot/public/dashboard/images/integrations/`

### Files Changed in the Middleware Service

#### 1. `src/config.js`

Removed `ONEUPTIME_BASE_URL`, `ONEUPTIME_API_KEY`, and `ONEUPTIME_PROJECT_ID`. These are no longer read from `.env`. Only Chatwoot connection settings and server config remain.

#### 2. `src/services/hook-settings.js` (NEW)

Fetches and caches OneUptime credentials from Chatwoot's integration hook:

- Calls `GET /api/v1/accounts/:id/integrations/apps/oneuptime` to get the hook settings
- Caches the result and refreshes every 5 minutes (configurable via `HOOK_REFRESH_MS`)
- Falls back to cached values if a refresh fails
- Throws a clear error if OneUptime is not yet connected

#### 3. `src/services/oneuptime.js`

Refactored to use dynamic credentials:

- Removed static `BASE` and `HEADERS` constants
- Each API call now fetches the current config via `getOneUptimeConfig()`
- Added `getProjectId()` and `getBaseUrl()` helper exports

#### 4. `src/handlers/webhook.js`

Replaced `config.oneuptime.projectId` and `config.oneuptime.baseUrl` with async calls to `oneuptime.getProjectId()` and `oneuptime.getBaseUrl()`.

#### 5. `src/workers/incident-poller.js`

Same change as webhook.js -- dynamic config lookup for building incident URLs.

#### 6. `src/index.js`

Added boot sequence that:
- Loads OneUptime config from Chatwoot on startup
- Starts auto-refresh timer for hook settings
- Gracefully warns if OneUptime isn't connected yet (service still starts)

#### 7. `.env` and `.env.example`

Removed `ONEUPTIME_*` variables. Added `HOOK_REFRESH_MS` for controlling credential refresh interval.

### How It Works Now

1. Admin goes to **Chatwoot > Settings > Integrations**
2. Finds **OneUptime** in the list and clicks **Configure**
3. Clicks **Connect** and fills in:
   - **Base URL**: `http://104.154.89.5`
   - **Project ID**: `3e0cbdbb-59e5-4a6e-bf4c-c429f8082895`
   - **API Key**: `e73d4f60-0fdd-11f1-96ec-0d5788d52ee2`
4. The credentials are stored in Chatwoot's `integrations_hooks` table
5. The middleware service automatically picks them up within 5 minutes (or immediately on next webhook)
6. To change projects, the admin disconnects and reconnects with new credentials
7. No server restart or SSH access required

### Data Flow

```
Chatwoot DB (integrations_hooks)
    |
    | settings: { base_url, project_id, api_key }
    |
    v
Middleware (hook-settings.js) -- fetches via Chatwoot API, caches 5 min
    |
    v
OneUptime API client (oneuptime.js) -- uses dynamic credentials
    |
    v
OneUptime Instance
```
