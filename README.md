# [<img src="https://s3.vpndetection.io/vpndetection-public/brand/mark.svg" alt="VPNDetection" height="28"/>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=viktor-skill) VPNDetection Skill for Viktor

[![license](https://img.shields.io/github/license/vpndetection-io/viktor-skill)](LICENSE)

The official [VPNDetection](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=viktor-skill) skill for [Viktor](https://viktor.com), the AI employee in Slack and Microsoft Teams. It lets Viktor check IP addresses in a chat, from one address to a whole export of sign-ups or log lines, and say which are VPNs, proxies, Tor, relays or hosting, and who runs them.

## Getting Started

Viktor reaches VPNDetection through its hosted MCP server. In Viktor, open Integrations, select Add Custom, choose MCP Server, and enter:

```
https://mcp.vpndetection.io/mcp
```

Keep Authentication on Detect automatically and select Connect, then sign in with your VPNDetection account. Then add the skill: on Skills, select Upload skill and drop this repo's `skill` folder, with `vpndetection` as its Folder name.

## What it sends

Viktor sends https://mcp.vpndetection.io/mcp the addresses it checks, the user agent a log gives for one, and the name of a VPN you ask about, under the account you signed in with. It asks you before it sends a whole file. Everything in the file then goes there, and we delete it as soon as it's read, and the checked copy within two days. The skill itself is plain Markdown and runs nothing. Our privacy policy is at [vpndetection.io/privacy](https://vpndetection.io/privacy?utm_source=readme&utm_medium=referral&utm_campaign=viktor-skill), and questions go to support@vpndetection.io.

## Other Libraries

There are official VPNDetection client libraries available for many languages including PHP, Python, Go, Java, Ruby, and many popular frameworks such as Django, Rails, and Laravel. See our GitHub at https://github.com/vpndetection-io for more.

## About VPNDetection

VPN Detection API: Accurate anonymity detection identifying VPNs, residential proxies, hosting servers, Tor nodes, CDNs, relays and more.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.vpndetection.io/vpndetection-public/brand/logo-dark.svg"><img src="https://s3.vpndetection.io/vpndetection-public/brand/logo.svg" alt="VPNDetection" height="40"/></picture>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=viktor-skill)

## License

This project is licensed under the [MIT License](LICENSE).
