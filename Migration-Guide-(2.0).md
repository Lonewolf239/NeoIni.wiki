# Migration Guide: from 1.x to 2.0

Version 2.0 introduces a few breaking changes. Follow these steps to update your code.

## 1. Rename the main class
`NeoIniReader` → `NeoIniDocument`  
Simply replace all occurrences in your code.

## 2. Update options class name
`NeoIniReaderOptions` → `NeoIniOptions`  
Adjust any `using` statements and constructor calls.

## 3. Rename reload methods
`ReloadFromFile()` → `Reload()`  
`ReloadFromFileAsync()` → `ReloadAsync()`

## 4. (Optional) Use new encryption abstraction
If you were using the built‑in encryption, nothing changes. To implement custom encryption, see [[Documentation Links]].

## 5. (Optional) Use custom hot‑reload monitors
The hot‑reload logic is now pluggable via `IHotReloadMonitor`. The default file monitor works as before; you can provide your own monitor by passing it to `StartHotReload(interval, monitor)`.

## 6. Update source generator references
The generator still creates extensions for `NeoIniDocument`. Your code using `Get<T>()` and `Set<T>()` will continue to work after step 1.

## Need help?
Check the [[FAQ]] or open an issue on GitHub.