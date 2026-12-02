# Contributing

Provider Usage Tray uses Python, PySide6 and provider-specific local APIs. Keep changes focused and preserve accurate quota semantics: unknown is not zero, cached is not live, and credits are not subscription usage windows.

1. Fork the repository and create a branch from `main`.
2. Make focused changes and add regression tests for reader, parsing or lifecycle fixes.
3. Run the desktop, Codex API and Claude API test suites documented in the README.
4. Test applicable tray and backend changes on the affected operating system; identify untested platforms explicitly.
5. Open a pull request with reproduction steps, test results and any compatibility limitations.

Use synthetic fixtures, never live credentials or private account data. Do not make automated tests require a signed-in provider. Keep browser sessions, API keys, CLI tokens and unredacted logs out of Git.
