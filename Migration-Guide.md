# 🔄 Migration Guide · NeoIni

<details>
<summary><b>Migration Guide: from version 1.x</b></summary>

Version 2.0 contains several breaking changes. Follow these steps to update your code.

## 1. Renaming the main class
`NeoIniReader` → `NeoIniDocument`  
Simply replace all occurrences in your code.

<details>
<summary><b>🟢 Constructor Updates in Version 3.0</b></summary>

## 2. Updating constructors with boolean encryption parameter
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

## 3. Updating the options class
`NeoIniReaderOptions` → `NeoIniOptions`  
Update `using` statements and constructor calls.

## 4. Renaming reload methods
`ReloadFromFile()` → `Reload()`  
`ReloadFromFileAsync()` → `ReloadAsync()`

<details>
<summary><b>🟢 Optional steps</b></summary>

## 5. Using the new encryption abstraction
If you were using built-in encryption, nothing changes. For implementing custom encryption, see [[Link to documentation]].

## 6. Using custom hot-reload monitors
Hot-reload logic is now plugged in via `IHotReloadMonitor`. The standard file monitor works as before; you can pass your own monitor as the second parameter to `StartHotReload(interval, monitor)`.

</details>

## 7. Updating source generator references
The generator still creates extensions for `NeoIniDocument`. Your code using `Get<T>()` and `Set<T>()` will continue to work after step 1.

</details>

<details>
<summary><b>Migration Guide: from version 2.0</b></summary>

Version 3.0 contains several breaking changes. Follow these steps to update your code.

## 1. Updating constructors with boolean encryption parameter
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
Check the [[FAQ]] or open an issue on GitHub.