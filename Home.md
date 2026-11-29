# AgentOS Studio

AgentOS Studio is the native control plane for a multi-agent engineering fleet. It is one Tauri v2 desktop app with a Rust backend and a React frontend, and the same binary runs as the `agentos-hub` MCP server with `--mcp-stdio`.

## Documentation

- [README](https://github.com/konethegreat/agentos-studio#readme): what the app does and what changed in each release.
- [docs/ARCHITECTURE.md](https://github.com/konethegreat/agentos-studio/blob/main/docs/ARCHITECTURE.md): modules, the store and the scheduler.
- [docs/AUTOMATIONS.md](https://github.com/konethegreat/agentos-studio/blob/main/docs/AUTOMATIONS.md): missions, automation and the orchestrator pass.
- [docs/UPDATER.md](https://github.com/konethegreat/agentos-studio/blob/main/docs/UPDATER.md): releases, the updater feed and rollback.
- [Releases](https://github.com/konethegreat/agentos-studio/releases): installers for Windows, macOS and Linux, SHA-256 checksums and `latest.json`.

## Reporting

- Bugs and feature requests use the issue forms.
- Security reports follow [SECURITY.md](https://github.com/konethegreat/agentos-studio/blob/main/SECURITY.md) and never go in a public issue.
- Questions, show and tell and ideas go to Discussions.