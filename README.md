# IP Geolocation — Interactive Lesson

A self-contained, interactive HTML lesson explaining how IP geolocation works. No build step, no dependencies — just open `index.html` in a browser.

## What's inside

1. **The Big Picture** — animated pipeline: IP address → database lookup → location data → map dot
2. **Anatomy of an IP Address** — binary breakdown of any IPv4 address + interactive CIDR prefix slider
3. **The Geolocation Database** — simulated lookup against a fake IP-range database with animated row matching (demonstrates longest-prefix matching)
4. **Where Does the Data Come From?** — RIR allocations, BGP routing, ISP infrastructure, user-contributed data, latency analysis
5. **How Accurate Is It?** — animated accuracy meters (country ~95% → coordinates ~25%) with accuracy-radius visualization
6. **When It Goes Wrong** — interactive VPN demo plus mobile NAT, corporate gateways, satellite internet, and cloud hosting caveats
7. **Quiz** — 5 questions with instant feedback

## Usage

Open `index.html` in any modern browser, or serve the repo with GitHub Pages (Settings → Pages → deploy from `main`).

## How IP geolocation actually works (summary)

There is no GPS inside an IP address — geolocation is inference built from:

| Method | Accuracy |
|--------|----------|
| RIR allocations (WHOIS/RDAP) | Country/region |
| BGP routing tables | City/PoP |
| ISP infrastructure data | City |
| User-contributed ground truth | Varies |
| Latency/traceroute heuristics | Rough |

Vendors (MaxMind, IPinfo, DB-IP) compile these sources into databases mapping CIDR blocks to locations. Accuracy degrades from country (~95%) to city (~55%) to coordinates (~25%), and breaks entirely with VPNs, mobile carrier NAT, and anycast.
