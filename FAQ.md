# Frequently Asked Questions

## General

### Is NeoIni thread‑safe?
Yes. All public operations are protected by an `AsyncReaderWriterLock`. Multiple readers can execute concurrently; writers are exclusive. The lock is used for both synchronous and asynchronous methods, ensuring safe access from multiple threads.

### Which .NET versions are supported?
.NET 6, 7, 8, 9, and 10. The library is built for modern .NET and uses features like `RandomAccess` and `ReadOnlySpan<char>`. It is **not** compatible with .NET Framework or .NET Standard < 2.1, but you can consume it from .NET Framework projects by targeting .NET 6+.

### How do I migrate encrypted files between machines?
- **Auto‑encryption** (machine‑bound): call `GetEncryptionPassword()` on the original machine and use that password in the constructor on the new machine:
  ```csharp
  string pwd = doc.GetEncryptionPassword();   // from original machine
  var doc2 = new NeoIniDocument("file.ini", pwd);
  ```
- **Password‑based encryption**: simply reuse the same password.
- The method `GetEncryptionPassword()` works only for the default file provider and when `autoEncryption = true` (machine‑bound). If you used a custom password, it returns a warning (for security reasons, the password is not stored).

### What does “Human Mode” do and when should I use it?
Human Mode (`CreateHumanMode`) relaxes integrity checks, preserves comments, and allows users to edit the file manually. It **disables checksum validation** and **cannot be used with shielding**. It is marked as **experimental** and not recommended for production where data integrity is critical.

### What is the difference between `GetValue` and `TryGetValue`?
- `GetValue` (with optional default) may **automatically add missing keys** if `UseAutoAdd` is `true` (default). It also raises events when a key is added.
- `TryGetValue` never modifies the file or internal data. Use it for read‑only access.

## Usage

### Why are my comments removed in standard mode?
NeoIni (by default) strips all comments and non‑data content to guarantee full integrity through checksums. If you need to preserve comments (e.g., for human‑editable files), enable **Human Mode** via `CreateHumanMode`. Comments are then stored and rewritten on save, but checksums are disabled.

### Can I use NeoIni with a database instead of a file?
Yes – implement the `INeoIniProvider` interface and pass an instance to the constructor. The provider is responsible for reading/writing bytes. See the [[Provider Documentation]] for details.

### How do I configure automatic backup creation?
Backups are enabled by default when using the file provider. You can control it via the `UseAutoBackup` property (or `NeoIniOptions.UseAutoBackup` at construction). Backups are created as `.backup` files when a file is overwritten.

### Can I control how often changes are saved?
Yes. Set `AutoSaveInterval` (in number of operations) and `UseAutoSave = true`. For example:
```csharp
var options = NeoIniOptions.BufferedAutoSave(5);
var doc = new NeoIniDocument("config.ini", options);
```
Now every 5 modifications trigger an automatic save.

### What happens if I call `Dispose` on a document?
By default, `SaveOnDispose` is `true`, so the document saves any changes before releasing resources. You can disable this via `NeoIniOptions.SaveOnDispose = false`.

## Modes and Security

### What is “shielding” (`UseShielding`)?
Shielding is a mode where values are stored in double quotes (`"`) when serialized. It helps avoid escaping issues when values contain spaces, but it **cannot be used with Human Mode**. If you enable shielding and a value contains a double quote, an exception is thrown.

### How does encryption work?
- **Auto‑encryption** (`new NeoIniDocument(path, autoEncryption: true)`) derives a key from machine/user environment (username, machine name, domain). The file is tied to that environment.
- **Password‑based encryption**: you provide a password string; the key is derived using PBKDF2 with 320 000 iterations.
- **Custom encryption provider**: implement `IEncryptionProvider` to use your own key derivation.
- The file header stores flags (`HasChecksum`, `IsEncrypted`, `AutoMode`/`CustomMode`) and a salt. AES‑256‑CBC with PKCS7 padding is used.

### Why do I get `InvalidEncryptionKeyException` when opening an encrypted file?
The decryption failed – likely because you used a different password or environment (for auto‑encryption). If the file was created with auto‑encryption, you must open it on the same machine or retrieve the password via `GetEncryptionPassword()` on the original machine. If a backup exists, NeoIni automatically tries to load it.

### What does `MissingEncryptionKeyException` mean?
You tried to open an encrypted file but did not provide any password (and it wasn't auto‑encrypted). Use the constructor that accepts a password, or set `autoEncryption: true` if the file was created in that mode.

## Providers and Storage

### Can I implement my own provider?
Yes. Inherit from `INeoIniProvider`. The provider is responsible for reading/writing raw byte data and returning a `NeoIniData` object. See the source of `NeoIniFileProvider` for a reference.

### Does the file provider support large files?
It reads the whole file into memory, so large files may cause memory pressure. For most configuration files (a few MB) it's fine. If you have huge files, consider implementing a streaming provider.

### What happens if the file is corrupted or has a checksum mismatch?
NeoIni tries to load a backup (`.backup`) if available. If the backup is also invalid, the `ChecksumMismatch` event is raised, and the loading fails (returns empty data or throws). You can subscribe to `ChecksumMismatch` to handle the situation.

## Source Generator (Mapping)

### What does the source generator do?
It generates `Get<T>()` and `Set<T>(T config)` extension methods for `NeoIniDocument`. Using `[NeoIniKey]` attributes on a model class, you can bind properties to INI keys. Example:
```csharp
public class AppConfig
{
    [NeoIniKey("General", "Theme")]
    public string Theme { get; set; } = "Dark";
}
var config = doc.Get<AppConfig>();
doc.Set(config);
```

### Why isn’t the generator working?
- Ensure your model class is in the same project as the `NeoIni` package reference.
- The generator runs automatically; no additional tooling needed.
- If the `[NeoIniKey]` attribute is not recognized, add a using directive: `using NeoIni.Annotations;`.
- The generated code is placed in `NeoIniDocumentExtensions.g.cs` and should appear under the Analyzers node in Visual Studio.

### Can I specify a default value in the attribute?
Yes. The third constructor parameter of `[NeoIniKey]` accepts any object; it is converted to a string using `CultureInfo.InvariantCulture`. For example:
```csharp
[NeoIniKey("Section", "Timeout", 5000)]
public int Timeout { get; set; }
```

## Performance and Tips

### Is there a performance impact from checksums?
Checksums add a SHA‑256 hash (32 bytes) and are computed on every load and save. For small files, the overhead is negligible. For high‑throughput scenarios, you can disable checksums via `NeoIniOptions.Performance`.

### How does hot reload work?
The `StartHotReload` method starts a background task that polls the provider (by default the file system) at a given interval (≥ 1000 ms). If a change is detected, the `ChangeDetected` event fires and the document automatically reloads. While the document is saving, monitoring is paused to avoid false triggers.

### What is the `AsyncReaderWriterLock` and why not use `ReaderWriterLockSlim`?
`AsyncReaderWriterLock` is a custom implementation that supports `async`/`await` properly. `ReaderWriterLockSlim` does not work with asynchronous locks. This lock also handles cancellation and is used internally for all thread‑safe operations.

### Can I use NeoIni in a console app without any configuration?
Yes. The simplest usage:
```csharp
using var doc = new NeoIniDocument("settings.ini");
doc.SetValue("App", "Name", "MyApp");
string name = doc.GetValue("App", "Name", "default");
```

## Troubleshooting

### I get `UnsupportedProviderOperationException` when trying to enable backups.
Backups are only supported by the built‑in file provider. If you use a custom provider, you cannot enable backups.

### Hot reload doesn’t trigger.
- Verify the polling interval is ≥ 1000 ms (the minimum allowed).
- Ensure the underlying file is actually being modified (e.g., another process writes to it).
- The monitor is automatically paused during save operations – that's normal.
- If you are using a custom provider, ensure `GetStateChecksum()` returns a consistent value that changes when the data changes.

### The generated `Get<T>` method always returns default values.
Check that your property types are convertible (string, numeric, bool, DateTime, enum). The generator uses `GetValue<T>` under the hood, so the same conversion rules apply.

### How do I debug loading issues?
Subscribe to the `Error` event to capture exceptions:
```csharp
doc.Error += (s, e) => Console.WriteLine(e.Exception.Message);
```

## Migrating from Older Versions

### I used version 1.x. What changed?
- **Target framework**: now requires .NET 6+.
- **Thread safety**: introduced `AsyncReaderWriterLock`; public API is now thread‑safe.
- **Encryption**: stronger PBKDF2 iterations (320 000) and optional custom providers.
- **Source generator**: added for strongly‑typed configuration.
- **Events**: many new events (KeyChanged, SectionRenamed, etc.).
- **Human Mode**: experimental.
- **Shielding**: new feature.
- **Hot reload**: now works with any provider.

Check the migration guide in the repository for more details.

---

**Need more help?**  
Open an issue on [GitHub](https://github.com/Lonewolf239/NeoIni/issues).