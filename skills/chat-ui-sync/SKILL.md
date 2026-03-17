---
name: chat-ui-sync
description: Diagnose and fix UI/data mismatches in the Chat project at /opt/openclaw-mobile-chat. Use when backend fields exist but are not rendered in the frontend, when message bubbles, sidebar, topbar, voice UI, or system notices behave inconsistently, or when a user asks to keep multiple UI surfaces in sync after a feature/config change.
---

# Chat UI Sync

Keep the Chat project's frontend surfaces aligned with backend data and configuration.

## What this skill is for

Use this skill when the user says things like:

- "为什么这里没显示"
- "左边和消息区不一致"
- "右上角头像没同步"
- "后端有这个字段，但前端没用上"
- "system 不想像普通 agent 一样显示"
- "这个改动要让所有页面一起生效"

## Project targets

Assume this skill applies to:

- `/opt/openclaw-mobile-chat/frontend/src/App.jsx`
- `/opt/openclaw-mobile-chat/frontend/src/components/Sidebar.jsx`
- `/opt/openclaw-mobile-chat/frontend/src/components/MessageBubble.jsx`
- `/opt/openclaw-mobile-chat/frontend/src/components/ChatWindow.jsx`
- `/opt/openclaw-mobile-chat/frontend/src/components/VoiceCall.jsx`
- `/opt/openclaw-mobile-chat/frontend/src/components/VoiceOverlay.jsx`
- `/opt/openclaw-mobile-chat/backend/routers/auth.py`
- `/opt/openclaw-mobile-chat/backend/routers/members.py`
- `/opt/openclaw-mobile-chat/backend/routers/chat.py`
- `/opt/openclaw-mobile-chat/backend/models/user.py`

## Core workflow

### 1. Verify the backend actually returns the field

Before editing frontend, confirm the field exists in API responses or model definitions.

Typical places:

- `backend/routers/auth.py` for current user/login payloads
- `backend/routers/members.py` for members list payloads
- `backend/routers/chat.py` for conversations/messages
- `backend/models/*.py` for schema definitions

Do not assume the frontend bug is the backend if the API already returns the field.

### 2. Identify every frontend surface that should consume the field

For a single concept like avatar, display name, or system-message handling, inspect all relevant surfaces.

Examples from this project:

- message bubble
- left sidebar conversation item
- top-right current user chip
- login screen
- voice UI tiles/messages
- dashboard/presence widgets

A fix in only one component often leaves the product feeling broken elsewhere.

### 3. Standardize rendering behavior

For image-based avatars, preferred behavior is:

- read `avatar || avatar_url`
- render image when present
- fallback to first-letter avatar on error or absence

For names, preferred behavior is:

- read `display_name || name`

For system notices, preferred behavior is:

- treat `type === "system"` specially
- do not blindly render system entries as normal human/agent messages if product intent is announcement-style UI

## Important sync patterns

### Avatar sync pattern

Use this pattern anywhere a user/agent identity is shown:

```jsx
const avatar = entity.avatar || entity.avatar_url || null
```

Then render image-first with local error state and letter fallback.

### Name sync pattern

Use this pattern for labels:

```jsx
const label = entity.display_name || entity.name || '未命名'
```

### Sidebar private-conversation fallback

If the conversation object lacks avatar data, try resolving the other participant from a members list and reuse that avatar.

This is especially useful for DMs where the conversation payload is thinner than the members payload.

### System message separation

In this project, `system` can be both:

- an identity in config (`id: system`)
- a message type (`type: system`)

Do not conflate them.

Typical safe behavior:

- keep backend notification flow intact
- render system notices in dedicated announcement UI
- optionally hide the `system` identity from ordinary people/agent listings if requested

## High-value places to audit

When the user asks for UI consistency, start with these files:

- `frontend/src/components/MessageBubble.jsx`
- `frontend/src/components/Sidebar.jsx`
- `frontend/src/App.jsx`

Then extend to:

- `frontend/src/components/LoginScreen.jsx`
- `frontend/src/components/VoiceCall.jsx`
- `frontend/src/components/VoiceOverlay.jsx`
- `frontend/src/components/DashboardPanel.jsx`

## Build and verify

After frontend changes:

```bash
cd /opt/openclaw-mobile-chat/frontend
npm run build

cd /opt/openclaw-mobile-chat/backend
pm2 restart ecosystem.config.js --only openclaw-chat-py
curl -fsS http://127.0.0.1:8010/health
```

Then verify the exact surfaces mentioned by the user.

## Troubleshooting

### Backend has the field but UI still does not show it

Check whether the component is still hard-coded to a letter avatar / plain text / old fallback path.

### One surface updates, another does not

Search all frontend components for the field name and related fallback patterns. This project commonly duplicates identity rendering logic across multiple components.

### User still sees old result after correct code change

Likely browser cache or stale JS bundle. Rebuild, restart, then ask for hard refresh.

### `system` feels duplicated or weird in UI

Check whether both of these are being shown:

- `system` as a registry identity
- `type: system` messages as notice pills

Often the right fix is UI filtering, not deleting backend support.

## Notes

- Prefer one consistent rendering contract across all identity surfaces.
- When multiple components duplicate the same logic, patch all relevant ones in one pass.
- Report clearly which surfaces were updated, not just which file changed.
