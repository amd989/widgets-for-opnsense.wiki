Start with the debug log on your Desktop (`opnsense-widget-debug.log`). It records startup, configuration changes and every error with its full exception.

| Message in the widget | Likely cause |
|-----------------------|--------------|
| Authentication failed. Check your API key and secret. | Wrong key/secret, or the API user is missing a privilege (OPNsense returns 401/403 for both) |
| SSL certificate error. Enable 'Allow self-signed certificates' in settings. | Router uses a self-signed certificate and **Self-signed certs** is off |
| Cannot reach ... Check the URL and ensure OPNsense is running. | Wrong URL, router down, or blocked by a firewall |
| Request timed out. | Router busy or unreachable |
| DHCP lease API not available. | Neither ISC nor KEA returned leases. Check that a DHCP server is enabled and the user has the DHCP privilege |
| No *_apikey.txt found in Downloads. | Import Key found no key file in your Downloads folder |

Other tips:

- **Widget doesn't appear in Win+W:** signing out and back in restarts the Widget Board. If you built it yourself, confirm the Deploy step succeeded and that Developer Mode is on.
- **Traffic or Firewall empty:** they need a couple of samples first. Firewall shows "No firewall activity yet..." until rules have evaluations.
- **Reset everything:** delete `%USERPROFILE%\.opnsense-widgets\` and remove `OPNsenseWidgets/ApiCredentials` in Credential Manager (Control Panel > Credential Manager > Windows Credentials).


On Linux, read the service log with `journalctl --user -u opnsense-widgetsd` (GNOME Shell's own log: `journalctl --user -b /usr/bin/gnome-shell`).
