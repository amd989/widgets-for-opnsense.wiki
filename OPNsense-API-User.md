Don't use the root account. Create a user that can only read what the widgets need:

1. **System > Access > Groups**: create a group, for example `API Widgets`.
2. Edit the group and add the privileges below under **Assigned Privileges**.
3. **System > Access > Users**: create a user (or edit one) and add it to the group.
4. In that user, create an API key. OPNsense downloads it as a `*_apikey.txt` file, which **Import Key** can read.

Privileges per widget:

| Widget      | Endpoints called | Privilege to assign |
|-------------|------------------|---------------------|
| DHCP Leases (KEA) | `/api/kea/leases4/search` | **Services: DHCP: Kea(v4)** (`page-dhcp-kea-v4`) |
| DHCP Leases (ISC) | `/api/dhcpv4/leases/searchLease` | Search "DHCP" in the privilege picker. Usually **Status: DHCP Leases** or **Services: ISC DHCPv4** |
| Traffic     | `/api/diagnostics/interface/getInterfaceStatistics` | **Diagnostics: Netstat** (`page-diagnostics-netstat`) |
| Firewall    | `/api/firewall/filter/searchRule` | **Firewall: Rules [new]** (`page-filter-api`) |
|             | `/api/diagnostics/firewall/pf_statistics/rules` (falls back to `pf_statistics?section=rules`) | **Diagnostics: Firewall statistics** (`page-diagnostics-pf-info`) |
|             | `/api/diagnostics/interface/getInterfaceStatistics` | **Diagnostics: Netstat** (`page-diagnostics-netstat`) |

Privilege names change between OPNsense versions. If a widget shows an authentication error, search the privilege picker for the area (DHCP, Netstat, Firewall) and check the endpoint above against its URL patterns.

DHCP backend detection: the widget tries the ISC endpoint first. If it returns 404 or zero leases, it falls back to KEA.
