# GreenDPI Circumvention Wiki — Architecture & Quickstart

## Bypass Pipeline & Quickstart

1. **Adapter Setup:** Brings up a persistent Wintun Layer-3 interface with clean teardown on exit.
2. **DNS Resolution:** Resolves queries via DoH / encrypted transport to avoid ISP DNS interception.
3. **TLS Fragmentation:** Splits outbound TLS 1.3 ClientHello frames into 3 segments around the SNI midpoint.

Download the latest portable Win64 build from [Releases](https://github.com/ShinraBanshouNoRyuushin/GreenDPI-Circumvention/releases/latest).
