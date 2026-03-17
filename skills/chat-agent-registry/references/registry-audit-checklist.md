# Registry Audit Checklist

Use after changing `backend/data/config/users.json`.

## Users

- Every `id` is unique
- Every `agent` has `role: agent`
- `owner` account still exists
- `system` was not removed unintentionally
- Cosmetic fields are reasonable: `name`, `emoji`, `color`, optional `avatar`
- `openclaw_id` matches intended runtime id when present

## Groups

- Every group `id` is unique
- Every member id exists in `users`
- No duplicate members in a group
- Group icon/name still make sense after membership changes

## After edit

- If runtime behavior depends on fresh config, restart backend
- Verify `/health`
- Spot check one affected DM/group in the UI
