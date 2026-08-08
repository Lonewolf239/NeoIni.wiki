# 🧠 Philosophy · NeoIni

NeoIni is designed as a **black box**: you interact only with the public API of `NeoIniDocument`, never with the internal data structures or file format details.

- **You call methods** – the library manages reading, writing, locking, encryption, and integrity checks.
- **The INI file is owned by NeoIni** – in standard mode, the file contains only data; human comments are intentionally stripped to guarantee consistency.
- **For manual editing**, we provide [Human Mode](https://github.com/Lonewolf239/NeoIni/blob/main/docs/HUMAN-MODE.md) – a special mode that preserves comments and formatting, but disables checksums and encryption.

This approach keeps your application code simple and decoupled from the underlying storage. Whether the configuration lives in a file, a database, or a remote service – your code stays the same.

## Why not `Microsoft.Extensions.Configuration` or a plain `.ini` parser?

`Microsoft.Extensions.Configuration` and most lightweight INI parsers are read-oriented: built to *load* settings at startup, not to be a persistent store your app both reads and writes over its lifetime. NeoIni targets that other case — configuration your application actively mutates at runtime (user preferences, machine-local secrets, feature toggles), with the integrity and security guarantees that implies: checksums, encryption, atomic writes, automatic backup fallback. If you only need read-only startup configuration, the built-in configuration system is usually the better fit; if you need a small, self-contained, *writable* store with those guarantees, that's what NeoIni is for.

## The trade-off

Owning the file format is a deliberate trade-off, not a free lunch:

- **You gain**: integrity checks that catch corruption, encryption without hand-rolling crypto, atomic writes with automatic backup recovery, and an API surface that never leaks parsing/locking/crypto details into your application code.
- **You give up**: casual hand-editing of the file in standard mode — a binary header, checksum bytes, and (optionally) encrypted content make it non-trivial to inspect or modify outside of NeoIni itself. [Human Mode](https://github.com/Lonewolf239/NeoIni/blob/main/docs/HUMAN-MODE.md) exists specifically to opt back into human-editability for the files where that matters more than integrity guarantees — but it's an explicit, per-document choice, not the default.

### Related pages
- [[FAQ]] — practical answers to "can I / should I" questions.
- [[Roadmap]] — how the black-box philosophy is expected to hold as new features are added.
