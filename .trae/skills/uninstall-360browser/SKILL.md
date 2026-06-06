---
name: "uninstall-360browser"
description: "Uninstalls 360 Safe Browser (360安全浏览器) and 360 Huabao (360画报) completely. Invoke when user wants to remove 360 browser or clean up 360 browser残留."
---

# Uninstall 360 Safe Browser

This skill completely removes 360 Safe Browser (360安全浏览器) and its bundled 360 Huabao (360画报) from a Windows system. Since 360 browser often lacks a proper uninstaller (the uninstall button is greyed out in Settings), this skill performs manual cleanup.

## Overview

360 Safe Browser installs itself in the user's AppData directory and registers in HKCU (not HKLM), which means:
- It does not appear in system-level uninstall registry
- The uninstall entry often has no `UninstallString`, making the Settings app uninstall button greyed out
- It bundles 360 Huabao (画报) as a screensaver/auto-start component

## Steps

### Step 1: Kill all 360 browser and related processes

```powershell
# Kill 360se browser processes
Stop-Process -Name "360se" -Force -ErrorAction SilentlyContinue

# Kill sesvc (360 browser service process that locks files)
Get-Process | Where-Object { $_.ProcessName -like "*sesvc*" -and $_.Path -like "*360se*" } | Stop-Process -Force -ErrorAction SilentlyContinue

# Kill 360huabao if running
Stop-Process -Name "360huabao" -Force -ErrorAction SilentlyContinue

# Verify processes are gone
Get-Process | Where-Object { $_.ProcessName -like "*360se*" -or $_.ProcessName -like "*sesvc*" -or $_.ProcessName -like "*360huabao*" }
```

If processes persist, use `taskkill /F /IM "360se.exe"` and `taskkill /F /IM "sesvc.exe"`.

### Step 2: Delete registry entries

```powershell
# Remove 360 browser uninstall entry (in HKCU, not HKLM)
reg delete "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\360se6" /f

# Remove 360 browser configuration registry
reg delete "HKCU\SOFTWARE\360se6" /f

# Remove 360 Huabao auto-start entry
reg delete "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" /v "360huabao" /f
```

### Step 3: Delete program files and user data

```powershell
# Remove 360 browser main program and data (installed in AppData\Roaming\secoresdk)
Remove-Item "C:\Users\Administrator\AppData\Roaming\secoresdk\360se6" -Recurse -Force

# Remove secoresdk parent directory if empty
Remove-Item "C:\Users\Administrator\AppData\Roaming\secoresdk" -Force -ErrorAction SilentlyContinue

# Remove 360 browser user data
Remove-Item "C:\Users\Administrator\AppData\Roaming\360se6" -Recurse -Force

# Remove 360 Huabao
Remove-Item "C:\Users\Administrator\AppData\Roaming\360huabao" -Recurse -Force
```

**Important**: If file deletion fails with "access denied" or "file in use", re-check for running processes (especially `sesvc.exe`) and kill them first, then retry.

### Step 4: Delete shortcuts

```powershell
# Remove Start Menu shortcuts
Remove-Item "C:\Users\Administrator\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\360安全浏览器" -Recurse -Force -ErrorAction SilentlyContinue
```

### Step 5: Verify cleanup

```powershell
# Registry should not exist
reg query "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\360se6" 2>&1
reg query "HKCU\SOFTWARE\360se6" 2>&1
reg query "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" /v "360huabao" 2>&1

# Directories should not exist
Test-Path "C:\Users\Administrator\AppData\Roaming\secoresdk"
Test-Path "C:\Users\Administrator\AppData\Roaming\360se6"
Test-Path "C:\Users\Administrator\AppData\Roaming\360huabao"

# No related processes should be running
Get-Process | Where-Object { $_.ProcessName -like "*360se*" -or $_.ProcessName -like "*sesvc*" -or $_.ProcessName -like "*360huabao*" }
```

All checks should return "not found" / False / empty.

## Key Paths Reference

| Item | Path / Registry Key |
|------|---------------------|
| Uninstall entry | `HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\360se6` |
| Browser config | `HKCU\SOFTWARE\360se6` |
| Huabao auto-start | `HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run\360huabao` |
| Browser program | `C:\Users\<user>\AppData\Roaming\secoresdk\360se6\Application\` |
| Browser user data | `C:\Users\<user>\AppData\Roaming\360se6\` |
| Huabao program | `C:\Users\<user>\AppData\Roaming\360huabao\` |
| Start Menu shortcuts | `C:\Users\<user>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\360安全浏览器\` |

## Notes

- 360 browser installs per-user (HKCU), not system-wide (HKLM), so admin rights are not strictly required but recommended
- The `sesvc.exe` process is a service component that locks DLL files - must be killed before file deletion
- 360 Huabao (画报) is a wallpaper/screensaver component that auto-starts with Windows
- This skill does NOT remove 360 Safe (360安全卫士) which is installed in `C:\Program Files (x86)\360\360Safe\` - that is a separate product
- Adapt `<user>` path for the actual username if not `Administrator`
