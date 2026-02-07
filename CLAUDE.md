# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

OpenClaw is a personal AI assistant gateway that routes messages between multiple messaging platforms (WhatsApp, Telegram, Discord, Slack, Signal, iMessage, etc.) and AI agents powered by LLMs. It's built as a TypeScript monorepo with native mobile apps (iOS/Android/macOS) and an extensible plugin system.

## Essential Commands

### Development Setup

```bash
# Install dependencies (prefer pnpm)
pnpm install

# Build UI and compile TypeScript
pnpm ui:build
pnpm build

# Development mode (auto-reload on changes)
pnpm dev

# Run CLI in development
pnpm openclaw [command]
```

### Testing

```bash
# Run all tests
pnpm test

# Run with coverage (70% threshold required)
pnpm test:coverage

# Run specific test suites
pnpm test:e2e          # End-to-end tests
pnpm test:live         # Live provider tests (requires real API keys)
pnpm test:docker:all   # Full Docker test suite

# Watch mode for development
pnpm test:watch
```

### Linting and Formatting

```bash
# Check formatting and linting (run before commits)
pnpm check

# Auto-fix formatting issues
pnpm format:fix

# Auto-fix linting issues
pnpm lint:fix
```

### Running OpenClaw

```bash
# Onboard new installation (recommended)
openclaw onboard --install-daemon

# Start gateway server
openclaw gateway --port 18789 --verbose

# Send a message
openclaw message send --to +1234567890 --message "Hello"

# Talk to the agent
openclaw agent --message "Your question here" --thinking high

# Run gateway in dev mode (skips channel initialization)
pnpm gateway:dev
```

### Documentation

```bash
# Run docs dev server
pnpm docs:dev

# Check for broken links
pnpm docs:build
```

## Architecture

### Core Components

- **Gateway** (`src/gateway/`): Central message routing and orchestration hub. Runs HTTP/WebSocket server, manages channels, sessions, and agent execution.

- **Agents** (`src/agents/`): Manages Pi agent execution and model provider orchestration (Anthropic, OpenAI, Google, etc.). Handles authentication profiles, model configuration, and tool injection.

- **Channels** (`src/channels/`, `src/[channel-name]/`): Abstraction layer for messaging platforms. Core channels include Telegram, Discord, Slack, Signal, iMessage, and WhatsApp. Extension channels in `extensions/`.

- **Routing** (`src/routing/`): Maps incoming messages to agents using session keys and bindings. Supports per-user, per-group, per-guild, and per-account targeting.

- **Plugin System** (`src/plugins/`, `src/plugin-sdk/`): Extensibility framework for channel plugins, service plugins, memory backends, and custom tools.

- **Configuration** (`src/config/`): Centralized Zod-based configuration with hot-reload support. Manages provider configs, channel settings, and agent bindings.

### Project Structure

```
src/
├── cli/              # CLI command structure (Commander.js)
├── commands/         # Individual CLI commands
├── gateway/          # Gateway server, routing, HTTP/WS handlers
├── agents/           # Pi agent integration, model providers
├── channels/         # Unified channel abstraction
├── [channel-name]/   # Core channel implementations (telegram, discord, etc.)
├── routing/          # Message-to-agent routing logic
├── config/           # Configuration loading and validation
├── memory/           # Chat history and conversation state
├── providers/        # LLM provider integrations
├── hooks/            # Webhook/event handling
├── media/            # Media processing and file handling
├── browser/          # Headless browser control (Playwright)
├── infra/            # Infrastructure utilities
└── plugin-sdk/       # Public SDK for plugin developers

apps/                 # Native mobile apps (iOS, Android, macOS)
extensions/           # Channel and service plugins (workspace packages)
ui/                   # Web control panel (separate build)
docs/                 # Mintlify documentation
```

### Monorepo Organization

- **Workspace**: pnpm monorepo with root, `ui/`, `packages/*`, `extensions/*`
- **Extensions**: Channel plugins and services in separate packages
- **Apps**: Platform-specific native code (not shared TypeScript)
- **Build**: TypeScript compiled to ESM in `dist/` via tsdown

### Message Flow

1. Inbound message arrives on a channel (e.g., Telegram)
2. Channel normalizes message to OpenClaw format
3. Routing resolves session key (e.g., `agent:alice:telegram:user:123`)
4. Gateway loads agent config, model profile, and chat history
5. Pi agent executes with tools, system prompt, and credentials
6. Agent response assembled and sent back through channel
7. Chat history persisted and metrics updated

## Development Guidelines

### Code Style

- TypeScript (strict mode, ESM)
- Formatting/linting via Oxlint and Oxfmt
- Keep files under ~500-700 LOC when feasible
- Add brief comments for non-obvious logic
- Use existing patterns for CLI options and dependency injection

### Plugin Development

- Plugin dependencies go in extension `package.json`, not root
- Runtime dependencies must be in `dependencies`, not `devDependencies`
- Avoid `workspace:*` in `dependencies` (breaks npm install)
- Use `openclaw` in `peerDependencies` or `devDependencies`

### Testing Requirements

- Framework: Vitest with V8 coverage
- Thresholds: 70% lines/functions/statements/branches
- Tests colocated with source as `*.test.ts`
- E2E tests as `*.e2e.test.ts`
- Live tests require real API keys: `CLAWDBOT_LIVE_TEST=1`

### Commits and PRs

- Always create a new branch for feature work and bug fixes
- Group related changes; avoid bundling unrelated refactors
- Follow concise, action-oriented commit messages
- Run `pnpm check && pnpm test` before pushing
- Add changelog entry for user-facing changes (include PR # and thanks)

## Special Notes

### Channels

When refactoring shared logic (routing, allowlists, pairing, command gating), consider **all** built-in and extension channels:
- Core: Telegram, Discord, Slack, Signal, iMessage, WhatsApp (web)
- Extensions: BlueBubbles, Matrix, Microsoft Teams, Zalo, Google Chat, Line, Feishu, Twitch, etc.

### Documentation (Mintlify)

- Internal doc links: root-relative, no `.md`/`.mdx` (e.g., `[Config](/configuration)`)
- Avoid em dashes and apostrophes in headings (breaks Mintlify anchors)
- Content must be generic: no personal device names/hostnames/paths
- i18n: `docs/zh-CN/**` is auto-generated; update English docs first

### Runtime Requirements

- Node.js 22+ (required baseline)
- Bun also supported for TypeScript execution
- Keep both Node and Bun paths working

### macOS Development

- Gateway runs as menubar app (no separate LaunchAgent)
- Restart via OpenClaw Mac app or `scripts/restart-mac.sh`
- View logs: `./scripts/clawlog.sh`
- SwiftUI: prefer `Observation` framework over `ObservableObject`

### Multi-Agent Safety

- Do not create/apply/drop git stash entries unless requested
- Do not switch branches unless explicitly requested
- Do not modify git worktrees unless requested
- Focus on your changes when committing; avoid staging unrelated work

## Additional Resources

For more detailed development guidelines, see:
- `AGENTS.md` - Comprehensive agent-specific development notes and repository guidelines
- `CONTRIBUTING.md` - How to contribute, PR guidelines, and maintainer info
- `docs/testing.md` - Full testing documentation
- `docs/reference/RELEASING.md` - Release process and checklist
