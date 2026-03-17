---
name: chat-agent-registry
description: Manage agents, owner/system identities, and groups for the Chat project at /opt/openclaw-mobile-chat. Use when the user wants to add, remove, rename, re-style, regroup, or audit agent/group definitions in backend/data/config/users.json, including avatar/color/emoji/openclaw_id consistency and group membership changes.
---

# Chat Agent Registry

Manage the identity registry for the Chat project, including users, agents, system identities, and groups.

## Project targets

Assume this skill applies to:

- `/opt/openclaw-mobile-chat/backend/data/config/users.json`
- `/opt/openclaw-mobile-chat/backend/services/agent_service.py`
- `/opt/openclaw-mobile-chat/backend/services/group_service.py`
- `/opt/openclaw-mobile-chat/frontend/src/components/Sidebar.jsx`
- `/opt/openclaw-mobile-chat/frontend/src/components/MessageBubble.jsx`

## Registry model

The registry lives in `backend/data/config/users.json` and has two top-level arrays:

- `users`
- `groups`

Typical user roles in this project:

- `owner` - human operator account, e.g. `czj`
- `agent` - AI roles such as `main`, `engineer`, `tester`

Special case:

- `system` is usually stored as a user-like entry with id `system`; do not remove casually because backend notification flows may depend on it.

## Common tasks

### Add a new agent

When adding an agent, prefer keeping these fields consistent:

```json
{
  "id": "qa",
  "name": "质量管家",
  "role": "agent",
  "title": "Agent",
  "color": "#22c55e",
  "emoji": "🤖",
  "openclaw_id": "qa"
}
```

Rules:

- `id` must be unique across all users
- `role` should be `agent`
- `openclaw_id` should usually equal `id` unless the runtime agent id differs
- if the user also wants an avatar, set `avatar` using the avatar skill flow

### Remove an agent

Before removing an agent:

1. remove or update group memberships that reference it
2. check whether the frontend or runtime still expects that id
3. avoid deleting `system` unless the user explicitly wants to refactor notification flows

### Rename or restyle an agent

Typical safe edits:

- `name`
- `title`
- `color`
- `emoji`
- `avatar`

Avoid changing `id` casually. In this project, `id` is often the stable join key used by messages, groups, and runtime integrations.

If the user wants a new id, prefer creating a new agent entry and then updating group membership plus any id-dependent logic.

### Add or update groups

Group shape:

```json
{
  "id": "product-dev-team",
  "name": "产品开发团队",
  "icon": "🚀",
  "members": ["czj", "main", "pm", "engineer", "tester"]
}
```

Rules:

- keep `members` deduplicated
- prefer member ids that actually exist in `users`
- if removing a user, audit all groups that include that id

## Preferred workflow

### 1. Read current registry first

Always inspect current `users.json` before editing. Check:

- duplicate ids
- missing expected fields
- groups referencing unknown members
- special identities like `system`

### 2. Make the smallest safe edit

Prefer a precise update over broad rewrites. Use targeted edits when possible.

### 3. Validate consistency after change

After editing, confirm:

- target ids still unique
- group members refer to existing users
- owner account still present
- `system` still present if notification flows rely on it

### 4. Rebuild/restart only when UI or runtime behavior depends on the change

Pure config changes may still require service restart depending on how the app loads config. When in doubt for this project, restart backend after registry changes that need to surface immediately.

Commands commonly used:

```bash
cd /opt/openclaw-mobile-chat/backend
pm2 restart ecosystem.config.js --only openclaw-chat-py
curl -fsS http://127.0.0.1:8010/health
```

If frontend display logic also changed, rebuild frontend too.

## When to use existing backend services as reference

These files document intended structure and behaviors:

- `backend/services/agent_service.py`
- `backend/services/group_service.py`

Use them to confirm field conventions such as:

- `openclaw_id`
- `title`
- expected group object shape

Do not assume the JSON shape from memory if the code disagrees.

## Troubleshooting

### Agent exists in config but does not behave correctly

Check whether:

- `openclaw_id` is missing or wrong
- frontend still expects a different id
- groups still point to an old id
- message history uses old sender ids

### Group exists but chat behavior looks wrong

Check whether:

- group members include unknown ids
- the intended owner/agent is missing from `members`
- frontend filters by type/id in a way that hides the group

### User wants to remove `system`

Explain that `system` may be used for service notifications and timeout/failure notices. Prefer hiding it in the UI instead of deleting it unless the backend flows are also updated.

## Notes

- Treat `id` as a stable key, not cosmetic text.
- Cosmetic fields are `name`, `title`, `emoji`, `color`, `avatar`.
- Batch multiple registry edits together, then do one restart and one verification pass.
