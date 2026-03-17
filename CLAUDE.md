# Remote Control Setup

This repository is configured for Claude Code remote control sessions.

## Remote Control

To start a remote control session from this project:

```bash
# Dedicated remote control server
claude remote-control

# Interactive session with remote control enabled
claude --remote-control

# With a custom session name
claude remote-control --name "My Project"
```

### Connecting from Another Device

1. Copy the session URL shown in your terminal into any browser
2. Or press spacebar to show a QR code and scan with your phone
3. Or find the session at claude.ai/code or in the Claude mobile app

### Enabling Remote Control by Default

To automatically enable remote control for all sessions, run `/config` inside Claude Code and set **Enable Remote Control for all sessions** to `true`.
