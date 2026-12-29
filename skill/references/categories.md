# Reading each flag

A list's rows drop the `is_`: `vpn` there is `is_vpn` here.

- `is_resproxy`, `is_mobproxy`: a residential or mobile proxy. The address looks like a home or phone connection but is resold, which is the strongest signal of the set.
- `is_vpn`, `is_tor`: a VPN or a Tor node. Deliberate anonymization, common among ordinary privacy-minded people too. `is_tor` is true for every address of Tor's, whatever its part in the network, so write "Tor node", never "Tor exit".
- `is_dcproxy`, `is_hosting`: a datacenter proxy or a hosting range. Usually automation, scripts or servers rather than a person at a device.
- `is_ispproxy`, on a paid plan: a proxy server in a datacenter on address space an internet provider registers, so it can pass for a home connection. Weigh it more softly than a datacenter proxy. Where the result carries the `ispproxy` detail, `confidence` is `high` when the address is surely an ISP proxy, `medium` when it likely is, and `low` where we're less sure than that. Below `high`, `provider_name` is only the likely operator.
- `is_pubproxy`: a public proxy anyone can use for free, read like a datacenter proxy. A recent `pubproxy.last_usable` counts for more than the match alone, since most public proxies work only some of the time.
- `is_relay`: a privacy relay such as iCloud Private Relay, or a company's web gateway such as Zscaler. Ordinary people with a privacy setting on, or at work. Weigh it lightly. Its address is often hosting too, and sometimes a proxy, so where a count of either has relays in it, say how many.
- `is_cdn`: a CDN range, usually a service fetching on someone's behalf.
- `is_ssh`, `is_smtp`, `is_web`, `is_dns_resolver`: an SSH, mail or web server, or an open DNS resolver, answers on the address. Read it with `is_hosting`: a server, not a person.
- `is_anycast`: the address is announced from many places at once, as a public resolver's or a CDN's edge is. A person's own connection isn't.
- `is_carrier`, `is_satellite`: a mobile carrier's or satellite operator's space, named in `carrier.name` or `satellite.provider_name`. Many people share one address there, so several accounts behind one is expected. Neither is anonymization.
- `is_bittorrent`: a BitTorrent client was seen on the address in the last 90 days. Common at home; on a hosting range, a seedbox or a server. `bittorrent.indexer` true means a DHT indexer rather than people.
- `is_bot`, on a paid plan: an automated client uses the address. `bot.provider_name` says whose, and `bot.identity` how far to trust it: `verified` (the operator vouches for the address), `declared`, `spoofed` (it claimed a bot whose operator vouches for other addresses) or `undeclared` (it hides as a browser). Flag `spoofed` and `undeclared`.
- `user_agent`, on a paid plan when you passed one: `agent` names what it claims to be, and `verdict` whether the address bears it out. `verified` is that crawler for real, `spoofed` a client forging a bot's agent, `unverifiable` a bot no published list confirms, `not_bot` a browser, an app or a script. A result without `user_agent` didn't check the agent.

Every result also carries `hostname`, `location` (country, continent and timezone, and the city on a paid plan) and `asn` (number, name, country, announced prefix and `rpki_status`), and a paid plan adds `asn.type` and `company` (who uses the address, with a `type` of hosting, isp, business, education or government). None is a verdict, but each groups records: a country that doesn't match the account's, an `rpki_status` of `invalid`, or one network or company behind many accounts.
