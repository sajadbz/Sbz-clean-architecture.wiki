Use this guide to create the first administrator for a local checkout of Sbz Clean Architecture.

1. Open PowerShell in the repository root. If your checkout does not contain `scripts/Start-WithAdmin.ps1` yet, use the branch from [PR #28](https://github.com/sajadbz/Sbz-clean-architecture/pull/28).
2. Run:

   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\Start-WithAdmin.ps1
   ```

3. Press Enter to use `admin`, or enter an unused username. Type a fresh password when prompted. It is hidden while you type. Use 12 to 128 characters, including uppercase and lowercase letters, a digit, and a symbol.
4. When the application starts, open [the local admin panel](https://localhost:5001/admin) and sign in with the credentials you chose.

The account is saved in the SQLite database used by that run. After the first successful sign-in, stop the application with Ctrl+C. For future runs, start it normally and use the same credentials:

```powershell
dotnet run --project Sbz.WebUI
```

If `admin` is already registered as a regular user, choose a different unused username. The setup leaves existing passwords and roles intact.
