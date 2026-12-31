# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 1.1.4 - 2026-12-31

### Fixes

- Say that a DNS server answered on an address. The skill called every such address an open resolver ([`36ef70f`](https://github.com/vpndetection-io/viktor-skill/commit/36ef70fb8ba0e1d6ed9ea524c0b9af62d3b30550))

## 1.1.3 - 2026-12-29

### Fixes

- Count an address under every kind it is, not its first alone ([`62147aa`](https://github.com/vpndetection-io/viktor-skill/commit/62147aa7952831d2afb0b62f954f028d8a0a7e5a))
- Say how many of a hosting or proxy count are privacy relays ([`035bc05`](https://github.com/vpndetection-io/viktor-skill/commit/035bc0545d4d63b76f56bc6d325f986e128856b1))
- Say which addresses were never checked, in the CSV too ([`62147aa`](https://github.com/vpndetection-io/viktor-skill/commit/62147aa7952831d2afb0b62f954f028d8a0a7e5a))
- Say before a whole file goes that a free key has only 10 of its addresses checked, and attach the checked copy rather than its link ([`62147aa`](https://github.com/vpndetection-io/viktor-skill/commit/62147aa7952831d2afb0b62f954f028d8a0a7e5a))
- Report a client that forges a crawler's user agent, and say when an ISP proxy's operator is only likely ([`62147aa`](https://github.com/vpndetection-io/viktor-skill/commit/62147aa7952831d2afb0b62f954f028d8a0a7e5a))
- Ask which VPN service was meant when two share a name, and give the total beside a top 10 ([`62147aa`](https://github.com/vpndetection-io/viktor-skill/commit/62147aa7952831d2afb0b62f954f028d8a0a7e5a))

## 1.1.2 - 2026-12-29

### Fixes

- Ask before more than 50 lookups go past the quota, and tell a bot that only claims its name ([`b5356d5`](https://github.com/vpndetection-io/viktor-skill/commit/b5356d582b15dfe4a67b9b49df417846634d9445))

## 1.1.1 - 2026-12-29

### Fixes

- Count records rather than addresses, and pass a whole file along only when it is short ([`264f4bb`](https://github.com/vpndetection-io/viktor-skill/commit/264f4bba5e8820bd1a7a72d859d65bd6e7bbcff9))
- Ask before a long list goes past the quota, since that can be billed ([`264f4bb`](https://github.com/vpndetection-io/viktor-skill/commit/264f4bba5e8820bd1a7a72d859d65bd6e7bbcff9))

## 1.1.0 - 2026-12-29

### Features

- Size up a VPN service by its name ([`247f920`](https://github.com/vpndetection-io/viktor-skill/commit/247f92016b46ace19786391e09c42e9341e468ec))
- Read a list answered short, and ask before a whole file goes to VPNDetection ([`247f920`](https://github.com/vpndetection-io/viktor-skill/commit/247f92016b46ace19786391e09c42e9341e468ec))

### Fixes

- Flag glossary: say how much an ISP proxy weighs and how sure we are of it, and leave the decision to the reader ([`247f920`](https://github.com/vpndetection-io/viktor-skill/commit/247f92016b46ace19786391e09c42e9341e468ec))

## 1.0.2 - 2026-12-25

### Fixes

- Write "Tor node" of a Tor address, not "Tor exit": the flag covers every address of Tor's ([`7e7a73f`](https://github.com/vpndetection-io/viktor-skill/commit/7e7a73fb2f7d340d2bd1472994f3e745697e9276))
- Say that an address can't be checked until VPNDetection is connected, and don't describe it from memory ([`7e7a73f`](https://github.com/vpndetection-io/viktor-skill/commit/7e7a73fb2f7d340d2bd1472994f3e745697e9276))

## 1.0.1 - 2026-12-21

### Fixes

- Flag glossary: what each ISP proxy confidence means, medium included ([`b5e6a0f`](https://github.com/vpndetection-io/viktor-skill/commit/b5e6a0f68c327c53e983a5b70f0b377126357e54))

## 1.0.0 - 2026-12-17

### Features

- Check IP addresses with VPNDetection in Viktor ([`c9ad8c5`](https://github.com/vpndetection-io/viktor-skill/commit/c9ad8c58457d2e9c999b1cdce8dc391acf403256))
