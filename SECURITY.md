# Security and privacy

Report vulnerabilities privately through [GitHub private vulnerability reporting](https://github.com/simon-hirst/agent-usage/security/advisories/new) if enabled. If unavailable, open an issue requesting a private contact channel without exposing vulnerability details. Ordinary bugs belong in public issues.

Provider Usage Tray may read authenticated CLI sessions, local editor data, supported browser sessions and environment-provided API keys. Credentials are not written to tray settings. Do not share tokens, cookies, API keys, raw browser databases or unredacted provider responses in logs or reports.

The Codex and Claude APIs listen on loopback addresses. Do not expose them publicly. Use only trusted release sources and compare release archives with the matching SHA-256 manifest; checksums are not proof of publisher identity.

The app relies on third-party authentication and usage interfaces, some undocumented. Review provider terms and source code before enabling integrations. Report affected version, platform and reproduction steps with sensitive material removed.
