<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/agent-sandboxes-banner-dark.png">
  <img src="docs/social/agent-sandboxes-banner-light.png" width="840" alt="Agent Sandboxes: run an agent in a disposable VM. Review the diff, then keep or discard.">
</picture>

[![Release](https://img.shields.io/github/v/release/zyvorai/agent-sandboxes?label=release&color=0071e3)](https://github.com/zyvorai/agent-sandboxes/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/agent-sandboxes/) &nbsp;·&nbsp; [Documentation](#documentation) &nbsp;·&nbsp; [Licence and trial](docs/LICENSING.md)

</div>

A native macOS 27 menu-bar app that runs a coding agent in a throwaway VM, shows exactly what it changed as a diff, and lets you keep or discard the result.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/ux/review-dark.png">
  <img src="docs/ux/review-light.png" alt="The review window: changed files and a unified diff (sample data)." width="100%">
</picture>

*Screenshots are renders of the app's own views with invented sample data, not captures of a live session.*

## Quickstart

1. Download the DMG and its `.sha256` from the [latest release](https://github.com/zyvorai/agent-sandboxes/releases/latest). Developer ID signed and notarized by Apple.
2. Open the DMG and drag AgentSandboxes to Applications. See [docs/INSTALL.md](docs/INSTALL.md).

You need macOS 27 or later on Apple silicon. The app also works without a key.

## What you get

| Feature | What it does |
|---|---|
| **Templates** | Pick Debian 13, Agent micro, or a macOS guest, and a project folder. |
| **Stage** | The project is cloned with APFS copy-on-write; the VM mounts the clone, never your project. |
| **Run** | The agent command runs in the VM. When it ends the VM is deleted. |
| **Review** | Added, modified and deleted files with a unified diff each. |
| **Keep or discard** | Keep writes only the files you ticked. Edits you made to the project meanwhile are flagged as conflicts and skipped unless you overwrite. |
| **Policy and command line** | Project policy and guardrails, the `sbx` command and an MCP server. [Policy](docs/POLICY.md) · [Command line](docs/COMMAND-LINE.md) |

The VM engine is FluxVM, bundled. Only the `com.apple.security.virtualization` entitlement is used.

## Honest limits

This is an early release.

- Verified in 0.6.1: a real Linux guest boot through the whole stage, run, review, keep flow. The 0.7 builds have not been run against a real Linux VM.
- **Not verified:** macOS guest project mounting, IPSW install and boot. Apple allows at most **two** macOS guests at once; the app refuses a third.
- No vmnet (bridged/shared) networking and no USB passthrough.
- Apple silicon only.
- The windows have not been click-tested on a live desktop before release; screenshots are sample-data renders.

## Trial and licence

- A paid app with a 30-day trial. **It never disables a feature**: without a key everything works and a status line says so.
- **30-day trial key, or a paid licence: sales@zyvor.dev.** Price: INR 3,999 per Mac per year incl. 18% GST in India (about US$40 excl. tax outside India). Teams of 5 or more Macs: INR 3,399 per Mac per year (about US$34 excl. tax), minimum 5 Macs (INR 16,995, about US$171), by invoice.
- Terms: [Zyvor Production Licence v2.0](LICENSE). See also [NOTICE](NOTICE) and [docs/LICENSING.md](docs/LICENSING.md).

**Payment:** INR 3,999 per Mac per year incl. 18% GST in India (about US$40 excl. tax outside India). Teams of 5 or more Macs: INR 3,399 per Mac per year (about US$34 excl. tax), minimum 5 Macs (INR 16,995, about US$171), by invoice. Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Pay online by UPI, card or netbanking; international cards work (charged in rupees). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo. Custom pricing: contact sales@zyvor.dev. Buy: [zyvor.dev/buy](https://zyvor.dev/buy#agent-sandboxes) (30-day trial first).

## Documentation

| Topic | Pages |
|---|---|
| Start | [Install](docs/INSTALL.md) · [FAQ](docs/FAQ.md) · [Website](https://zyvorai.github.io/agent-sandboxes/) |
| Use | [Policy and guardrails](docs/POLICY.md) · [Command line and MCP](docs/COMMAND-LINE.md) |
| Project | [Changelog](CHANGELOG.md) · [Security](SECURITY.md) · [Licensing](docs/LICENSING.md) |

**The Agent Sandboxes source code is private.** This repository holds the documentation, website and downloads.

Copyright © 2026 Zyvor AI Labs Private Limited · [zyvor.dev](https://zyvor.dev)

## License

**Free, with no order** ([Agent Sandboxes Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.
