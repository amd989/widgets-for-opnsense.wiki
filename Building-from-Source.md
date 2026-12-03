Most people should install from the [Microsoft Store](https://apps.microsoft.com/detail/9PD1Z0HV5L04). To build and deploy it yourself you need:

- Windows 11 with **Developer Mode** enabled (Settings > System > For developers), needed to deploy an unsigned MSIX
- Visual Studio 2026 with the **.NET desktop development** and **Windows App SDK** workloads
- .NET 10 SDK or later
- An OPNsense router reachable from your PC, and an API key for it (see [OPNsense API user](OPNsense-API-User))

Build the provider:

```bash
dotnet build src/OPNsenseWidgets/OPNsenseWidgets.csproj
```

Deploy the MSIX:

1. Open `OPNsenseWidgets.slnx` in Visual Studio.
2. Pick the platform (`x64` or `ARM64`).
3. Right-click **OPNsenseWidgets.Package** > **Deploy**.

The widgets then show up in the Widget Board under **Widgets for OPNsense**.
