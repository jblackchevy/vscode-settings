# VS Code Settings

My Visual Studio Code configuration backup.

## Contents

- `settings.json` — User settings
- `extensions.txt` — Installed extensions list

## Restore Extensions

```bash
cat extensions.txt | xargs -L 1 code --install-extension
```

Or on Windows PowerShell:

```powershell
Get-Content extensions.txt | ForEach-Object { code --install-extension $_ }
```
