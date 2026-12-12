# CapCut Export Patcher (CapCut PC 9.9.0.4252)

A self-contained, **Frida-free** PowerShell patcher that removes the VIP/Pro
export gates in CapCut by patching `VECreator.dll` in the **running process
memory**. Nothing on disk is modified. The patch is cleared when CapCut exits,
so re-run it after each CapCut restart.

---

## Demo

### Before

![Before demo: export blocked by the Pro gate](videos/before.gif)

### After

![After demo: export completes](videos/after.gif)

---

## Supported build

`VECreator.dll` **9.9.0.4252** only

```
SHA-256  48284a9900479102a4adcc49edba63721d16a8a4f5613782467b3d8797b0d394
size     288907688
```

Any other build is refused **safely**: the script prints the actual version and
hash and changes nothing. To support a different build you must add a verified
entry to `patch-mappings.json`. RVAs are **not** portable across versions and
require that build's `VECreator.dll` to derive and verify.

---

## Requirements

- Windows x64 (CapCut PC is 64-bit). Use the **64-bit** PowerShell.
- CapCut installed in the default per-user location
  (`%LOCALAPPDATA%\CapCut\Apps`). If CapCut is already running, the install
  path does not matter.
- If CapCut is running elevated, run this as Administrator.

---

## Usage

1. Rename `scripts/capcut-export-patcher-9.9.0.4252.cc` to
   `scripts/capcut-export-patcher-9.9.0.4252.zip`, then extract the ZIP somewhere.
2. Make sure CapCut is already installed.
3. Double-click `restart` to restart CapCut and apply the patch.
4. Optional one-shots (run from a Command Prompt in the extracted folder):

   | Command                             | Effect                                     |
   | :---------------------------------- | :----------------------------------------- |
   | `apply-all.cmd -VerifyOnly`         | only report each site's state, no writes   |
   | `apply-all.cmd -Restore`            | undo the patch (write original bytes back) |
   | `apply-all.cmd -BuildId 9.9.0.4252` | force a specific mapped build              |

---

## Files

| File                  | Purpose                                                     |
| :-------------------- | :---------------------------------------------------------- |
| `apply-all.ps1`       | the patcher/verifier (multi-version, driven by the mapping) |
| `apply-all.cmd`       | double-click wrapper for `apply-all.ps1`                    |
| `run.cmd`             | double-click wrapper: close &rarr; relaunch &rarr; patch    |
| `patch-mappings.json` | per-build patch registry (edit to add new builds)           |
| `measure-app.ps1`     | prints the installed `VECreator.dll` version/size/hash      |

---

## Safety / notes

- Process memory only; **no files are changed**. Reversible with `-Restore` or
  a CapCut restart.
- Do **NOT** run while an export is in progress (mid-flight byte changes caused
  a false "network error" once).
- If an "unsupported build" message appears, this CapCut version is not mapped.
  Run `measure-app.ps1` and report the printed version/hash to add support.

## macOS Version

A macOS version is also available for a small fee. To get in touch, email
[2tymotthang@gmail.com](mailto:2tymotthang@gmail.com) or use the support link
below.

---

## Exit codes

| Code | Meaning                                             |
| ---: | :-------------------------------------------------- |
|    0 | ok                                                  |
|    1 | a patch site failed                                 |
|    2 | not 64-bit PowerShell                               |
|    3 | CapCut not found (and auto-start path not found)    |
|    4 | `VECreator.dll` did not load in time                |
|    5 | `OpenProcess` failed (likely needs Administrator)   |
|    6 | could not close CapCut for `-Restart`               |
|    7 | unsupported `VECreator.dll` build (nothing written) |
|    8 | mapping file missing or invalid                     |

---

## ☕ Support the Project & Get the Full Script

If you find this project helpful and would like access to the full script, consider supporting my work by buying me a cup of coffee. Your support helps me continue improving and developing new features.

**[Buy me a coffee](https://buymeacoffee.com/hakud)**

Simply leave your email address when you make your contribution, and I'll send the full script directly to your inbox.

Thank you for your support. Every cup of coffee makes a difference!
