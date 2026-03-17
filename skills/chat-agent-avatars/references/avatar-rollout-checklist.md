# Avatar Rollout Checklist

Use this checklist when doing bulk avatar updates for the Chat project.

## Before editing

- Confirm target ids
- Confirm source images exist
- Prefer square images when possible
- Prefer stable local files over external URLs

## Files to touch

- `backend/data/config/users.json`
- `frontend/public/assets/avatars/`
- optionally `frontend/src/components/MessageBubble.jsx`
- optionally `frontend/src/components/Sidebar.jsx`
- optionally `frontend/src/App.jsx`

## Bulk rollout pattern

1. Copy all images into `frontend/public/assets/avatars/`
2. Update all `avatar` fields in `users.json`
3. Build frontend once
4. Restart backend once
5. Verify `/health`
6. Ask user to refresh and check sidebar / bubbles / topbar

## Recommended reply summary

- Which ids were updated
- Which files were created
- Whether build passed
- Whether restart passed
- Any remaining outliers, e.g. one user still on external URL
