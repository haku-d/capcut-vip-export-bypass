# CapCut Export Patcher (CapCut PC 9.9.0.4252)

A self-contained, **Frida-free** PowerShell patcher that removes the VIP/Pro
export gates in CapCut by patching `VECreator.dll` in the **running process
memory**. Nothing on disk is modified. The patch is cleared when CapCut exits,
so re-run it after each CapCut restart.

---

## Demo

| Before                                                                                                                                                                                                                                                                                                                                                                                   | After                                                                                                                                                                                                                                                                                                                                                                                 |
| :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Stock CapCut — the Pro export gate stops the export                                                                                                                                                                                                                                                                                                                                      | Same project, patched with `apply-all.cmd` — the export completes                                                                                                                                                                                                                                                                                                                     |
| <video controls width="100%" title="CapCut export blocked by the Pro export gate" src="https://raw.githubusercontent.com/haku-d/capcut-vip-export-bypass/main/docs/videos/before-export.mp4">Your browser does not support the video tag. <a href="https://raw.githubusercontent.com/haku-d/capcut-vip-export-bypass/main/docs/videos/before-export.mp4">Download the video</a>.</video> | <video controls width="100%" title="Export completes after the patch is applied" src="https://raw.githubusercontent.com/haku-d/capcut-vip-export-bypass/main/docs/videos/after-export.mp4">Your browser does not support the video tag. <a href="https://raw.githubusercontent.com/haku-d/capcut-vip-export-bypass/main/docs/videos/after-export.mp4">Download the video</a>.</video> |

The patcher reporting each site's state:

<video controls width="720" title="apply-all.cmd running in a terminal" src="https://raw.githubusercontent.com/haku-d/capcut-vip-export-bypass/main/docs/videos/patcher-run.mp4">Your browser does not support the video tag. <a href="https://raw.githubusercontent.com/haku-d/capcut-vip-export-bypass/main/docs/videos/patcher-run.mp4">Download the video</a>.</video>

> Video sources point at `videos/`. Replace `haku-d` with the
> repository owner, then drop the `.mp4` files into `videos/`.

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

1. Extract this folder somewhere.
2. Do one of:
   - Double-click `apply-all.cmd` &rarr; patch running CapCut (starts it if closed).
   - Double-click `run.cmd` &rarr; close CapCut (graceful, then force after 20s),
     relaunch, and patch in one go.
   - Right-click `apply-all.ps1` &rarr; **Run with PowerShell**.
3. Optional one-shots (run from a Command Prompt in this folder):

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

## Support / full script

If this copy is missing something you need, or you want the full script, you can
support the project and get it sent back to you here:

**https://buymeacoffee.com/hakud**

Please leave your email address when you get in touch, and the full script will
be sent back to you directly.
