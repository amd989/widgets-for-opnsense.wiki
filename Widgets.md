Every widget comes in small, medium and large sizes. Pick the size from the widget's menu in the Widget Board.

## DHCP Leases

Shows the devices on your network, newest lease first, so you can see at a glance what just connected. Works with both ISC DHCP and KEA DHCP, detected automatically.

| Size   | Shows |
|--------|-------|
| Small  | Device count, number of new devices, one device card per page |
| Medium | Device count, new and active counts, 24h activity sparkline, 6 device cards per page |
| Large  | Same as medium plus reserved count, 10 device cards per page, MAC address on each card |

- Each card shows the hostname (or IP when there is no hostname), IP, vendor, and how long ago the lease started (`now`, `5m`, `3h`, `2d`).
- Cards are paged in a carousel, up to 5 pages.
- Status colors: **new** (under 5 minutes), **active** (under 1 hour), **reserved** (static mapping), **stale** (older).
- The sparkline is built from the widget's own refreshes, so it fills in over time while the widget runs.

## Traffic

Live throughput per interface. The WAN interface is detected by name (first interface with "WAN" in it, otherwise the first one).

| Size   | Shows |
|--------|-------|
| Small  | WAN download and upload speed with a small chart |
| Medium | WAN chart and LAN chart (LAN is the first interface with "LAN" in its name, otherwise the first non-WAN one) |
| Large  | Download and upload charts for every interface with a legend, current WAN speed, and total WAN bytes in and out |

Traffic samples every second and keeps the last 20 samples. Speeds are computed from byte counter deltas, so the first reading shows "Collecting data..." until there are two samples.

## Firewall

Top firewall rules by number of evaluations, as a donut chart. Rules outside the top N are folded into an "Other" slice.

| Size   | Shows |
|--------|-------|
| Small  | Donut plus the top 3 rules with their share |
| Medium | Donut, legend for the top 5 rules, total evaluations |
| Large  | Larger donut, two column legend for the top 10 rules, total evaluations and packets |

- Rule labels are resolved to the rule descriptions you set in OPNsense. Internal rules that only have a UUID with no matching rule are hidden.
- Only rules that apply to the interfaces the Traffic widget sees (or rules with no interface) are counted.
- Refreshes every second.
