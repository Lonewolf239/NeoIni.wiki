# 🔗 Documentation Links · NeoIni

All detailed, in-depth documentation is maintained as Markdown files in the [`docs/` folder](https://github.com/Lonewolf239/NeoIni/tree/main/docs) of the repository. This wiki complements it with narrative content ([[Examples]], [[FAQ]], [[Migration Guide]]) — for the authoritative reference on any specific feature, follow the links below.

### Core reference

| Document | Description |
|----------|-------------|
| [API.md](https://github.com/Lonewolf239/NeoIni/blob/main/docs/API.md) | Complete API reference: every method, option, and event. |
| [ATTRIBUTE-MAPPING.md](https://github.com/Lonewolf239/NeoIni/blob/main/docs/ATTRIBUTE-MAPPING.md) | Source‑generated object mapping via `[NeoIniKey]` attributes. |

### Extensibility

| Document | Description |
|----------|-------------|
| [PROVIDERS.md](https://github.com/Lonewolf239/NeoIni/blob/main/docs/PROVIDERS.md) | Pluggable storage backends via `INeoIniProvider`. |
| [ENCRYPTION-PROVIDER.md](https://github.com/Lonewolf239/NeoIni/blob/main/docs/ENCRYPTION-PROVIDER.md) | Custom encryption algorithms via `IEncryptionProvider`. |
| [HOT-RELOAD.md](https://github.com/Lonewolf239/NeoIni/blob/main/docs/HOT-RELOAD.md) | Hot reload behavior and custom `IHotReloadMonitor` implementations. |
| [HUMAN-MODE.md](https://github.com/Lonewolf239/NeoIni/blob/main/docs/HUMAN-MODE.md) | Human‑editable INI mode: what it preserves and what it disables. |

### Project

| Document | Description |
|----------|-------------|
| [CHANGELOG.md](https://github.com/Lonewolf239/NeoIni/blob/main/docs/CHANGELOG.md) | Version history (also mirrored here as [[Changelog]] with a couple of extra cross-links). |
| [ROADMAP.md](https://github.com/Lonewolf239/NeoIni/blob/main/docs/ROADMAP.md) | Future development plans (also mirrored here as [[Roadmap]]). |
| [SECURITY.md](https://github.com/Lonewolf239/NeoIni/blob/main/docs/SECURITY.md) | Supported versions and how to report a vulnerability. |
| [CONTRIBUTING.md](https://github.com/Lonewolf239/NeoIni/blob/main/docs/CONTRIBUTING.md) | How to file issues, propose features, and submit pull requests. |

### Related NeoIni-family projects

| Project | Description |
|---------|-------------|
| [AsyncReaderWriterLock](https://github.com/Lonewolf239/AsyncReaderWriterLock) | The async reader-writer lock that guards `NeoIniDocument` internally — also published as a standalone package for use in your own code. |
