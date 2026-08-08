# 🏠 Home · NeoIni

**NeoIni** is a secure, thread-safe configuration framework for .NET with INI-based persistence — not a classic INI parser, but a full configuration subsystem: AES-256 encryption, SHA-256 integrity checks, hot reload, pluggable providers, atomic writes, and a "black box" API that keeps your application code simple.

```bash
dotnet add package NeoIni
```

```csharp
using NeoIni;

using NeoIniDocument doc = new("config.ini");
doc.SetValue("Database", "Host", "localhost");
string host = doc.GetValue("Database", "Host", "127.0.0.1");
```

**Current version: 3.5.0** — see [[Changelog]] for what's new, or [[Roadmap]] for what's planned next.

> 💼 NeoIni is licensed under **GPLv3**. Need it in a closed-source product? A [commercial license](https://github.com/Lonewolf239/NeoIni/blob/main/docs/README.md#commercial-license) is available.

## Quick navigation
- [API Reference](https://github.com/Lonewolf239/NeoIni/blob/main/docs/API.md) — complete API documentation (methods, options, events).
- [[Examples]] — thirteen self-contained demos, from a basic read/write to custom providers, custom encryption, and dependency injection.
- [[FAQ]] — answers to common questions, including a dedicated section on concurrency and reliability guarantees.
- [[Glossary]] — key terms and definitions.
- [[Documentation Links]] — direct links to all detailed guides (API, mapping, hot reload, etc.).
- [[Migration Guide]] — how to upgrade to the latest version, including runtime behavior changes that aren't compile-time breaks.
- [[Changelog]] — full version history, from 3.5.0 back to the very first release.
- [[Roadmap]] — future development plans.
- [[Philosophy]] — the "Black Box" design principle explained.

### Still have questions?
Feel free to [open an issue](https://github.com/Lonewolf239/NeoIni/issues) or reach out on Telegram [@an1onime](https://t.me/an1onime).
