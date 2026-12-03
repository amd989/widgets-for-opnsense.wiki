The same widgets run on KDE Plasma 6 and as a GNOME Shell top bar button, through a small user service, `opnsense-widgetsd`.

## Linux packages

On Debian, Ubuntu, Fedora and EL9-based distributions (x86_64 and arm64), install from [packages.alejandro.md](https://packages.alejandro.md):

```bash
curl -fsSL https://packages.alejandro.md/setup.sh | sudo sh
```

```bash
sudo apt install opnsense-widgets
```

```bash
sudo dnf install opnsense-widgets
```

The package installs the service, the KDE Plasma widgets and the GNOME Shell extension system wide, and enables the service for every user's graphical session. Log out and in again (or run `systemctl --user start opnsense-widgetsd`), then add the Plasma widgets or enable the extension in the Extensions app. Upgrades restart the service in running sessions.

If you used `linux/install.sh` before, run `./linux/uninstall.sh` first: the copies it put under `~/.local` and `~/.config` take precedence over the packaged ones. The `.deb` and `.rpm` files are also attached to each [GitHub Release](https://github.com/amd989/widgets-for-opnsense/releases).

## KDE Plasma (Linux)

The same three widgets run on KDE Plasma 6. A small user service, `opnsense-widgetsd`, does what the Windows provider does: it polls OPNsense and serves the widget pages on `127.0.0.1:47820`. Each Plasma widget shows its page in an embedded browser.

Requirements: Plasma 6, Qt WebEngine for QML (Fedora: `qt6-qtwebengine`), and `secret-tool` (Fedora: `libsecret`) to keep the API key in KWallet or GNOME Keyring.

To install from source instead of the [packages](#linux-packages), build the daemon (from Windows or Linux, any machine with the .NET 10 SDK), then copy the `linux/` folder to the Linux machine and run the installer there:

```bash
dotnet publish src/OPNsenseWidgets.Linux -c Release -r linux-x64 -o linux/dist
```

```bash
./linux/install.sh linux/dist/opnsense-widgetsd
```

The installer puts the daemon in `~/.local/lib/opnsense-widgets/`, enables the `opnsense-widgetsd` systemd user service and installs three widgets: **OPNsense DHCP Leases**, **OPNsense Traffic** and **OPNsense Firewall**. Add them from the desktop with right-click > **Add or Manage Widgets**. On the desktop they show the widget itself; in a panel they show an icon that opens the widget.

Setup works like on Windows: a new widget shows **Connect your router**; click **Set up**. To change the connection later, right-click the widget > **OPNsense Connection**.

| What            | Where (Linux) |
|-----------------|---------------|
| API key/secret  | Desktop keyring through Secret Service (`secret-tool lookup service opnsense-widgets account api`). Without one, `~/.opnsense-widgets/credentials.json` (mode 600) |
| Settings        | `~/.opnsense-widgets/settings.json` |
| Log             | `journalctl --user -u opnsense-widgetsd` |

Notes:

- The service only answers on loopback and rejects requests addressed to other host names or coming from other sites, so web pages can't read your lease list through it.
- Widgets only refresh while a page is open (on the desktop, or a panel popup that is showing).
- To use another port, set `OPNSENSE_WIDGETS_PORT` in the service (`systemctl --user edit opnsense-widgetsd`) and the same port in each widget's settings.
- `./linux/uninstall.sh` removes the widgets and the service; `--purge` also removes settings and the stored key.

## GNOME (Linux)

GNOME has no desktop widgets, so on GNOME the widgets become a top bar button. It shows the device count (or WAN throughput, or just the icon) and a dot while new devices are around. Its menu has the newest devices, live traffic per interface and the busiest firewall rules. A notification pops up when a device joins the network for the first time.

It uses the same `opnsense-widgetsd` service as Plasma. Requirements: GNOME Shell 46 or newer and `secret-tool` (Fedora: `libsecret`). The same `install.sh` installs the GNOME Shell extension (`opnsense-widgets@alejandro.md`) when it finds GNOME Shell:

```bash
./linux/install.sh linux/dist/opnsense-widgetsd
```

Log out and in again so GNOME Shell sees the new extension, then enable it (the installer does this when it can):

```bash
gnome-extensions enable opnsense-widgets@alejandro.md
```

Set up the connection from the top bar button > **Settings…** (or the Extensions app). It has the same fields as the widgets' settings, including **Import Key from Downloads**. **Save and Test** saves and checks the connection in one step. The **Top Bar** page chooses what the button shows and turns notifications on or off.

Notes:

- Devices stay connected, so the count and notifications stay current. Traffic and Firewall only poll the router while the menu is open (Traffic also when the button shows throughput).
- Updating an enabled extension takes effect after logging out and in again.
- If the service uses another port, set the same port on the **Top Bar** page.
