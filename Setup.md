How to add the widgets on Windows 11 and connect them to your router. For KDE Plasma and GNOME, see [Linux](Linux). You need an API key first: see [OPNsense API User](OPNsense-API-User).

## Add a widget

1. Press **Win+W**, click **+** (Add widgets) and add **DHCP Leases**, **Traffic** or **Firewall**.
2. A new widget shows a welcome card. Open the widget's **...** menu > **Customize**.
3. Fill in the form:

   | Field             | What to enter |
   |-------------------|---------------|
   | URL               | Router address, for example `https://192.168.1.1` |
   | Key               | API key |
   | Secret            | API secret (masked) |
   | Self-signed certs | Leave on unless your router has a certificate Windows trusts. On by default. |
   | Interval          | Refresh interval in seconds, 10 to 300 (default 30) |

4. Click **Test** to check the connection, then **Save**.

**Import Key:** instead of typing the key and secret, download the API key file from OPNsense and click **Import Key**. It reads the newest `*_apikey.txt` in your Downloads folder (format `key=...` and `secret=...` on separate lines) and stores the values.

Notes:

- All widgets share one router configuration. Configuring one configures them all.
- The Interval setting applies to the DHCP Leases widget. Traffic and Firewall always refresh every second.
- Widgets only refresh while they are visible in the Widget Board.
- **Test** always queries the DHCP lease API, so the API user needs the DHCP privilege for Test to pass, even when you are configuring Traffic or Firewall.

### Where things are stored

| What            | Where |
|-----------------|-------|
| API key/secret  | Windows Credential Manager, generic credential `OPNsenseWidgets/ApiCredentials` (encrypted by Windows) |
| Settings        | `%USERPROFILE%\.opnsense-widgets\settings.json` |
| Debug log       | `%USERPROFILE%\Desktop\opnsense-widget-debug.log` |

Settings and credentials live outside the MSIX package, so they survive reinstalling the app.

`settings.json` example:

```json
{
  "hostUrl": "https://192.168.1.1",
  "refreshIntervalSeconds": 30,
  "allowSelfSignedCertificates": true,
  "dhcpBackend": "auto"
}
```

`dhcpBackend` is not used yet. The backend is always auto-detected.
