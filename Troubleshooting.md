# Troubleshooting

| Symptom | Check |
| --- | --- |
| Visual Studio cannot target `net10.0` | Check the SDK with `dotnet --list-sdks`. Use a compatible [Visual Studio version](https://learn.microsoft.com/en-us/dotnet/core/install/windows#net-versions-and-visual-studio) or run the project from the CLI. |
| The browser does not trust localhost | Run `dotnet dev-certs https --trust` and reopen the HTTPS URL. |
| Admin menu is absent | Check that you created and signed into the Administrator account in the active database. See [Create the first administrator](Create-the-first-administrator). |
| Bootstrap says the username belongs to a regular account | Choose a new username. An existing administrator can also change roles in the management panel. |
| Existing tasks appear missing after upgrading | In the admin panel, open **Tasks** and select **Unassigned only**. Confirm the database path before creating another database. |
| A test build fails with a locked Debug DLL on Windows | Stop the Debug instance or run tests in Release with `dotnet test Sbz.sln -c Release`. |
| GitHub reports an unverified requirement | Open the Actions summary and test logs. The requirement needs a matching scenario and executed test evidence. |

Use [GitHub Issues](https://github.com/sajadbz/Sbz-clean-architecture/issues) for reproducible project issues. Use the repository's [Security page](https://github.com/sajadbz/Sbz-clean-architecture/security) to find its security reporting instructions.
