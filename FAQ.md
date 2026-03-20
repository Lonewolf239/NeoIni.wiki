# Frequently Asked Questions

## General Questions

### Is NeoIni thread-safe?
**Yes.** All public methods of `NeoIniDocument` are protected by an internal `AsyncReaderWriterLock`.  
- Multiple readers can work simultaneously (e.g., `GetValue`, `SectionExists`).  
- Write operations are performed exclusively (e.g., `SetValue`, `AddSection`).  
- Async methods use the same lock with `await` support.  

This ensures safe use from multiple threads without additional synchronization in your code.

### Which .NET versions are supported?
NeoIni 2.0 targets **.NET 6, 7, 8, 9, and 10**. It does **not** support .NET Framework or .NET Standard 2.0.

### How do I transfer encrypted files between computers?
- **Auto-encryption (machine-bound):** the key is generated based on the current user and machine. To transfer such a file, call `GetEncryptionPassword()` on the source computer **before** moving the file, then use the resulting password in the constructor on the target computer:  
```csharp
string pwd = doc.GetEncryptionPassword();   // on source machine
// on new machine
var doc2 = new NeoIniDocument("file.ini", pwd);
```
- **Custom password:** the password is not stored, so you must remember it. If you used a custom password, simply provide the same string.

> **Note:** `GetEncryptionPassword()` returns a descriptive message when using custom encryption – the actual password is never disclosed for security reasons.

### Does NeoIni preserve comments and formatting?
In **standard mode**, NeoIni owns the file and removes all non-content (comments, blank lines, extra whitespace). This ensures data integrity and enables features like checksum validation.  
If you need to preserve comments and formatting, use **Human Mode** (see [Human Mode](https://github.com/Lonewolf239/NeoIni/blob/main/docs/HUMAN-MODE.md)). In this mode, comments are preserved, but checksums and encryption are disabled.

### Can I use NeoIni with a database instead of a file?
**Yes.** Implement the `INeoIniProvider` interface and pass it to the constructor. The provider is responsible for reading and writing raw content – NeoIni handles parsing, locking, and encryption.  
A detailed guide is available in [PROVIDERS.md](https://github.com/Lonewolf239/NeoIni/blob/main/docs/PROVIDERS.md).

### What is the "black box" philosophy?
NeoIni follows a strict "black box" philosophy: you interact only with the public `NeoIniDocument` API, never touching internal data structures or file format details.  
- You call methods, the library manages locking, encryption, integrity checking, and serialization.  
- In standard mode, the INI file contains only data – comments are intentionally removed to guarantee consistency.  

This approach simplifies your code and decouples it from storage details.

## Usage

### Does `GetValue<T>` add missing keys?
Only if `UseAutoAdd` is set to `true` (the default). When a key or section is missing, `GetValue<T>` will create them and write `defaultValue` to the file.  
For side-effect-free reading, use `TryGetValue<T>` – it never modifies the file.

### How do I read a value without side effects?
Use `TryGetValue<T>`:
```csharp
if (doc.TryGetValue("Section", "Key", out int value))
    Console.WriteLine(value);
else
    Console.WriteLine("Key not found");
```
This method never writes to the file, regardless of `UseAutoAdd` or `UseAutoSave` settings.

### What is the difference between `GetValue` and `TryGetValue`?
- `GetValue<T>`: returns the default value if the key is missing. If `UseAutoAdd` is enabled, it **writes** that default value to the file.  
- `TryGetValue<T>`: returns `false` if the key is missing, and never modifies the file.

### How does auto-save work?
Auto-save is controlled by `UseAutoSave` and `AutoSaveInterval`:  
- `UseAutoSave = true` (default): every modifying operation (e.g., `SetValue`, `AddKey`) triggers a save.  
- `AutoSaveInterval = n` (n > 0): save occurs only after every `n` changes.  
- `AutoSaveInterval = 0`: save after every change.  

You can also manually call `SaveFile()` / `SaveFileAsync()`.

### What is shielding and when should I use it?
Shielding (enabled via `UseShielding = true`) wraps values in double quotes when writing to the INI file. This allows values containing semicolons or equal signs to be read correctly without being interpreted as delimiters.  
- Enabled by default? **No** – it must be explicitly enabled in `NeoIniOptions`.  
- Shielding is **incompatible** with Human Mode (throws `ModeConflictException`).  
- When reading, shielded values are automatically unquoted.

Example:
```csharp
var doc = new NeoIniDocument("config.ini", new NeoIniOptions { UseShielding = true });
doc.SetValue("Section", "Key", "value ; not comment");
// In file: Key = "value ; not comment"
```

### How do I use the source generator for object mapping?
Annotate a plain class with `[NeoIniKey]` attributes. The generator will automatically create `Get<T>()` and `Set<T>()` extension methods for `NeoIniDocument`.  
Requirements:  
- The model must be in the same project that references NeoIni.  
- The class must have a public parameterless constructor.  
- Properties must be public with a getter and setter.  
- Supported types: any type convertible via `Convert.ChangeType` (including enums, `DateTime`, `bool`, etc.).

Example:
```csharp
public class Settings
{
    [NeoIniKey("General", "Theme", "Light")]
    public string Theme { get; set; }

    [NeoIniKey("General", "Timeout", 30)]
    public int Timeout { get; set; }
}

// Usage
using var doc = new NeoIniDocument("app.ini");
Settings s = doc.Get<Settings>();
s.Theme = "Dark";
doc.Set(s);
doc.SaveFile();
```

### What is Human Mode and when should I use it?
Human Mode allows a user to manually edit the INI file while preserving comments, blank lines, and formatting. It is enabled via static factory methods `CreateHumanMode`.  
**Important limitations:**  
- Checksums are disabled (`UseChecksum = false`).  
- Encryption is disabled.  
- No data integrity guarantees – file corruption may go undetected.  

Use this mode only for configuration files intended for human editing (e.g., user settings). For programmatically managed files, standard mode is preferred.

## Troubleshooting

### I get a `MissingEncryptionKeyException` when opening an encrypted file.
The file was encrypted with a password, but you did not provide it.  
- If you used auto-encryption (no password in constructor), the file is bound to the computer/user. Transfer it using the password obtained via `GetEncryptionPassword()`.  
- If you used a custom password, pass it to the constructor: `new NeoIniDocument(path, password)`.  
- If the file was created with a custom encryption provider, ensure the same provider and parameters are used.

### Hot reload is not working.
Check the following:  
- The polling interval must be **≥ 1000 ms**.  
- The monitor automatically pauses during save operations – this is normal.  
- Ensure the file is actually being changed (e.g., by another process) and changes are saved.  
- If using a custom `INeoIniProvider`, ensure `GetStateChecksum()` returns a value that changes when the source changes.  
- Verify that the `ChangeDetected` event is subscribed to (the document subscribes automatically when `StartHotReload` is called).

### The source generator is not working.
- The model must be in the same project that references the NeoIni NuGet package.  
- Ensure you are using the latest version of the package.  
- Rebuild the project – the generator runs at compile time and adds a `NeoIniDocumentExtensions.g.cs` file.  
- If the issue persists, check that your class and its properties are `public`.

### Why are my values not saved when the application exits?
By default, `SaveOnDispose = true` ensures that the latest changes are saved when the `NeoIniDocument` is disposed.  
If you disabled this option (`SaveOnDispose = false`), you must manually call `SaveFile()` before disposal, otherwise data may be lost.

### How do I delete the configuration file?
Use `DeleteFile()` to delete the file (and any temporary files). If you also want to clear in-memory data, call `DeleteFileWithData()`.

### What happens if a backup exists?
When `UseAutoBackup = true` (the default for the file provider), the original file is saved with a `.backup` extension before each save. If any error occurs during reading, NeoIni automatically attempts to restore data from the backup.  
You can manually delete the backup using the `DeleteBackup()` method.

### How do I handle errors globally?
Subscribe to the `Error` event:
```csharp
doc.Error += (sender, e) => Console.WriteLine($"Error: {e.Exception.Message}");
```
This event is raised on parsing, I/O, cryptographic failures, etc. It is also forwarded from the underlying provider.

### Does `Reload()` overwrite unsaved changes?
Yes. `Reload()` discards all in-memory changes and reads the current content from the source. To avoid losing work, save changes before reloading.

### How do I disable checksum validation?
Set `UseChecksum = false` in the options when creating the document, or change the property after creation:
```csharp
var doc = new NeoIniDocument("file.ini", new NeoIniOptions { UseChecksum = false });
// or
doc.UseChecksum = false;
```
Disabling checksums makes the file available for manual editing (comments are still removed), but removes integrity protection.

## Advanced Questions

### Can I implement my own encryption algorithm?
Yes. Implement the `IEncryptionProvider` interface and pass it to the constructor. The provider must supply a key and salt. See [ENCRYPTION-PROVIDER.md](https://github.com/Lonewolf239/NeoIni/blob/main/docs/ENCRYPTION-PROVIDER.md).

### How do I create a custom hot reload monitor?
Implement the `IHotReloadMonitor` interface. The default `HotReloadMonitor` polls the provider's `GetStateChecksum()` at a specified interval. Your custom monitor could use file system watchers, database triggers, etc.

### What happens when `Dispose` is called?
`Dispose` (and `DisposeAsync`) performs:  
1. Stops hot reload if active.  
2. Retrieves current content and saves it (if `SaveOnDispose` is enabled).  
3. Raises the `Saved` and `DataCleared` events.  
4. Releases the internal lock.  

After disposal, any method call throws an `ObjectDisposedException`.

### Are async methods fully supported?
Yes. All long-running operations (save, load, hot reload, async read/write) have `Async` variants that support `CancellationToken`. The internal lock also provides async methods.

### How do I ensure values are within a specified range?
Use the `Clamped` methods: `GetValueClamped` and `SetValueClamped` (or `AddKeyClamped`). They automatically ensure the value stays within `min..max`. If the value is out of bounds, it is clamped to the nearest boundary.

### What are the restrictions on section and key names?
- Empty strings are allowed only if `AllowEmptyValues = true`.  
- Characters `;`, `=`, `"` are forbidden (except when shielding is enabled for values).  
- Leading and trailing whitespace is trimmed.  

The library imposes no length restrictions, but for readability, names should not be excessively long.

### How are `null` values handled?
- `null` is treated as an empty string.  
- If `AllowEmptyValues` is `false`, passing `null` or an empty string to a key or value throws `EmptyValueNotAllowedException`.  

Use `string?` with `GetValue<string>` – if the key exists and contains text, the string is returned; otherwise, the default value is returned (which may be `null` if you specified it).

### Can I use NeoIni in a Blazor or ASP.NET Core application?
Yes. The library is thread-safe and works in any .NET 6+ environment. For web applications, consider using `NeoIniOptions.ReadOnly` for shared configuration files or managing one instance per user.

## Still have questions?
- Check out [[Examples]] with code snippets.  
- Review the [[Documentation Links]].  
- [Open an issue](https://github.com/Lonewolf239/NeoIni/issues) or contact on Telegram [@an1onime](https://t.me/an1onime).