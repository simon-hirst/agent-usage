# Provider Usage Tray

[![Download for Windows](https://img.shields.io/badge/Download_for_Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/simon-hirst/agent-usage/releases/latest)
[![Download for macOS](https://img.shields.io/badge/Download_for_macOS-333333?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/simon-hirst/agent-usage/releases/latest)
[![Download for Linux](https://img.shields.io/badge/Download_for_Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://github.com/simon-hirst/agent-usage/releases/latest)

[![Latest Release](https://img.shields.io/github/v/release/simon-hirst/agent-usage)](https://github.com/simon-hirst/agent-usage/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/simon-hirst/agent-usage/total)](https://github.com/simon-hirst/agent-usage/releases)
[![Build](https://github.com/simon-hirst/agent-usage/actions/workflows/release.yml/badge.svg)](https://github.com/simon-hirst/agent-usage/actions/workflows/release.yml)
[![License](https://img.shields.io/github/license/simon-hirst/agent-usage)](LICENSE)
[![Stars](https://img.shields.io/github/stars/simon-hirst/agent-usage)](https://github.com/simon-hirst/agent-usage/stargazers)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![GUI](https://img.shields.io/badge/GUI-PySide6-41CD52?logo=qt&logoColor=white)](https://doc.qt.io/qtforpython-6/)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-blue)](https://github.com/simon-hirst/agent-usage/releases/latest)

**Keep track of your coding agents' usage limits without opening a dozen dashboards.**

Provider Usage Tray is a free, open-source cross-platform desktop application for monitoring usage allowances, reset times and API credit balances from coding assistants and model providers.

It runs quietly in your system tray, refreshes selected providers approximately once a minute, and reuses supported existing logins. Available on Windows, macOS and Linux for both x64 and ARM64.

## Features

- **Usage at a glance** — Coloured tray numbers display remaining quota; hover for reset times in your local timezone.
- **One icon or many** — Individual provider indicators or a merged icon with a compact usage popup.
- **Provider selection** — Choose what to monitor on first launch and change it in Settings.
- **Full dashboard** — Open a detailed view only when you need it.
- **Automatic startup** — Optionally launch on sign-in.
- **Background refresh** — Check selected providers approximately once a minute.
- **Managed local APIs** — Start and stop the tray-owned Codex and Claude backends automatically.
- **Separate quota windows** — Five-hour, weekly and monthly allowances and API balances are not conflated.
- **Honest unavailable states** — Missing data is never presented as zero usage.
- **Claude cache** — Last successful five-hour and weekly readings survive restarts, dimmed and marked cached / not live after a failed refresh.
- **Native release packages** — Six OS/architecture builds with no desktop Python installation required.

## Download

[![Download Provider Usage Tray](https://img.shields.io/badge/Download_Provider_Usage_Tray-Latest_Release-0078D4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/simon-hirst/agent-usage/releases/latest)

Choose the archive that matches your operating system and processor. The `vX.X.X` portion changes with each release.

| Platform | Architecture | Release asset suffix |
| --- | --- | --- |
| Windows | x64 | `windows-x64.zip` |
| Windows | ARM64 | `windows-arm64.zip` |
| macOS | Intel | `macos-x64.app.zip` |
| macOS | Apple Silicon | `macos-arm64.app.zip` |
| Linux | x64 | `linux-x64.tar.gz` |
| Linux | ARM64 | `linux-arm64.tar.gz` |

All packages are available on the [latest release page](https://github.com/simon-hirst/agent-usage/releases/latest), alongside `SHA256SUMS.txt`. Older versions are available in [all releases](https://github.com/simon-hirst/agent-usage/releases).

### Installation

1. Download the matching archive and extract it to a permanent folder.
2. Launch the application using the instructions below.
3. Select your providers on first launch.
4. Choose individual tray icons or the combined usage view.
5. Ensure you have authenticated the providers you wish to monitor (see below).

| Platform | Launch |
| --- | --- |
| Windows | `ProviderUsageTray.exe` |
| macOS | `ProviderUsageTray.app` |
| Linux | `./ProviderUsageTray/ProviderUsageTray` |

No desktop Python installation or compilation is required for the prebuilt app. The macOS builds are unsigned and may need approval in Privacy & Security. Linux requires a desktop environment with system tray support.

On Windows, the Codex and Claude backends still require an authenticated WSL distribution with Python 3 installed. Debian is the default and can be changed in Settings.

## Supported providers

The application reuses existing authentication where supported. Available readings depend on the provider, account and interface.

| Provider | Authentication / data source |
| --- | --- |
| Codex | Signed-in Codex CLI |
| Claude | Signed-in Claude Code CLI |
| Muse | Signed-in CLI |
| Gemini | Signed-in CLI |
| GitHub Copilot | `gh auth login` |
| Grok | Signed-in CLI |
| Cursor | Signed-in editor, including local cached readings |
| Windsurf | Signed-in editor, including local cached readings |
| Qwen Cloud | Supported signed-in browser session; individual Token Plan |
| Perplexity | Supported signed-in browser session; credits, not search limits |
| Kimi Code | Local usage server and `KIMI_SERVER_TOKEN` |
| DeepSeek | `DEEPSEEK_API_KEY` |
| OpenRouter | `OPENROUTER_API_KEY` management key |

Codex and Claude use WSL on Windows and native CLI logins on macOS and Linux. Some other integrations use undocumented interfaces and may stop working when providers change them. Unavailable values are shown as unavailable, not guessed.

## How it works

Provider Usage Tray reads usage data through existing authenticated clients, local editor state, supported browser sessions and provider APIs. The tray manages its own selected Codex and Claude backends and displays the readings in your local timezone.

A provider can report a five-hour limit, weekly or monthly allowance, or API credit balance. These are separate measurements and are not interchangeable. A cached reading is not a live reading.

### Architecture

| Component | Source | Purpose |
| --- | --- | --- |
| Tray and dashboard | [`desktop/`](desktop/) | PySide6 interface, provider selection and reset tooltips |
| Codex usage API | [`work-codex-usage-api/`](work-codex-usage-api/) | Authenticated Codex CLI subscription limits |
| Claude usage API | [`claude-usage-api/`](claude-usage-api/) | Claude Code subscription usage |
| Other provider readers | [`desktop/extra_readers.py`](desktop/extra_readers.py) | Additional quota and billing integrations |
| Process management | [`desktop/processes.py`](desktop/processes.py) | Start and stop only tray-owned backends |
| Release packaging | [`scripts/`](scripts/) | Native build and archive tooling |

### Local API endpoints

While the relevant backends are running, other local applications can access:

| Provider | Endpoint |
| --- | --- |
| Codex | `http://127.0.0.1:3789/get` |
| Claude | `http://127.0.0.1:3790/get` |

These are local interfaces. Do not expose them to an untrusted network.

## Settings

Select the providers to monitor, choose the individual or merged tray layout, configure startup behaviour and select the WSL distribution on Windows. Open the full dashboard from the tray menu when needed.

## Privacy and security

Provider Usage Tray uses existing authentication rather than requiring a separately hosted bridge. Some integrations read local browser sessions, CLI credentials or API keys to access usage information. Credentials are not written to tray settings.

- Only enable providers you intend to monitor.
- Keep API keys, session cookies, tokens and local authentication files out of Git and bug reports.
- Treat usage responses and diagnostic logs as private until reviewed.
- The local API endpoints are intended for loopback use.
- Inspect the source before granting access to sensitive provider credentials if desired.

See [SECURITY.md](SECURITY.md) for private vulnerability reporting and security guidance.

## Updating

Download a newer build from [GitHub Releases](https://github.com/simon-hirst/agent-usage/releases/latest), stop the existing tray and replace the application files. The app's periodic usage refresh is distinct from application release updates; this guide does not assume an automatic binary updater.

To verify download integrity on Windows:

```powershell
Get-FileHash .\YOUR-DOWNLOADED-ARCHIVE.zip -Algorithm SHA256
```

On Linux use `sha256sum YOUR-DOWNLOADED-ARCHIVE`; on macOS use `shasum -a 256 YOUR-DOWNLOADED-ARCHIVE`. Compare against `SHA256SUMS.txt` from the same release. Checksums establish download integrity, not publisher identity.

## Troubleshooting

### A provider shows unavailable usage

Check its authentication, ensure the correct CLI/editor/browser session is present, and review the provider's known limitations. Undocumented interfaces may change without notice. A cached Claude reading is marked as cached rather than live.

### Codex or Claude does not work on Windows

Confirm that the configured WSL distribution exists, Python 3 is installed in it, and the corresponding CLI is authenticated inside that distribution.

### The tray will not close

Use the matching stop script from the repository root or release archive:

```powershell
# Windows
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\stop-windows.ps1
```

```bash
# macOS
./stop-macos.sh
# Linux
./stop-linux.sh
```

The stop scripts terminate Provider Usage Tray, including hung tray processes. Existing supervisors stop only backends that the tray owns; unrelated Python processes, WSL distributions and independent API services are left alone. Running a stop script while the tray is closed is harmless.

## Running from source

### Requirements

- Python 3.10 or newer
- Git
- PySide6 and browser-cookie3 (see [`requirements.txt`](requirements.txt))
- A supported desktop environment with a system tray
- Provider authentication as described above

```bash
git clone https://github.com/simon-hirst/agent-usage.git
cd agent-usage
```

Run the launcher for your platform. The source launchers set up desktop dependencies on first run.

```powershell
# Windows
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\start-windows.ps1
```

```bash
# macOS
./start-macos.sh
# Linux
./start-linux.sh
```

### Run the tests

```bash
python -m unittest discover -s desktop/tests -v
python -m unittest discover -s work-codex-usage-api/tests -v
python -m unittest discover -s claude-usage-api/tests -v
```

## Project structure

```text
agent-usage/
├── .github/workflows/release.yml
├── desktop/
├── work-codex-usage-api/
├── claude-usage-api/
├── scripts/
├── requirements.txt
├── start-windows.ps1
├── start-macos.sh
├── start-linux.sh
├── stop-windows.ps1
├── stop-macos.sh
├── stop-linux.sh
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
└── README.md
```

## Automated releases

The [release workflow](.github/workflows/release.yml) builds Windows, macOS and Linux packages for both x64 and ARM64 using native runners. It runs the desktop and API tests, packages and smoke-tests each app, generates SHA-256 checksums and publishes release assets.

Version tags (`v*`) trigger releases. Maintainers can also dispatch the workflow for an existing release tag. Documentation-only changes do not require a version bump or new tag.

## Project status

Provider Usage Tray supports a wide range of providers, but compatibility depends on their authentication and usage interfaces. Bug reports and platform-specific testing feedback are welcome.

## Roadmap

Potential future improvements:

- [ ] More reliable provider integrations
- [ ] Improved diagnostics for unavailable readings
- [ ] Additional provider support
- [ ] More platform-specific tray testing

These are proposed directions, not promised release features.

## Contributing

Contributions are welcome! Fork the repository, make focused changes, run the relevant tests and submit a pull request.

See [CONTRIBUTING.md](CONTRIBUTING.md) for development and testing guidance. For security-related issues, see [SECURITY.md](SECURITY.md).

## Changelog

See [CHANGELOG.md](CHANGELOG.md) and [GitHub Releases](https://github.com/simon-hirst/agent-usage/releases) for version history.

## Acknowledgements

Built with [Python](https://www.python.org/), [PySide6](https://doc.qt.io/qtforpython-6/), [browser-cookie3](https://github.com/borisbabic/browser_cookie3), [PyInstaller](https://pyinstaller.org/) and [GitHub Actions](https://github.com/features/actions).

## Disclaimer

Provider Usage Tray is an independent community project. It is not affiliated with or endorsed by the providers it monitors. Usage readings may be delayed, cached or unavailable; verify important limits in the provider's official interface. All third-party trademarks belong to their respective owners.

## Licence

Provider Usage Tray is released under the [MIT Licence](LICENSE). Third-party dependencies remain subject to their respective licences.

---

**If you find Provider Usage Tray useful, consider giving the repository a star!**

[![Star on GitHub](https://img.shields.io/badge/Star_on_GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/simon-hirst/agent-usage)
[![Report a Bug](https://img.shields.io/badge/Report_a_Bug-red?style=for-the-badge&logo=github&logoColor=white)](https://github.com/simon-hirst/agent-usage/issues/new)
[![Download](https://img.shields.io/badge/Download_Provider_Usage_Tray-0078D4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/simon-hirst/agent-usage/releases/latest)
