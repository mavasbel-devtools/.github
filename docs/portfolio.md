# mavasbel-devtools

Developer tooling: opencode plugins, LLM proxy, and host utilities.

Status: tooling organization — profile index only, no install.

## Repositories

| Repository | Style | What |
| :--- | :--- | :--- |
| [accounts-proxy](https://github.com/mavasbel-devtools/accounts-proxy) | A (flagship) | Local LLM proxy exposing standard endpoints on 127.0.0.1 for Anthropic, OpenAI, Gemini, and OpenRouter |
| [opencode-session-manager](https://github.com/mavasbel-devtools/opencode-session-manager) | A (flagship) | Tools for working with OpenCode sessions: TUI browser, Magic Context sync, and offline compaction |
| [agent-harness](https://github.com/mavasbel-devtools/agent-harness) | B (tool) | OpenCode agent harness: skills, templates, profiles and validation tooling |
| [opencode](https://github.com/mavasbel-devtools/opencode) | B (fork) | Fork of [anomalyco/opencode](https://github.com/anomalyco/opencode), branch `dev`. |
| [puppeteer](https://github.com/mavasbel-devtools/puppeteer) | B (fork) | Fork of [puppeteer/puppeteer](https://github.com/puppeteer/puppeteer). |
| [opencode-magic-context-patches](https://github.com/mavasbel-devtools/opencode-magic-context-patches) | B (archived) | Auditable, re-runnable local patches for the Magic Context plugin OpenCode installs: checksum-verified apply/undo, backups, an audit log, and a systemd watch that notifies when an update needs re-patching |
| [usb-sleep-guard](https://github.com/mavasbel-devtools/usb-sleep-guard) | B (tool) | systemd-sleep hook that unbinds rtw88 USB Wi-Fi interfaces across sleep so their re-probe cannot hang hibernation; root-cause evidence and test kit |
| [host-integrity-audit](https://github.com/mavasbel-devtools/host-integrity-audit) | B (tool) | hostaudit: checks a Debian or Kali host for installed files that differ from what their publishers signed |
| [opencode-claude-auth](https://github.com/mavasbel-devtools/opencode-claude-auth) | B (tool) | opencode auth plugin: byte-parity, prefill-proof Claude (plugin) provider via a local relay |
| [opencode-cheaper-inference-auth](https://github.com/mavasbel-devtools/opencode-cheaper-inference-auth) | B (tool) | OpenCode plugin adding Cheaper Inference as an authenticated provider: live model discovery, exact metadata reconciliation and API-key login |
| [opencode-antigravity-auth](https://github.com/mavasbel-devtools/opencode-antigravity-auth) | B (tool) | Google Antigravity auth + model injection plugin for opencode (hexagonal architecture) |

## MCP servers

MCP servers live in [mavasbel-mcp](https://github.com/mavasbel-mcp): `google-web-mcp`, `linkedin-mcp`, `linkedin-web-mcp`, `messenger-mcp`, `postgres-mcp`, `whatsapp-mcp`, `x-mcp` and `zulipchat-mcp`.

## Notes

- Forks and mirrors attribute their upstreams; no ownership of upstream work claimed.
- Private repos stay private. No install at this profile level.

## Links

- [mavasbel-devtools organization](https://github.com/mavasbel-devtools)
- [opencode](https://opencode.ai) (upstream project site)
- [Personal profile](https://github.com/mavasbel)
