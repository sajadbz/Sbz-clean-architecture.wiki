# Getting started

Install the [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). For Windows IDE use, install a compatible [Visual Studio version](https://learn.microsoft.com/en-us/dotnet/core/install/windows#net-versions-and-visual-studio) with **ASP.NET and web development**.

Run these commands from a terminal.

```powershell
git clone https://github.com/sajadbz/Sbz-clean-architecture.git
cd Sbz-clean-architecture
dotnet dev-certs https --trust
dotnet run --project Sbz.WebUI --launch-profile Sbz.WebUI
```

On Windows, use the `Sbz.WebUI` launch profile in Visual Studio as well. Open [the home page](https://localhost:5001/), select **Create account**, then open **Tasks**. Use the HTTPS URL so the authentication cookie can be set.

The app creates a SQLite database and applies migrations on startup. Regular registration creates a member account. See [Create the first administrator](Create-the-first-administrator) for the administrator setup and [Data and operations](Data-and-operations) for configuration.
