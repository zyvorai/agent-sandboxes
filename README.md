<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Agent Sandboxes: run an agent in a disposable VM. Review the diff, then keep or discard.">

[![Release](https://img.shields.io/github/v/release/zyvorai/agent-sandboxes?label=release&color=0071e3)](https://github.com/zyvorai/agent-sandboxes/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/agent-sandboxes/) &nbsp;·&nbsp; [Documentation](#documentation) &nbsp;·&nbsp; [Licence and trial](docs/LICENSING.md)

</div>

<p align="center"><b>Give a coding agent a whole VM, not your laptop.</b></p>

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

<table>
<tr>
<td width="33%" valign="top">

**Templates**

Pick Debian 13, Agent micro, or a macOS guest, and a project folder.

</td>
<td width="33%" valign="top">

**Stage**

The project is cloned with APFS copy-on-write; the VM mounts the clone, never your project.

</td>
<td width="33%" valign="top">

**Run**

The agent command runs in the VM. When it ends the VM is deleted.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**Review**

Added, modified and deleted files with a unified diff each.

</td>
<td width="33%" valign="top">

**Keep or discard**

Keep writes only the files you ticked. Edits you made to the project meanwhile are flagged as conflicts and skipped unless you overwrite.

</td>
<td width="33%" valign="top">

**Policy and command line**

Project policy and guardrails, the `sbx` command and an MCP server. [Policy](docs/POLICY.md) · [Command line](docs/COMMAND-LINE.md)

</td>
</tr>
</table>

The VM engine is FluxVM, bundled. Only the `com.apple.security.virtualization` entitlement is used.

## How it works

```mermaid
flowchart LR
  P[Your project] -- APFS clone --> C[Staged copy]
  C -- mounted --> V[[Disposable VM<br/>agent runs here]]
  V --> D{Review the diff}
  D -- keep ticked files --> P
  D -- discard --> X[Nothing changes]
```

The VM is deleted when the agent command ends.

## Honest limits

This is an early release.

- Verified in 0.6.1: a real Linux guest boot through the whole stage, run, review, keep flow. The 0.7.1 download has not been run against a real Linux VM.
- **Not verified:** macOS guest project mounting, IPSW install and boot. Apple allows at most **two** macOS guests at once; the app refuses a third.
- No vmnet (bridged/shared) networking and no USB passthrough.
- Apple silicon only.
- The windows have not been click-tested on a live desktop before release; screenshots are sample-data renders.

## Documentation

| Topic | Pages |
|---|---|
| Start | [Install](docs/INSTALL.md) · [FAQ](docs/FAQ.md) · [Website](https://zyvorai.github.io/agent-sandboxes/) |
| Use | [Policy and guardrails](docs/POLICY.md) · [Command line and MCP](docs/COMMAND-LINE.md) |
| Project | [Changelog](CHANGELOG.md) · [Security](SECURITY.md) · [Licensing](docs/LICENSING.md) |

**The Agent Sandboxes source code is private.** This repository holds the documentation, website and downloads.

Copyright © 2027 Zyvor AI Labs Private Limited · [zyvor.dev](https://zyvor.dev)

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.

The app runs without a key; for a 30-day trial key write to sales@zyvor.dev. No data is lost when it ends.
