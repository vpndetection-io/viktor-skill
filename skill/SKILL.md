---
name: vpndetection
description: Check IP addresses with VPNDetection, one or a whole export of sign-ups, logins, orders or log lines, and say whether each is a VPN, a residential, datacenter, mobile or public proxy, a Tor node, a privacy relay, hosting, a CDN or a bot, and who runs it. Use when someone shares IP addresses, a log or a CSV and asks whether they're anonymized, risky or from a VPN or proxy, or asks for help spotting fraud, abuse or account sharing by network, or asks how big a VPN service is.
---

# Check IP addresses with VPNDetection

The tools come from VPNDetection's MCP server, `https://mcp.vpndetection.io/mcp`. If no connected integration offers `lookup_ip`, ask the person to connect it: Integrations, Add Custom, MCP Server, that URL, Authentication left on Detect automatically, then sign in with their VPNDetection account when asked. A free key, with no card, is enough to start. Don't look addresses up any other way. Until it's connected, say that you can't check, and don't describe an address from memory.

## A few addresses

1. Collect every IPv4 and IPv6 address in the message, the thread or the file, and drop duplicates. If there are none, ask for them.
2. For one address call `lookup_ip`. For more, call `lookup_ips` once with the whole list: it batches long lists itself, so never loop over `lookup_ip`. A list of more than 10 needs a paid plan: on any other key all of it comes back refused, so say so and offer to check the 10 that matter most. Before a list of more than 50, read `my_entitlement`: if it's longer than what's left of the quota, give both numbers and ask. Past the quota, lookups are billed, up to `hard_limit` if there is one, and then they stop being answered. If a log line pairs an address with its client's user agent, pass it: `user_agent` on `lookup_ip`, or `user_agents` keyed by address on `lookup_ips`.
3. A list comes back short: totals, what the flagged addresses have in common, then a row for every address, flagged ones first. `counts` puts an address under its first kind only, so read how many are hosting, or residential proxies, in `counts_overlapping`, or in `counts` if that's missing. In a row, `kinds` are the flags in `references/categories.md` without their `is_`, the most telling first, and `also` holds the ones that flag nothing. `provider` names who is behind the first kind. It's a good guess if `(likely)` follows, and only what a bot claimed if `(spoofed)`, `(declared)` or `(undeclared)` does. If you passed user agents, `agent` is the verdict on each and `agents` counts them: a `spoofed` one goes with the flagged rows even when its `kinds` is empty, and an empty or missing `agent` wasn't checked. When the row isn't enough, such as to say when a VPN was last seen there or how sure a match is, ask again with those few addresses and `detail: "full"`.
4. Read `coverage` before you conclude anything. A field in `coverage.not_included` wasn't returned because of the key's plan, which isn't a "no": say "not covered by this key's plan", never "not a VPN". `my_entitlement` shows what the key covers.
5. An address with `is_bogon: true`, or `bogon` in a row's `also`, is private or reserved. Report it as internal, not as clean.
6. Reply in the thread you were asked in. One address gets a one-line verdict, then each positive flag with its provider where the result names one. Several get a short table of address, what it is, provider and notes, flagged ones first, then a line counting each category. Past about 20 rows, post the counts and the flagged rows, and attach the full table as a CSV.

## An export or a log

1. Find the client address in each record, not a server or proxy hop, and keep whatever identifies the record (user, email, order ID, timestamp) and any user agent beside it. Say which column you used.
2. Look up every distinct address with one `lookup_ips` call, as above, and read `coverage` first. The rows stop at 250 and `left_out` counts the rest, so for a longer list pass `detail: "rows"`. A category the key's plan doesn't cover wasn't checked, so never report a record as clean on it.
3. Join the rows back onto the records and sort them by what they are, reading each flag as `references/categories.md` says. A record whose address has no row, and isn't in `left_out`, wasn't checked: write that in the reply and in the CSV, since a blank reads as clean.
4. Post a count of records per category, each under every kind it has (`lookup_ips` counts an address once, however many records share it), then the flagged records with their identifying fields, address, category, provider, country and network. Call out what shows only across records: one provider, network or address behind many accounts (`shared` names what several flagged addresses have in common), or bursts in time. Offer the joined table as a CSV.

You may also be offered `check_file`, which takes the whole file and gives it back as a CSV with the answers added. It sends VPNDetection everything in the file, emails and names included, so ask the person first. Tell them that the file is deleted as soon as it's read, the checked copy within two days and, if `my_entitlement` shows a free key, that only the 10 addresses that appear most get checked, though all of the file is sent. Every line has to be passed along, so it suits a short file that they want back with the answers in it. For a long one, or if they say no, send the addresses alone, as above. On a yes, name the client's column in `ip_column` when the file has several. The answer lists the first 100 rows, flagged ones first, and the CSV holds them all. Download it and attach it: the link alone works for a day, for anyone it's passed to. If that's all you can post, say so. A file that needs more lookups than the quota has left is refused, and the answer says what can be done. Pass all of it on, since the rest can be billed, and call again with `allow_past_quota: true` only where the answer offers that and they've said yes.

## A VPN by name

`lookup_provider` takes the name of a VPN or a privacy relay and says how many addresses it has, where they are, and how that changed in four weeks. Post the numbers with their day and a link to `page`, where they're published. The `top_` lists have the 10 biggest, so post the total as well. If it doesn't know for sure which service the name means, `provider` is empty: ask which of `others` they had in mind, then call it again with that one's `id`. If `provider` is filled and `others` has more, name the service you took and mention the rest.

## When a lookup fails

- In a list, `unanswered` counts the addresses that got no answer. `errors` says why, and names the first 10 for each reason, or every one with `detail: "rows"`. Show them all as unchecked and keep the rest.
- `unauthorized`: the connection needs signing in again, from Integrations.
- `quota_exceeded`: the organization's quota is used. Report the address as unchecked, and `my_entitlement` says when the quota resets.

A flag describes the network an address belongs to, not the intent of the person behind it. Present the evidence and leave the call to the person asking, unless they ask you to recommend one.
