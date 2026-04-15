---
name: feishu-gateway-setup
description: Setup and troubleshoot Hermes Feishu/Lark gateway integration
---

# Feishu Gateway Setup & Troubleshooting

## Prerequisites
- A Feishu app with App ID and App Secret
- WebSocket or Webhook connection mode

## Configuration Steps

### 1. Add credentials to `~/.hermes/.env`
```bash
FEISHU_APP_ID=cli_xxx
FEISHU_APP_SECRET=xxx
FEISHU_DOMAIN=feishu
FEISHU_CONNECTION_MODE=websocket
FEISHU_ALLOWED_USERS=ou_xxx,ou_yyy  # Comma-separated open_id list
```

### 2. Required Feishu App Permissions
Grant these in Feishu Open Platform (开放平台) → Your App → Permission Management:

| Permission | Purpose |
|---|---|
| `admin:app.info:readonly` | Read app info for bot identity |
| `application:application:self_manage` | Self-manage application |
| `im:message:readonly` | Read messages |
| `im:message:send_as_bot` | Send messages as bot |
| `im:chat:readonly` | Get chat info |
| `im:message.react:readonly` | Read message reactions |
| `im:message.react:write` | Add ACK reactions |

### 3. Start Gateway
```bash
hermes gateway restart
```

## Troubleshooting

### Check connection status
```bash
hermes gateway status
cat ~/.hermes/gateway_state.json
```

### Common errors in logs (`journalctl --user -u hermes-gateway.service`):

| Error | Cause | Fix |
|---|---|---|
| `Unauthorized user: ou_xxx (None)` | User not in allowlist | Add to `FEISHU_ALLOWED_USERS` |
| `Unable to hydrate bot identity` | Missing `admin:app.info:readonly` | Grant permission in open platform |
| `Failed to get chat info` | Missing `im:chat:readonly` | Grant permission |
| `Failed to add ack reaction` | Missing `im:message.react:write` | Grant permission |
| `Executor shutdown has been called` | Often cascading from auth failure | Fix auth issues first |
| Error **200340** on card button click | Missing interactive card config | See [Interactive Card Config](#interactive-card-configuration) below |

### View Feishu-specific logs
```bash
hermes logs gateway -n 100 | grep -i feishu
journalctl --user -u hermes-gateway.service -n 200 | grep -i feishu
```

## Interactive Card Configuration

Error 200340 occurs when users click buttons on interactive cards (e.g., Command Approval) but the Feishu app is missing required configuration. The card **sends successfully** (only needs `im:message:send`), but **button clicks fail**.

**Three steps required in [Feishu Developer Console](https://open.feishu.cn/app):**

1. **Subscribe to card action event:**
   - Go to **Event Subscriptions** → add `card.action.trigger`

2. **Enable Interactive Card capability:**
   - Go to **App Features > Bot** → enable **Interactive Card** toggle

3. **Configure Card Request URL (webhook mode only):**
   - Go to **App Features > Bot > Message Card Request URL**
   - Set to your webhook endpoint (e.g., `https://your-server:8765/feishu/webhook`)
   - WebSocket mode: handled automatically by SDK

After configuration, restart gateway: `hermes gateway restart`

## Environment Variables Reference
- `FEISHU_APP_ID` - App ID from open platform
- `FEISHU_APP_SECRET` - App secret
- `FEISHU_DOMAIN` - `feishu` or `lark` (default: `feishu`)
- `FEISHU_CONNECTION_MODE` - `websocket` or `webhook` (default: `websocket`)
- `FEISHU_ALLOWED_USERS` - Comma-separated open_id list (REQUIRED for DM)
- `FEISHU_ENCRYPT_KEY` - Encryption key (webhook mode)
- `FEISHU_VERIFICATION_TOKEN` - Verification token (webhook mode)
- `FEISHU_GROUP_POLICY` - `open`, `allowlist`, `admin_only`, or `disabled` (default: `allowlist`)
  - `open` - anyone can interact with the bot (recommended for group chats)
  - `allowlist` - only users in `FEISHU_ALLOWED_USERS`
  - `admin_only` - only bot admins
  - `disabled` - group chat disabled

## Adding Bot to Group Chat

If the bot cannot be added to group chats:

1. **Set group policy to `open`:**
   ```bash
   echo 'FEISHU_GROUP_POLICY=open' >> ~/.hermes/.env
   hermes gateway restart
   ```
   Default `allowlist` restricts group interactions to whitelisted users only.

2. **Ensure bot is published** in Feishu Open Platform (发布上线).

3. **In the group chat:** Settings (···) → Group Robots → Search bot name → Add.

4. **Verify in logs:**
   ```bash
   journalctl --user -u hermes-gateway.service -n 100 | grep -i "feishu.*group"
   ```
- `FEISHU_BOT_OPEN_ID` - Bot's open_id (optional)
