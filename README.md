# Hermes + OpenClaw Architecture Demo

## Overview

This repository demonstrates the **Hermes Agent + OpenClaw** dual-agent architecture — a modular AI system where Hermes provides the reasoning brain and OpenClaw provides the hands (MCP tool execution).

## Architecture

```
┌─────────────────────────────────────────────────┐
│                   User Request                   │
└──────────────────────┬──────────────────────────┘
                       │
              ┌────────▼────────┐
              │  Hermes Agent   │
              │  (Brain/LLM)    │
              │                 │
              │  • Reasoning    │
              │  • Planning     │
              │  • Memory       │
              │  • Skills       │
              └────────┬────────┘
                       │  MCP Protocol
              ┌────────▼────────┐
              │  OpenClaw MCP   │
              │  (Tool Server)  │
              │                 │
              │  • Terminal     │
              │  • File I/O     │
              │  • Browser      │
              │  • Web Search   │
              │  • GitHub       │
              │  • Custom Tools │
              └─────────────────┘
```

## How It Works

1. **Hermes Agent** receives a user message, builds a plan, and decides which tools to call.
2. Tool calls are dispatched via the **Model Context Protocol (MCP)** to OpenClaw or built-in tool handlers.
3. **OpenClaw** executes the tools (terminal commands, file operations, web requests, etc.) and returns structured results.
4. **Hermes** interprets the results, updates its plan, and either calls more tools or responds to the user.

## Key Components

| Component | Role |
|-----------|------|
| **Hermes Agent** | LLM-powered reasoning, conversation memory, skill management, prompt assembly |
| **OpenClaw MCP Server** | Tool execution layer — terminal, files, browser, search, GitHub, and extensible custom tools |
| **MCP Protocol** | Standardized JSON-RPC transport between brain and tools |
| **Skills System** | Reusable procedural knowledge loaded on-demand from `~/.hermes/skills/` |
| **Persistent Memory** | Cross-session user profile and environment facts |
| **Cron Scheduler** | Autonomous scheduled tasks with delivery to Telegram, Discord, Slack, etc. |

## Deployment

This architecture runs on **Brev** or **Omnistation** cloud instances:

```bash
# Start Hermes Agent with OpenClaw MCP backend
hermes --mcp-server openclaw

# Or run as a gateway serving Telegram/Discord/Slack
hermes gateway --platform telegram
```

## License

MIT
