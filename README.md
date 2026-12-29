# Wireless Scope — suite overview

Client-side, on-device detection of **Evil Twin / Rogue AP** attacks for the UReCA
undergraduate research study (Penn State). The goal is an explainable detector that runs on
an ordinary **unrooted phone** — no monitor mode, no special hardware — and that explains
*why* it flagged a network, not just a yes/no.

**Detection-only.** Everything here is passive sensing plus ordinary client-side probes
made *after* joining a network. Nothing in the suite transmits raw frames, deauths, spams
beacons, or stands up a rogue AP.

## Approach

Exact-twin assumptions (matching PHY/MAC fingerprints) tend to fail in practice, so the
suite leans on **L3/L7 active probes** observed once connected — NAT/hop structure, carrier
routing, RTT and jitter, odd DNS/DHCP behavior, and TLS integrity — combined in a **hybrid
expert system**: hard rules (e.g. TLS MITM, DNS hijack) that force a Rogue verdict, plus a
weighted soft score for softer signals. A **RAIM** position-consistency check adds a
statistically principled outlier test where multi-anchor geometry is available.

## The four repos

| Repo | Platform / role | `collector` |
|------|-----------------|-------------|
| [wireless-scope](https://github.com/b-3llum/wireless-scope) | Rust reference: `ws-core` detection library (schema + rules + RAIM) and an egui GUI with live serial (Cardputer), the probe engine, and 2D/3D/graph/RAIM views | `mac` |
| [wireless-scope-mac](https://github.com/b-3llum/wireless-scope-mac) | Native macOS / SwiftUI front end; reads Wi-Fi via CoreWLAN (real RSSI/channel/band/security with no permission) | `mac-swift` |
| [wifi-sentinel-android](https://github.com/b-3llum/wifi-sentinel-android) | Kotlin / Compose; the real target — an unrooted-phone collector and on-device detector | `android` |
| [pocket-claude](https://github.com/b-3llum/pocket-claude) | M5 Cardputer firmware; companion device read over USB serial during collection (also an on-device Claude chat client) | — |

## One dataset, one core

The three detectors write a single append-only dataset — `~/wireless-scope-data/`
(`samples.jsonl`, the lossless canonical record, + `samples.csv`, a flattened view) — so
samples from macOS, the phone, and the egui tool **merge into one comparable set**. The
`collector` field records which tool produced each sample.

The detection core (feature schema, hybrid-rule weights/thresholds, RAIM) is kept in
**lockstep** across platforms: the Rust `ws-core`, the Kotlin port, and the Swift port use
identical snake_case JSON keys, enum wire values, and rule codes — so a given sample yields
the same verdict whatever collector recorded it. The Swift port ships 15 parity tests that
assert this match against the Rust reference.
