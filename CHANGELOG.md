# Changelog

All notable changes to CX Hub MCP are documented here.

## [1.6.0] - 2026-12-08

### Removed
- Auto call tools (`autocall_by_phone`, `autocall_by_extension`) and the `autocall` toolset. Automated calls are billed per call, so they now run only from the CX Hub web app, where cost and targets are reviewed first. Single agent calls (`click_to_call`) are unchanged.

## [1.5.1] - 2026-12-08

### Added
- CX Hub MCP logo in the README.

No changes to tools or behaviour.

## [1.5.0] - 2026-12-08

First release of CX Hub MCP.

### Added
- 113 tools in 11 groups:
  - call center and PBX;
  - tickets;
  - contacts;
  - omnichannel chat (Zalo, Facebook, Telegram, LiveTalk);
  - agents and notifications;
  - webhooks (read-only);
  - auto call;
  - text-to-speech;
  - AI bot, SmartAgent and callbot configuration;
  - Flow automation (read-only inspection, validation, run details).
- Automatic sign-in on the first tool call, with one saved session per account in `~/.cxhub-mcp/`.
- `switch_company` moves the session to another company with the same login. `get_current_account` shows which company is in use. `CXHUB_ALLOWED_DOMAINS` optionally limits the companies.
- `CXHUB_TOOLSETS` loads only the tool groups you need. Tools outside your service package are hidden.
- Safety:
  - output written by customers is marked as untrusted;
  - secrets are redacted;
  - sending messages, placing calls, deletes and automation toggles are rate-limited.
