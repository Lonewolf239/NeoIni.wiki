МАКСИМАЛЬНО ПОДРОБНО ПРОСМОТРИ КОД И ДОПИШИ И УЛУЧШИ FAQ НА GIT WIKI



# Frequently Asked Questions

## General

### Is NeoIni thread‑safe?
Yes. All operations are protected by an `AsyncReaderWriterLock`. Multiple readers can work concurrently; writers are exclusive.

### Which .NET versions are supported?
.NET 6, 7, 8, 9, and 10. (The library also works with .NET Standard 2.0? No – it's built for modern .NET, but you can use it in .NET Framework projects via .NET 6+ target.)

### How do I migrate encrypted files between machines?
For auto‑encryption (machine‑bound), call `GetEncryptionPassword()` on the original machine and use that password in the constructor on the new machine:

```csharp
string pwd = doc.GetEncryptionPassword();
// on another machine
var doc2 = new NeoIniDocument("file.ini", pwd);
```

## Usage

### Why are my comments removed in standard mode?
NeoIni owns the file and strips non‑data content to guarantee integrity. Use [Human Mode](https://github.com/Lonewolf239/NeoIni/blob/main/docs/HUMAN-MODE.md) if you need to preserve comments.

### Can I use NeoIni with a database instead of a file?
Yes – implement `INeoIniProvider` and pass it to the constructor. See [[Documentation Links]] for the provider guide.

### Does `GetValue<T>` add missing keys?
Only if `UseAutoAdd` is `true` (default). You can disable it via options.

### How do I read a value without any side effects?
Use `TryGetValue<T>` – it never modifies the file.

## Troubleshooting

### I get a `MissingEncryptionKeyException` when opening an encrypted file.
You are opening a file encrypted with a custom password without providing that password. Use the constructor that accepts a password, or retrieve it via `GetEncryptionPassword()` if the file was auto‑encrypted.

### Hot reload doesn't trigger.
- Ensure the polling interval is ≥ 1000 ms.
- The monitor is automatically paused during save operations – this is normal.
- Check that the file is actually being modified (e.g., by another process).

### The source generator doesn't work.
Make sure your project references `NeoIni` and the property class is in the same project. The generator runs automatically; you don't need to install anything extra.