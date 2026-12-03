Notes for working on the code. To build and deploy the Windows app, see [Building from Source](Building-from-Source).

## Adding a widget

1. Create `src/OPNsenseWidgets.Core/Widgets/<Name>/<Name>Widget.cs` implementing `IWebWidgetDefinition`.
2. Add the page under `Widgets/<Name>/Web/index.html`, using `../../Shared/Web/widget.css` and `widget.js` (files under `Web/` are embedded automatically). Add `SmallTemplate.json`, `MediumTemplate.json` and `LargeTemplate.json` (the fallback cards) under `Widgets/<Name>/Templates/`.
3. Add a `<Definition>` entry in `src/OPNsenseWidgets.Package/Package.appxmanifest` with `WebRequestFilter="https://opnsense-widget.test/*"`, so the board asks the app for the page.
4. Register it in both `Program.cs` files (Windows and Linux): `services.AddSingleton<IWidgetDefinition, <Name>Widget>();`
5. Add a line to the `widgets` list in `linux/plasmoids.sh` for the Plasma widget (used by `install.sh` and the packages).
6. For GNOME, add it to `DEFINITIONS` in `linux/gnome/daemon.js` and give it a section in `linux/gnome/indicator.js` (GNOME draws the menu natively from the same payload).
7. Re-render the widget picker screenshots with `design/capture-gallery.ps1` (serve the repo root on port 8766 first).

Keep in mind:

- Widget sizes are fixed by Windows (small 302x148, medium 302x306, large 302x464) and nothing scrolls. Everything must fit, in both the page and the fallback cards.
- The Widget Board already shows the widget name, so templates don't need a title.
- Set `RefreshIntervalSeconds` on the definition to override the global interval (Traffic and Firewall use 1).

## Project structure

```
src/
  OPNsenseWidgets.Core/         Shared by Windows and Linux (net10.0)
    Hosting/                    WidgetController (views, page messages, actions, refresh), IWidgetHost, WebAssets
    Api/                        OPNsense HTTP client (Basic Auth) and response models
    Configuration/              Settings file, credential store interface
    Widgets/                    One folder per widget: definition class, web page, fallback Adaptive Cards
    Templates/                  Shared fallback cards: Configuration, Error, Unconfigured
    Rendering/                  SkiaSharp renderers for the fallback cards
    Refresh/                    Background timer that refreshes visible widgets
    Logging/                    File logger for the debug log
  OPNsenseWidgets/              Windows widget provider (COM server, console app)
    Program.cs                  Entry point, DI setup, COM registration
    Provider/                   IWidgetProvider + IWidgetHost for the Widget Board, COM factory
    Platform/                   Credential Manager store, Downloads folder
  OPNsenseWidgets.Package/      MSIX packaging project (x64 + ARM64)
    Package.appxmanifest        COM server and widget definitions
  OPNsenseWidgets.Linux/        opnsense-widgetsd: Kestrel on 127.0.0.1, pages + WebSocket (PageHost)
linux/
  plasmoid/                     Plasma 6 widget template (plasmoids.sh stamps one per widget)
  gnome/                        GNOME Shell extension: top bar indicator, preferences, schema
  systemd/                      User service for opnsense-widgetsd
  packaging/                    deb and rpm: stage.sh lays out the system-wide tree, build-deb.sh, rpm spec
  install.sh, uninstall.sh      Per-user install from source
.github/workflows/release.yml   On a v* tag: build the packages, attach them to the release, publish
```

## Tech stack

- C# / .NET 10 (`net10.0-windows10.0.19041.0` for Windows, `net10.0` for Core and the Linux daemon)
- Windows App SDK 1.8 (widget provider APIs, web content widgets)
- HTML/CSS/JS widget pages, embedded in the app
- Adaptive Cards 1.5 as the fallback
- SkiaSharp for the fallback cards' chart and card images
- AdysTech.CredentialManager for Windows Credential Manager
- Linux: ASP.NET Core (Kestrel, WebSockets), Plasma 6 QML with Qt WebEngine, GNOME Shell extension (GJS, St, libsoup 3, libadwaita preferences), libsecret `secret-tool`
