# Windows self-extracting package

This optional packaging template converts a Windows ZIP (intermediate input only) into a solid LZMA2/7z payload and embeds it with an official `7zr.exe` into `Program.cs`.

- **Privileges & staged swap**: `app.manifest` requires `requireAdministrator` (matching the elevated Windows GUI that starts `HarborProxyCore.exe` directly). Installation extracts to a staged directory and swaps into the target directory (defaulting to `%LOCALAPPDATA%\Programs\HarborProxy`), retaining the previous tree only for rollback until install succeeds.
- **Upgrade & data boundaries**: upgrades remove the retired `HarborProxyHelperService`, preserve per-user HarborProxy application data, and install `7-Zip-LICENSE.txt` beside `HarborProxy.exe`.
- **Execution modes**: interactive double-click prompts for target directory and optional desktop `HarborProxy.lnk`; automated validation accepts `--silent`, `--target <directory>`, and `--shortcut` / `--no-shortcut`.
