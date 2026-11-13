<p align="center">
  <img src="https://raw.githubusercontent.com/amd989/widgets-for-opnsense/main/design/logo/widgets-for-opnsense.svg" alt="Widgets for OPNsense logo" width="80" height="80">
</p>

**Widgets for OPNsense** shows your OPNsense router's DHCP leases, live traffic and firewall rules in the Windows 11 Widget Board (Win+W), on the KDE Plasma 6 desktop and in the GNOME top bar.

Get it from the [Microsoft Store](https://apps.microsoft.com/detail/9PD1Z0HV5L04) on Windows 11, or from the [Linux packages](Linux#linux-packages) on Debian, Ubuntu, Fedora and EL9. Try the widgets in your browser on the [live demo](https://amd989.github.io/widgets-for-opnsense/).

## Getting started

1. [Create an OPNsense API user](OPNsense-API-User) with read access to what the widgets need.
2. Install the app, then add the widgets and connect them to your router: [Setup](Setup) (Windows) or [Linux](Linux) (KDE Plasma, GNOME).
3. Something not working? See [Troubleshooting](Troubleshooting).

## Pages

| Page | What's in it |
|------|--------------|
| [Widgets](Widgets) | What each widget shows at each size |
| [Setup](Setup) | Adding the widgets on Windows, connection settings, where settings and keys are stored |
| [Linux](Linux) | Packages, KDE Plasma 6 widgets, GNOME Shell top bar button |
| [OPNsense API User](OPNsense-API-User) | A least-privilege API user and the privileges each widget needs |
| [Troubleshooting](Troubleshooting) | Error messages, logs, resetting everything |
| [Building from Source](Building-from-Source) | Building and deploying the Windows MSIX yourself |
| [Development](Development) | Adding a widget, project structure, tech stack |

> [OPNsense](https://opnsense.org)® is a registered trademark of Deciso B.V. This project is not affiliated with or endorsed by Deciso B.V. or the OPNsense project. The name is used with their permission.
