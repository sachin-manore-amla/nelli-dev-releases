# Nelli-Dev releases

Downloads for **Nelli-Dev**, the Znode customization engineer for Claude Code. This repository holds release files only; it contains no source code.

## Install or update
1. Open the latest release: https://github.com/sachin-manore-amla/nelli-dev-releases/releases/latest
2. Download `NelliDev-Setup-<version>.exe` and run it.
   - First install: enter the licence key Znode sent you.
   - Update: run the newer setup over the installed one; your licence and settings are kept.
3. Restart Claude Code.

Nelli-Dev checks this page once a day and tells you in Claude Code when a newer version is available.
The check downloads only `latest.json` (signed by Znode) and sends no personal or project data.
Set the environment variable `NELLIDEV_UPDATE_CHECK=off` to turn it off.

## Files in each release
| File | What it is |
|---|---|
| `NelliDev-Setup-<version>.exe` | The code-signed setup wizard |
| `latest.json` | Signed update information read by the daily update check |

A licence from Znode is required to use Nelli-Dev.
