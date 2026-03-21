# 🔄 Migration Guide · NeoIni

<details>
<summary><b>Migration Guide: from version 1.x</b></summary>

Version 2.0 introduces several breaking changes. Follow these steps to update your code.

## 1. Rename the main class
`NeoIniReader` → `NeoIniDocument`  
Simply replace all references in your code.

<details>
<summary><b>🟢 Constructor updates in version 3.0</b></summary>

## 2. Update constructors with a boolean encryption parameter
The `bool autoEncryption` parameter has been replaced with the `EncryptionType` enum.

<details>
<summary><b>📋 Call mapping table</b></summary>

| Old call | New call |
|----------|----------|
| `new NeoIniReader(path, false, options)` | `new NeoIniDocument(path, EncryptionType.None, options)` |
| `new NeoIniReader(path, true, options)` | `new NeoIniDocument(path, EncryptionType.Auto, options)` |
| `new NeoIniReader(path, autoEncryption: true)` | `new NeoIniDocument(path, EncryptionType.Auto)` |
| `new NeoIniReader(path, autoEncryption: false)` | `new NeoIniDocument(path, EncryptionType.None)` |

</details>

</details>

## 3. Update the options class
`NeoIniReaderOptions` → `NeoIniOptions`  
Update `using` directives and constructor calls.

## 4. Rename reload methods
`ReloadFromFile()` → `Reload()`  
`ReloadFromFileAsync()` → `ReloadAsync()`

<details>
<summary><b>🟢 Optional steps</b></summary>

## 5. Use the new encryption abstraction
If you used the built‑in encryption, nothing changes. For custom encryption, refer to the [[Link to documentation]].

## 6. Use custom hot‑reload monitors
Hot‑reload logic is now plugged in via `IHotReloadMonitor`. The default file monitor works as before; you can pass your own monitor as the second parameter in `StartHotReload(interval, monitor)`.

</details>

## 7. Update references to the source generator source
The generator still creates extensions for `NeoIniDocument`. Your code that uses `Get<T>()` and `Set<T>()` will continue to work after performing step 1.

</details>

<details>
<summary><b>Migration Guide: from version 2.0</b></summary>

Version 3.0 introduces several breaking changes. Follow these steps to update your code.

## 1. Update constructors with a boolean encryption parameter
The `bool autoEncryption` parameter has been replaced with the `EncryptionType` enum.

<details>
<summary><b>📋 Call mapping table</b></summary>

| Old call | New call |
|----------|----------|
| `new NeoIniDocument(path, false, options)` | `new NeoIniDocument(path, EncryptionType.None, options)` |
| `new NeoIniDocument(path, true, options)` | `new NeoIniDocument(path, EncryptionType.Auto, options)` |
| `new NeoIniDocument(path, autoEncryption: true)` | `new NeoIniDocument(path, EncryptionType.Auto)` |
| `new NeoIniDocument(path, autoEncryption: false)` | `new NeoIniDocument(path, EncryptionType.None)` |

</details>

<details>
<summary><b>🟢 Detailed constructor mapping table</b></summary>

| Old constructor | New constructor |
|-----------------|-----------------|
| `new NeoIniDocument(path, options, autoLoad)` | `new NeoIniDocument(path, EncryptionType.None, options, autoLoad)` |
| `new NeoIniDocument(path, autoEncryption, options, autoLoad)` | `new NeoIniDocument(path, autoEncryption ? EncryptionType.Auto : EncryptionType.None, options, autoLoad)` |
| `new NeoIniDocument(path, encryptionProvider, options, autoLoad)` | `new NeoIniDocument(path, encryptionProvider, options, autoLoad)` — unchanged |
| `new NeoIniDocument(path, encryptionPassword, options, autoLoad)` | `new NeoIniDocument(path, encryptionPassword, options, autoLoad)` — unchanged |
| `new NeoIniDocument(path, encryptionPassword, encryptionProvider, options, autoLoad)` | `new NeoIniDocument(path, encryptionPassword, encryptionProvider, options, autoLoad)` — unchanged |

</details>

</details>

### Need help?
Refer to the [[FAQ]] or open an issue on GitHub.