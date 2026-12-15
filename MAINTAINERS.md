# Maintainers

[← README](README.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

## Governance model

ONCE follows a **benevolent maintainer** model under the [GNU General Public License v3.0](LICENSE). Anyone may use, study, fork and modify it. Anyone who distributes ONCE or a modified version must do so under GPL-3.0, keep its notices, and make the Corresponding Source available, as the license sets out. Pull requests and issues are reviewed openly on GitHub.

- **Creator & Lead Maintainer:** Al-Ghani ([@0xposa](https://github.com/0xposa))

## Module ownership

| Module / Area | Scope | Primary contact |
|---|---|---|
| `:core` | Pure-JVM playlist parser, EPG streaming parser, HLS probe & recorder, region/i18n/onboarding data, security helpers | [@0xposa](https://github.com/0xposa) |
| `:launcher` | Android TV launcher (`minSdk 26`), ExoPlayer + FFmpeg live TV, Profiles/Kids, Control Center, ADB/WebSocket server | [@0xposa](https://github.com/0xposa) |
| `:companion` | Android phone app, Wi-Fi ADB installer, TV remote, QR pairing, mobile live TV player | [@0xposa](https://github.com/0xposa) |
| `:desktop` | Compose Multiplatform desktop app (macOS & Windows), JavaFX/Edge web player, LAN IPTV server & DVR | [@0xposa](https://github.com/0xposa) |
| `website/` | Landing page (`github.com/0xposa/once-beta`), localization (`EN`, `ID`, `中文`), accessibility | [@0xposa](https://github.com/0xposa) |
| `docs/` | Multilingual documentation, architecture, channel source & takedown policy | [@0xposa](https://github.com/0xposa) |

## Review & release cadence

- All PRs must pass CI checks (`:core:test`, `:desktop:test`, Android debug/lint compilation, and website build where relevant).
- Channel source reports and takedown requests follow the 7-day policy in [docs/SOURCES.md](docs/SOURCES.md).
- Security vulnerability reports are handled privately through [GitHub Security Advisories](SECURITY.md).

## Becoming a maintainer

Contributors who repeatedly send high-quality pull requests, help triage issues/channel sources, or maintain a language pack or platform port (e.g., Google TV, webOS) may be invited by the lead maintainer to join module maintainership.
