# Agent Liche User Guide

[한국어](../README.md)

Agent Liche is an AI assistant who lives on your desktop. Liche is a 3D character made with Unreal Engine who stands inside a translucent glass card. You talk with her in the work window. To open it, double-click Liche or click the chat icon at the top left of the card.

Liche's replies come from the AI agent you connect yourself. She exchanges messages with agents such as Claude Code, Codex, OpenClaw, and Hermes, and her expression follows what happens in the chat. In Work mode, she types on a laptop while the agent works. When the agent asks before it edits files or runs commands, you allow or reject it in the work window.

This guide is for buyers of [Agent Liche](https://app.gujo.io/products/287?lang=en) (product 287) from the Gujo store. The seller is Ranode.

> This guide describes the Mac version on sale now. If you keep using the earlier Mac version, whose app is named `Agent Liche.app`, see the [earlier guide](https://github.com/gujo-io/agent-liche-docs/blob/10195bc6e828c5bf0f4457245621089223f57481/en/README.md). Changes by version are in the [Changelog](CHANGELOG.md).

## Supported systems

| Platform | Supported systems | Signing |
| --- | --- | --- |
| macOS | macOS 14 or later, on an Apple Silicon (M1 or later) Mac | Developer ID signed and notarized by Apple |
| Windows | Windows 11 64-bit (x64), with a graphics card that supports DirectX 12 | Not code-signed. SmartScreen appears on first launch ([instructions](docs/install-windows.md#when-windows-protected-your-pc-appears-smartscreen)) |

- **Intel Macs, Windows 10, and ARM-based Windows are not supported.**
- The memory and storage you need are listed under system requirements on the [store product page](https://app.gujo.io/products/287?lang=en). Liche renders a 3D character continuously. On a laptop or an older Mac, we recommend the **Saver** [performance profile](docs/settings.md#performance) or the light **Dot** Liche.
- One purchase includes both the Windows and macOS downloads for this product. Agent accounts, subscriptions, and API fees are separate.

## Windows version

We sell the Windows version at the moment and are preparing a new one. It has fewer features than the Mac version and no code signature, so Windows shows a warning when you install it. We will announce the date once it is set.

See [Installing and uninstalling on Windows](docs/install-windows.md). The other pages mostly describe the Mac version. What is different on Windows is listed under [Differences from the Mac version](docs/install-windows.md#differences-from-the-mac-version).

## Quick start

1. Install Liche. Follow [macOS installation](docs/install-mac.md) or [Windows installation](docs/install-windows.md).
2. Prepare an AI agent to connect to Liche. Agents are not included with Liche, and each needs its own account or subscription. See [Connecting an agent](docs/agents.md) for your options. The Windows version connects to Hermes only.
3. Open Liche for the first time and follow the steps to connect your agent. See [First run](docs/first-run.md).
4. Write your first message and press `Enter` to send it. Press `Shift+Enter` for a new line.

## Guide contents

| Page | Contents |
| --- | --- |
| [Installing and uninstalling on macOS](docs/install-mac.md) | Downloading, checking files, moving to Applications, the Gatekeeper confirmation, permissions, uninstalling, and data locations |
| [Installing and uninstalling on Windows](docs/install-windows.md) | Downloading, checking files, first launch, SmartScreen and firewall dialogs, quitting, uninstalling, data locations, and differences from the Mac version |
| [First run](docs/first-run.md) | First setup, your first chat, reply waiting times, basic controls, and why Liche cries or dozes |
| [Connecting an agent](docs/agents.md) | Available agents, connection steps, approval requests, and models and thinking depth by agent |
| [Liche's guide and bots](docs/guides.md) | The text that sets Liche's personality and tone, bots that do one job, and where their files are |
| [Asking your folders](docs/folders.md) | Registering and searching folders, folder chats, and folder groups |
| [Settings](docs/settings.md) | The settings in the work window, how Liche looks and moves, and performance |
| [Privacy and data](docs/privacy.md) | What stays on your computer, the complete list of external connections, and deleting data |
| [Troubleshooting](docs/troubleshooting.md) | What to do when the connection fails, by reason; frequently asked questions; known issues |
| [Updating](docs/updates.md) | Switching to a new version, moving from the earlier Agent Liche, and going back |
| [Changelog](CHANGELOG.md) | Changes and known issues by version |
| [Third-party notices](legal/third-party-notices.md) | Other companies' software and fonts included with Liche, and notice file locations |
| [Emotion judgment (JEV)](docs/jev.md) | An optional feature of the earlier Mac version. The current version does not have it |

## Getting help

Contact us below if you have a problem. On the Mac version, use **Settings › About › Make a diagnostics file** to make a zip file for support. It leaves out chat history and attachments, masks chat text and keys left in the logs, and is not sent anywhere. Check its contents, then attach it yourself. Also see [What to include when contacting support](docs/troubleshooting.md#what-to-include-when-contacting-support).

- Email: help@ranode.net
- Support: https://support.gujo.io
- Phone: 010-2193-6227 (weekdays, 10 a.m. to 6 p.m.)

## Terms and policies

- [End User License Agreement (EULA, Korean)](../legal/eula.md)
- [Terms of Service](https://account.gujo.io/en/terms)
- [Refund Policy](https://account.gujo.io/en/refund)
- [Privacy Policy](https://account.gujo.io/en/privacy)
