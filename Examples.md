# 📘 Examples · NeoIni

Minimal, self‑contained console snippets demonstrating NeoIni's features. Each one can be dropped into a `Program.cs` file (top‑level statements, .NET 6+) with a `<PackageReference Include="NeoIni" />` in the project.

### Contents
1. [Basic read/write](#1-basic-readwrite)
2. [Using encryption](#2-using-encryption)
3. [Hot reload](#3-hot-reload)
4. [Object mapping with the source generator](#4-object-mapping-with-the-source-generator)
5. [Human‑editable mode](#5-humaneditable-mode)
6. [Batch updates](#6-batch-updates)
7. [Custom storage provider](#7-custom-storage-provider)
8. [Custom encryption provider](#8-custom-encryption-provider)
9. [Listening to every event](#9-listening-to-every-event)
10. [Handling conflicts and errors](#10-handling-conflicts-and-errors)
11. [Async usage with cancellation](#11-async-usage-with-cancellation)
12. [Choosing an options preset](#12-choosing-an-options-preset)
13. [Using NeoIni behind dependency injection](#13-using-neoini-behind-dependency-injection)

---

### 1. Basic read/write

<details open>
  <summary><strong>Show code</strong></summary>

```csharp
using NeoIni;

// Create or open an INI file
using NeoIniDocument doc = new("config.ini");

// Write values
doc.SetValue("Database", "Host", "localhost");
doc.SetValue("Database", "Port", 5432);

// Read with typed defaults
string host = doc.GetValue("Database", "Host", "127.0.0.1");
int port = doc.GetValue("Database", "Port", 3306);

Console.WriteLine($"Host: {host}, Port: {port}");
```

`GetValue<T>` parses the stored string into `T` (any `IConvertible`, `enum`, or `DateTime`) and, if `UseAutoAdd` is enabled (default), writes the default value back when the key is missing.

</details>

---

### 2. Using encryption

<details>
  <summary><strong>Show code</strong></summary>

```csharp
using NeoIni;

// Auto‑encryption (machine‑bound key, derived from a locally-persisted secret)
using NeoIniDocument doc = new("secret.ini", EncryptionType.Auto);
doc.SetValue("User", "Name", "Alice");
Console.WriteLine(doc.GetValue("User", "Name", ""));

// Custom password (portable between machines)
using NeoIniDocument doc2 = new("secret.ini", "myStrongPassword");
Console.WriteLine(doc2.GetValue("User", "Name", ""));

// Migrating an auto‑encrypted file to a new machine
string password = doc.GetEncryptionPassword();
// ... copy secret.ini to the new machine, then:
using NeoIniDocument migrated = new("secret.ini", password);
```

See [[FAQ]] for the difference between `EncryptionType.Auto` and a custom password, and [Encryption Provider](https://github.com/Lonewolf239/NeoIni/blob/main/docs/ENCRYPTION-PROVIDER.md) if you need a non‑AES algorithm.

</details>

---

### 3. Hot reload

<details>
  <summary><strong>Show code</strong></summary>

```csharp
using NeoIni;

NeoIniDocument doc = new("config.ini");
doc.StartHotReload(2000); // check every 2 seconds (1000 ms minimum)

doc.Loaded += (_, _) => Console.WriteLine("Config reloaded!");
doc.Error  += (_, e) => Console.WriteLine($"Error: {e.Exception.Message}");

// Keep the app alive
Thread.Sleep(Timeout.Infinite);
```

Now edit `config.ini` externally — the change is picked up automatically. Hot reload pauses itself while NeoIni is writing, so it never reacts to its own saves. See [Hot Reload](https://github.com/Lonewolf239/NeoIni/blob/main/docs/HOT-RELOAD.md) for custom monitors (e.g., `FileSystemWatcher`‑based, for instant reaction instead of polling).

</details>

---

### 4. Object mapping with the source generator

<details>
  <summary><strong>Show code</strong></summary>

Annotate a plain model:

```csharp
using NeoIni.Annotations;

public class AppConfig
{
    [NeoIniKey("General", "AppName", "MyApp")]
    public string AppName { get; set; }

    [NeoIniKey("Database", "Port", 5432)]
    public int DbPort { get; set; }

    [NeoIniKey("Features", "EnableMetrics", true)]
    public bool EnableMetrics { get; set; }
}
```

Then read and write it as a whole:

```csharp
using NeoIni;

using NeoIniDocument doc = new("config.ini");

AppConfig cfg = doc.Get<AppConfig>();
Console.WriteLine(cfg.AppName);

cfg.AppName = "New Name";
doc.Set(cfg);
doc.SaveFile();
```

No reflection is used at runtime — the generator emits strongly‑typed `GetValue<T>`/`SetValue<T>` calls at compile time. The model must live in a project that references `NeoIni` directly and have a public parameterless constructor.

</details>

---

### 5. Human‑editable mode

<details>
  <summary><strong>Show code</strong></summary>

```csharp
using NeoIni;

var doc = NeoIniDocument.CreateHumanMode("config.ini");
doc.SetValue("Section", "Key", "Value");
// The file keeps its original comments, blank lines, and ordering.
```

Human Mode disables checksums and encryption — it trades the integrity guarantees of standard mode for a file people can open and edit by hand. `UseShielding` also can't be combined with it (throws `ModeConflictException`), since quoting values would fight with manual editing. See [Human Mode](https://github.com/Lonewolf239/NeoIni/blob/main/docs/HUMAN-MODE.md).

</details>

---

### 6. Batch updates

<details>
  <summary><strong>Show code</strong></summary>

```csharp
using NeoIni;
using NeoIni.Models;

using NeoIniDocument doc = new("config.ini");

doc.SetValues(new[]
{
    new NeoIniValue("Server", "Host", "0.0.0.0"),
    new NeoIniValue("Server", "Port", 8080),
    new NeoIniValue("Server", "MaxConnections", 100),
});
// A single auto-save happens after all three values are written,
// instead of one save per SetValue call.
```

Prefer `SetValues`/`SetValuesAsync` over a loop of individual `SetValue` calls whenever you're writing several keys at once — with the default options it collapses N auto-saves into one.

</details>

---

### 7. Custom storage provider

<details>
  <summary><strong>Show code</strong></summary>

A minimal in‑memory provider — useful for unit tests, or as a starting point for a database‑backed one:

```csharp
using NeoIni;
using NeoIni.Models;
using NeoIni.Providers;

public sealed class InMemoryProvider : INeoIniProvider
{
    private NeoIniData _data = new(new(), new());

    public event EventHandler<ProviderErrorEventArgs>? Error;
    public event EventHandler<ChecksumMismatchEventArgs>? ChecksumMismatch;

    public NeoIniData GetData(bool humanization = false) => _data;

    public Task<NeoIniData> GetDataAsync(bool humanization = false, CancellationToken ct = default)
        => Task.FromResult(_data);

    public void Save(string content, bool useChecksum) => _data = Parse(content);

    public Task SaveAsync(string content, bool useChecksum, CancellationToken ct = default)
    {
        Save(content, useChecksum);
        return Task.CompletedTask;
    }

    public byte[] GetStateChecksum() => Array.Empty<byte>(); // hot reload not meaningful here

    public void RaiseError(object? sender, ProviderErrorEventArgs e)
    {
        if (Error is null) throw e.Exception;
        Error.Invoke(sender, e);
    }

    private static NeoIniData Parse(string content) => /* reuse NeoIni's own parsing rules,
        or store `content` verbatim if you don't need round-tripping through GetData */ new(new(), new());
}
```

```csharp
using var doc = new NeoIniDocument(new InMemoryProvider());
doc.SetValue("A", "B", "C");
```

`GetStateChecksum()` must never return `null` (the interface returns a non‑nullable `byte[]`); return an empty array if change detection isn't supported. See [Providers](https://github.com/Lonewolf239/NeoIni/blob/main/docs/PROVIDERS.md) for the full contract, including which operations (`DeleteFile`, `UseAutoBackup`, `GetEncryptionPassword`) only work with the built‑in file provider.

</details>

---

### 8. Custom encryption provider

<details>
  <summary><strong>Show code</strong></summary>

Implement `IEncryptionProvider` to replace AES‑256‑CBC with your own algorithm (or a hardware‑backed key store):

```csharp
using System.IO;
using NeoIni.Models;
using NeoIni.Providers;

public sealed class MyEncryptionProvider : IEncryptionProvider
{
    public EncryptionParameters GetEncryptionParameters(string? password = null, byte[]? salt = null)
    {
        salt ??= RandomNumberGenerator.GetBytes(16);
        password ??= "some-default-derivation-input";
        byte[] key = DeriveKey(password, salt); // e.g. PBKDF2, Argon2, HKDF...
        return new EncryptionParameters(key, salt);
    }

    public string GetEncryptionPassword(byte[]? salt) => /* same derivation input as above */ "";

    public void Encrypt(MemoryStream ms, byte[] key, byte[] salt, byte[] plaintextBytes)
    {
        // Must write IV (16 bytes) + salt (16 bytes) + ciphertext, in that order,
        // to stay compatible with NeoIniFileProvider's on-disk layout.
    }

    public Task EncryptAsync(MemoryStream ms, byte[] key, byte[] salt, byte[] plaintextBytes, CancellationToken ct = default) { /* async version */ return Task.CompletedTask; }

    public byte[] Decrypt(byte[] key, byte[] iv, byte[] encryptedBytes) => /* inverse of Encrypt */ Array.Empty<byte>();

    public Task<byte[]> DecryptAsync(byte[] key, byte[] iv, byte[] encryptedBytes, CancellationToken ct = default) => Task.FromResult(Array.Empty<byte>());

    private static byte[] DeriveKey(string password, byte[] salt) => Array.Empty<byte>();
}
```

```csharp
using NeoIniDocument doc = new("secure.ini", new MyEncryptionProvider());
```

Full walkthrough (including the exact byte layout NeoIni expects): [Encryption Provider](https://github.com/Lonewolf239/NeoIni/blob/main/docs/ENCRYPTION-PROVIDER.md).

</details>

---

### 9. Listening to every event

<details>
  <summary><strong>Show code</strong></summary>

```csharp
using NeoIni;

using NeoIniDocument doc = new("config.ini");

doc.Saved            += (_, _) => Console.WriteLine("Saved to disk");
doc.Loaded           += (_, _) => Console.WriteLine("Reloaded from disk");
doc.KeyAdded         += (_, e) => Console.WriteLine($"+ [{e.Section}] {e.Key} = {e.Value}");
doc.KeyChanged       += (_, e) => Console.WriteLine($"~ [{e.Section}] {e.Key} -> {e.Value}");
doc.KeyRemoved       += (_, e) => Console.WriteLine($"- [{e.Section}] {e.Key}");
doc.KeyRenamed       += (_, e) => Console.WriteLine($"* [{e.Section}] {e.OldName} -> {e.NewName}");
doc.SectionAdded     += (_, e) => Console.WriteLine($"+ section [{e.Section}]");
doc.SectionRemoved   += (_, e) => Console.WriteLine($"- section [{e.Section}]");
doc.SectionRenamed   += (_, e) => Console.WriteLine($"* section {e.OldSection} -> {e.NewSection}");
doc.DataCleared      += (_, _) => Console.WriteLine("All data cleared");
doc.AutoSave         += (_, _) => Console.WriteLine("Auto-save triggered");
doc.ChecksumMismatch += (_, e) => Console.WriteLine("Checksum mismatch — falling back to .backup");
doc.SearchCompleted  += (_, e) => Console.WriteLine($"Search '{e.SearchPattern}' -> {e.MatchesCount} matches");
doc.Error            += (_, e) => Console.WriteLine($"Error: {e.Exception.Message}");

doc.SetValue("A", "B", "C"); // fires KeyAdded, SectionChanged, AutoSave, Saved
```

This is 13 of NeoIni's 15 events — `SectionChanged` is omitted here since it fires alongside almost every other mutation event and would double up the log. Useful as an audit-log skeleton.

</details>

---

### 10. Handling conflicts and errors

<details>
  <summary><strong>Show code</strong></summary>

```csharp
using NeoIni;
using NeoIni.Models;

using NeoIniDocument doc = new("config.ini");

// AddKey / RenameKey / RenameSection always throw on a conflict,
// regardless of whether Error has a subscriber.
try
{
    doc.AddKey("Section", "ExistingKey", "value");
}
catch (InvalidOperationException)
{
    doc.SetValue("Section", "ExistingKey", "value"); // fall back to an update
}

// Everything else routes unexpected failures (I/O, crypto, parsing)
// through Error — subscribe once, handle centrally:
doc.Error += (_, e) =>
{
    if (e.Exception is UnauthorizedAccessException)
        Console.WriteLine("No permission to write the config file.");
    else
        Console.WriteLine($"Unexpected error: {e.Exception}");
};
```

If nothing is subscribed to `Error`, provider-level failures are thrown directly from the call that triggered them instead of being swallowed. See [[FAQ]] for the full list of what always throws vs. what routes through `Error`.

</details>

---

### 11. Async usage with cancellation

<details>
  <summary><strong>Show code</strong></summary>

```csharp
using NeoIni;

using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));

NeoIniDocument doc = await NeoIniDocument.CreateAsync("config.ini", cancellationToken: cts.Token);

await doc.SetValueAsync("Database", "Host", "localhost", cts.Token);
string host = await doc.GetValueAsync("Database", "Host", "127.0.0.1", cts.Token);

await doc.DisposeAsync();
```

Every operation that touches the file or the internal lock has an `Async` overload accepting a `CancellationToken` — including construction (`CreateAsync`), disposal (`DisposeAsync`), and bulk writes (`SetValuesAsync`, which now observes the token on every item, not just the final save).

</details>

---

### 12. Choosing an options preset

<details>
  <summary><strong>Show code</strong></summary>

```csharp
using NeoIni;
using NeoIni.Models;

// Default: auto-save + auto-backup + checksum + auto-add, saved on Dispose.
using NeoIniDocument a = new("a.ini", EncryptionType.None, NeoIniOptions.Default);

// Safe: like Default, but never silently creates missing keys.
using NeoIniDocument b = new("b.ini", EncryptionType.None, NeoIniOptions.Safe);

// Performance: no auto-save/backup/checksum/auto-add/save-on-dispose —
// you call SaveFile() explicitly, on your own schedule.
using NeoIniDocument c = new("c.ini", EncryptionType.None, NeoIniOptions.Performance);

// ReadOnly: never writes automatically, but still verifies checksums on load.
using NeoIniDocument d = new("d.ini", EncryptionType.None, NeoIniOptions.ReadOnly);

// BufferedAutoSave: saves every N modifying calls instead of every single one.
using NeoIniDocument e = new("e.ini", EncryptionType.None, NeoIniOptions.BufferedAutoSave(10));
```

</details>

---

### 13. Using NeoIni behind dependency injection

<details>
  <summary><strong>Show code</strong></summary>

```csharp
using Microsoft.Extensions.DependencyInjection;
using NeoIni;

var services = new ServiceCollection();

services.AddSingleton(_ => new NeoIniDocument(
    Path.Combine(AppContext.BaseDirectory, "config.ini"),
    NeoIniOptions.Default));

var provider = services.BuildServiceProvider();
var config = provider.GetRequiredService<NeoIniDocument>();

Console.WriteLine(config.GetValue("App", "Name", "MyApp"));
```

`NeoIniDocument` is thread-safe internally, so a single shared instance registered as a singleton is safe to inject into multiple services/controllers. If you need the process to shut down cleanly, dispose it explicitly (or register it with a scope/host lifetime that calls `Dispose`) rather than relying only on `SaveOnDispose` at GC time — `NeoIniDocument` doesn't have a finalizer, so an undisposed instance simply never gets its final save.

</details>

---

### See also
- [[FAQ]] — answers to common "why does X behave like this" questions.
- [[Documentation Links]] — full API, provider, and encryption guides.
- [[Glossary]] — terminology used throughout these examples.
