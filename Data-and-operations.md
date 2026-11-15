# Data and operations

## Database and configuration

SQLite defaults to `sbz-tasks.db` in the application's working directory. The launcher normally uses the `Sbz.WebUI` directory. Set `ConnectionStrings__Tasks` explicitly when you need a predictable absolute path or a separate test database.

| Environment variable | Purpose |
| --- | --- |
| `ConnectionStrings__Tasks` | SQLite connection string |
| `AdminBootstrap__UserName` | Username for first administrator provisioning |
| `AdminBootstrap__Password` | Password for first administrator provisioning |
| `AutoMapper__LicenseKey` | License key for the existing mapping configuration |

The application uses EF Core migrations at startup. The account migration preserves older tasks and leaves them unassigned. Use the administration panel to assign them.

## Backup and upgrade

1. Stop the app before copying the SQLite database.
2. Save a copy of the database in a backup location and record which checkout produced it.
3. Start the updated app against the intended database.
4. Confirm that sign-in works and that tasks appear in the expected personal or unassigned list.

Reverting to the earlier shared-list schema requires restoring a pre-upgrade backup. Test initialization and migrations use temporary databases.
