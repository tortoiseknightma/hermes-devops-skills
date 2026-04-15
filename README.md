# Hermes DevOps Skills

A collection of DevOps skills for [Hermes Agent](https://github.com/hermes-agent). These skills provide command-line tools and APIs for common DevOps tasks.

## Skills Included

### 1. Seafile CLI & API Skill (`seafile-cli`)
**Description**: Manage Seafile cloud storage via CLI and API - sync, download, upload, and share files for personal cloud and data synchronization.

**Features**:
- Seafile client synchronization (seaf-cli)
- REST API integration for file operations
- Library management and file search
- Download, upload, and sharing workflows
- Configuration and troubleshooting guide

**Tags**: `Seafile`, `Cloud-Storage`, `File-Sync`, `CLI`, `API`, `Backup`, `Sharing`

### 2. Feishu Gateway Setup Skill (`feishu-gateway-setup`)
**Description**: Setup and troubleshoot Hermes Feishu/Lark gateway integration for messaging and notifications.

**Features**:
- Feishu/Lark app configuration
- WebSocket connection setup
- Message sending and receiving
- Webhook integration
- Troubleshooting common issues

**Tags**: `Feishu`, `Lark`, `Messaging`, `Gateway`, `WebSocket`, `Notifications`

### 3. Webhook Subscriptions Skill (`webhook-subscriptions`)
**Description**: Create and manage webhook subscriptions for event-driven automation and integrations.

**Features**:
- Webhook endpoint setup
- Event subscription management
- Payload handling and validation
- Security and authentication
- Testing and debugging tools

**Tags**: `Webhooks`, `Events`, `Automation`, `Integration`, `REST-API`

## Installation

1. Clone this repository:
```bash
git clone https://github.com/your-username/hermes-devops-skills.git
```

2. Copy the skills to your Hermes skills directory:
```bash
cp -r devops/* ~/.hermes/skills/devops/
```

3. Or symlink for development:
```bash
ln -s $(pwd)/devops/* ~/.hermes/skills/devops/
```

## Usage

Each skill follows the Hermes skill format with a `SKILL.md` file containing:
- Skill metadata (name, description, version)
- Quick reference guide
- Detailed usage instructions
- Common workflows
- Troubleshooting section

### Example: Using Seafile CLI
```bash
# List remote libraries
seaf-cli list-remote -s https://box.nju.edu.cn -u <user> -T <token>

# Search for files
curl -s "https://box.nju.edu.cn/api2/search/?q=keyword" \
  -H "Authorization: Token <token>"
```

## Skill Structure

Each skill directory contains:
- `SKILL.md` - Main skill documentation
- Optional: `scripts/`, `templates/`, `examples/`

## Contributing

1. Follow the existing skill format
2. Include comprehensive documentation
3. Add practical examples and workflows
4. Test all commands and APIs
5. Update this README when adding new skills

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Related Projects

- [Hermes Agent](https://github.com/hermes-agent) - The AI agent framework
- [Vibe Coding Tutor](https://github.com/tortoiseknightma/vibe-coding-tutor) - Learning resources for AI-assisted coding

## Support

For issues with these skills, please open an issue in this repository.
For Hermes Agent issues, use the main Hermes repository.