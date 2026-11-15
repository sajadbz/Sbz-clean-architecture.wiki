# Create the first administrator

On Windows, open PowerShell in the repository root and run the setup script.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\Start-WithAdmin.ps1
```

1. Press Enter to use `admin`, or enter an unused username.
2. Enter a fresh password. Input is hidden. Use 12 to 128 characters with uppercase and lowercase letters, a digit, and a symbol.
3. After startup, sign in at [the local admin panel](https://localhost:5001/admin).
4. Stop the app with Ctrl+C. For later runs, start it normally and sign in with the same credentials.

```powershell
dotnet run --project Sbz.WebUI --launch-profile Sbz.WebUI
```

For manual provisioning, set `AdminBootstrap__UserName` and `AdminBootstrap__Password` in the process environment before starting. Clear both environment variables once provisioning succeeds. Keep the password out of source control and terminal command arguments.

The account is saved in the SQLite database used by that run. If `admin` is already a regular user, choose another unused username. Bootstrap preserves existing passwords and refuses to promote an existing regular account.
