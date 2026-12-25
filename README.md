# LibreChat AI Workspace (librechat-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for LibreChat.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/status` probes the configured upstream LibreChat
  `/api/health` endpoint (default `http://127.0.0.1:3080`).
- **Webhook bridge**: `POST /v2/proxy/librechat-sso/api/webhook` normalizes LibreChat event payloads
  (`type`/`action` or `event` strings; `message`/`conversation`/`agent`/`user`/`data` blocks):
  - messages: `message-created`/`message-updated` (low), `message-deleted`/`message-event` (medium),
    `message-error` (high)
  - conversations: `conversation-created`/`conversation-updated` (low), `conversation-deleted`/`conversation-event` (medium)
  - agents / tools: `agent-created`/`agent-updated` (low), `agent-deleted` (medium), `agent-error` (high)
  - users / auth: `user-created`/`user-updated` (medium), `user-deleted`/`login-failed` (high),
    `login-success` (low)
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=librechat-sso --name="LibreChat AI Workspace" \
  --adapter=librechat --upstream=http://127.0.0.1:3080 \
  --repo=https://github.com/yv-meng/librechat-sso --version=1.0.0
python3 test_deb_local.py librechat-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/librechat-sso.sock` | TOS platform proxy |
| `/usr/local/librechat-sso/data`, `logs` | config + audit logs |
| system user/group `librechat-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
