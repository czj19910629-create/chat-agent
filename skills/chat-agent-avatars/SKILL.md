---
name: chat-agent-avatars
description: Configure and maintain agent/user avatars for the Chat project at /opt/openclaw-mobile-chat. Use when the user wants to set, replace, batch import, or troubleshoot avatars for agents, the owner account, sidebar conversations, topbar user info, or system notification identities in this project.
---

# Chat Agent Avatars

Configure avatar images for the Chat project and make them show up consistently in message bubbles, the left sidebar, and the top-right current-user area.

## Project targets

Assume this skill applies to the Chat project at:

- `/opt/openclaw-mobile-chat/backend/data/config/users.json`
- `/opt/openclaw-mobile-chat/frontend/public/assets/avatars/`
- `/opt/openclaw-mobile-chat/frontend/src/components/MessageBubble.jsx`
- `/opt/openclaw-mobile-chat/frontend/src/components/Sidebar.jsx`
- `/opt/openclaw-mobile-chat/frontend/src/App.jsx`
- `/opt/openclaw-mobile-chat/backend/ecosystem.config.js`

## Workflow

### 1. Map the requested image to the target identity

Identify which user/agent the image belongs to.

Common ids in this project:

- `czj` - owner
- `main`
- `health`
- `trader`
- `coach`
- `ops`
- `engineer`
- `sales`
- `cfo`
- `pm`
- `designer`
- `tester`
- `risk`
- `system`

If the user uploads several images, map each one explicitly before editing config.

### 2. Store the image in the persistent avatar directory

Do **not** rely on temporary external URLs when a local image is available.

Preferred destination:

- `/opt/openclaw-mobile-chat/frontend/public/assets/avatars/<id>.<ext>`

Why:

- Vite copies `public/` into build output
- final runtime path stays stable as `/assets/avatars/<id>.<ext>`
- survives future frontend rebuilds

Recommended naming:

- `main.webp`
- `tester.jpg`
- `czj.jpg`
- `system.jpg`

### 3. Update backend user config

Edit `/opt/openclaw-mobile-chat/backend/data/config/users.json` and set:

```json
"avatar": "/assets/avatars/<file>"
```

Example:

```json
{
  "id": "tester",
  "name": "测试员",
  "role": "agent",
  "avatar": "/assets/avatars/tester.jpg",
  "color": "#10b981",
  "emoji": "🤖"
}
```

Keep the rest of the object unchanged unless the user asked for more.

### 4. Ensure frontend renders avatars in all key surfaces

Check these places.

#### Message bubbles

`frontend/src/components/MessageBubble.jsx`

Expected behavior:

- read `sender.avatar || sender.avatar_url`
- render `<img>` when present
- on image error, fall back to letter avatar

#### Left sidebar conversation list

`frontend/src/components/Sidebar.jsx`

Expected behavior:

- read `conv.avatar || conv.avatar_url` first
- if private conversation lacks avatar, try resolving from `members` using the other participant id
- on image error, fall back to letter avatar

#### Top-right current user area

`frontend/src/App.jsx`

Expected behavior:

- read `currentUser.avatar || currentUser.avatar_url`
- on image error, fall back to first letter

## Build and reload

After changing avatars or avatar-rendering logic:

1. build frontend
2. restart backend service
3. verify health

Commands used in this project:

```bash
cd /opt/openclaw-mobile-chat/frontend
npm run build

cd /opt/openclaw-mobile-chat/backend
pm2 restart ecosystem.config.js --only openclaw-chat-py
curl -fsS http://127.0.0.1:8010/health
```

## Verification checklist

Confirm these if relevant to the user request:

- message bubble avatar changed
- left sidebar avatar changed
- top-right current-user avatar changed
- system notification avatar changed if `system` was edited
- no broken-image icon appears
- `/health` returns ok after restart

## Troubleshooting

### Avatar shows in one place but not another

Check whether that surface still uses a hard-coded letter avatar instead of image-first logic.

### Avatar disappears after rebuild

The file was probably copied into `frontend/dist/assets/avatars/` only.

Fix by moving/copying it into:

- `frontend/public/assets/avatars/`

Then rebuild.

### Right image path but UI still shows old avatar

Likely browser cache. Ask the user to hard refresh after confirming build + restart succeeded.

### `system` appears as a normal agent and feels odd

Do not delete `system` blindly. The backend uses it for service/system notifications. Hide it in the UI if needed, but keep the identity if notification flows depend on it.

## Notes

- Prefer local project assets over unstable external hotlinks.
- External links are acceptable for quick tests, but convert to local project assets for final use.
- If the user asks to batch-configure many avatars, serialize config edits carefully and do one build/restart at the end.
