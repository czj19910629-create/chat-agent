# Surface Audit Map

Use this map when the user says a field or behavior is inconsistent across the Chat UI.

## Identity surfaces

- `frontend/src/components/MessageBubble.jsx` - sender avatar/name in message list
- `frontend/src/components/Sidebar.jsx` - conversation avatar/name in left sidebar
- `frontend/src/App.jsx` - top-right current user chip/avatar
- `frontend/src/components/LoginScreen.jsx` - login user/member picker
- `frontend/src/components/VoiceCall.jsx` - voice-call avatars/messages
- `frontend/src/components/VoiceOverlay.jsx` - floating voice UI and speaker tiles
- `frontend/src/components/DashboardPanel.jsx` - dashboard avatars/cards

## Backend sources

- `backend/routers/auth.py` - current user and login payload
- `backend/routers/members.py` - member list payload
- `backend/routers/chat.py` - conversation and message payloads
- `backend/models/user.py` - user schema

## Typical field contracts

- avatar: `avatar` or `avatar_url`
- name label: `display_name` or `name`
- system notice: message `type === "system"`
