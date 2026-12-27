# Connecting an agent

[Guide home](../README.md) · [한국어](../../docs/agents.md)

> The Windows version connects to **Hermes only**. See [Connecting on Windows](#connecting-on-windows). What this page says about accounts, fees, and keys also applies to Windows. There, the daily and developer views share one conversation, and if an environment variable that Liche inherits holds a key, the Hermes agent that answers it inherits the key too. The Windows version has no bot or folder chats. The rest of this page describes the Mac version.

Liche does not write the answers herself. **The AI agent you connect writes them**, and Liche shows the conversation and reacts with her face and gestures.

## Read this first

- **Accounts and fees are separate.** You arrange the agent's account, subscription, or API key with its service. Liche never asks for or stores sign-in details or keys. If an environment variable that Liche inherits holds a key, the agent she starts for Daily, Work, and bot chats inherits it too. Folder chats do not receive it. macOS starts Liche, so values set only in `~/.zshrc` or in Terminal do not reach her.
- **Liche connects through ACP.** ACP (Agent Client Protocol) is an open way to talk with agents. Claude Code and Codex connect through a connector (`claude-agent-acp` and `codex-acp`).
- **Your conversation goes to the agent.** The agent may send it to its AI service to write an answer. See [Privacy and data](privacy.md).
- **You connect one agent at a time.** Daily, Work, and new bots all use this connection. You can also choose another agent for a single bot.

## Available agents

| Agent | ACP command Liche runs | macOS | Windows |
| --- | --- | --- | --- |
| Claude Code | `claude-agent-acp` | Install and connect with a button | Not supported |
| Codex | `codex-acp` | Install and connect with a button | Not supported |
| OpenClaw | `openclaw acp` | Prepare it with the commands shown, then connect | Not supported |
| Hermes | `hermes-acp` | Prepare it with the commands shown, then connect | The Hermes card in **연결 설정** (Connection settings) |
| Other ACP agents | The project's own ACP command | Enter the program yourself | Not supported |

Each project decides how its agent is installed, how you sign in, and which models you can use. These can change.

What you can do depends on the agent.

| Feature | Claude Code, Codex | OpenClaw, Hermes, others |
| --- | --- | --- |
| Daily and Work chats, chats with bots | Yes | Yes |
| [Drafting a bot](guides.md#making-a-bot) | Yes | No. Start with a blank bot and write it yourself |
| [Folder chat](folders.md#folder-chat) | Yes | No |

## Connecting on macOS

Connect an agent on the screen that appears when you first open Liche. To change it later, click **Settings › Connection › Switch AI**.

### Claude Code and Codex

1. If you do not have Node.js, click **Get Node.js**, install [Node.js](https://nodejs.org/en/download), and click **Look again**. Liche tells you if your version is too old.
2. Choose the agent under **Install and connect**. Liche runs the single `npm` command you see and installs the connector in your user folder (`~/.local`). No administrator password is needed.
3. If you need to sign in, Liche guides you next.
   - Copy the command you see and run it in Terminal. Sign in when the browser opens. The command is `codex login` for Codex and `claude auth login` for Claude Code. If that program is not installed on its own, you see a command that uses the one inside the connector.
   - After you sign in, click **Reconnect**.

If you already use Claude Code or Codex in Terminal, Liche uses that sign-in. She does not read or change the sign-in files. To install the programs yourself, see the official instructions: [Claude Code](https://code.claude.com/docs/en/setup), [claude-agent-acp](https://github.com/agentclientprotocol/claude-agent-acp), and [codex-acp](https://github.com/agentclientprotocol/codex-acp#installation).

In Daily, Work, and bot chats, if an environment variable that Liche inherits holds a Claude API key (`ANTHROPIC_API_KEY`), Claude Code uses that key instead of your subscription, and Anthropic bills you for it at API rates. If you set the key with `launchctl setenv` and want to use your subscription, wait until any answer ends, run these two lines in Terminal one after the other, and open Liche again.

```text
launchctl unsetenv ANTHROPIC_API_KEY
"/Applications/GUJO Agent Liche.app/Contents/Helpers/liche" quit
```

The second line also ends Liche's background service. **⋯ › 리체 끝내기** (Quit Liche) leaves that service running, and it keeps passing on the key you removed.

### OpenClaw + openclaw acp

Choose OpenClaw under **Use another AI** to see what to do first. Click **Copy**, run the command in Terminal, then click **Look again**.

OpenClaw talks through its gateway. After you install it, follow the [official installation instructions](https://docs.openclaw.ai/install) to set up a model, sign in, and start the gateway. The [official ACP instructions](https://docs.openclaw.ai/cli/acp) describe the connection.

### Hermes + hermes-acp

1. Install Hermes as described in the [official installation instructions](https://hermes-agent.nousresearch.com/docs/getting-started/installation). On a Mac, you can also use the command shown for Hermes under **Use another AI**.
2. Install the **ACP extra**. The basic installation does not include it. On a Mac, run the command Liche shows. If you changed the installation folder or use Windows, follow the [official ACP instructions](https://hermes-agent.nousresearch.com/docs/user-guide/features/acp). Their source folder example is for macOS and Linux, so do not paste it on Windows.
3. Run `hermes model` in Terminal to choose an AI provider and a model. Then choose Hermes in Liche.

### Other ACP agents

At the bottom of **Use another AI**, the field for developers takes the path or name of an ACP agent's program. Enter it and click **Connect**.

Liche looks for agents on your PATH and in the folders of Homebrew, `~/.local/bin`, and Node version managers. If yours is somewhere else, enter its full path in this field.

## Connecting on Windows

The Windows version connects to Hermes only.

1. Install Hermes and its [ACP extra](#hermes--hermes-acp) on Windows, then finish signing in and choosing a model. **Hermes installed only inside WSL cannot be connected.**
2. Click the Hermes card in the [connection settings window](first-run.md#windows-connection-settings). When it shows **연결됨** (Connected), you are done.

## Approval requests

When the agent asks before using a tool, the work window shows the name of that task with **Allow once** and **Reject**.

- Your answer covers **this one time**. Liche never makes a lasting rule such as "always allow".
- She waits until you answer. If you click **Stop** or the connection drops, open requests are cancelled.
- You approve only in the work window, not in a notification or on the card.

The agent and its mode decide what to ask. Liche starts Claude Code and Codex in a mode that asks you. If the connector refuses to switch to that mode, Liche does not connect and shows the reason. If the connector does not offer that mode, the agent follows its own settings and may not ask you.

### How Codex asks for approval

Liche starts Codex in a mode that **asks before it writes outside its working folder and the temporary folders or uses the network**. It does not ask about work inside its working folder. You cannot change this mode in Liche.

If you **Reject** a command that needs more access than its workspace allows, Codex may end without an answer. Tell it what to do instead.

### Claude Code's own settings in Liche

Liche starts Claude Code in a mode that asks before it edits files or runs commands. It may not ask about commands that only read. Your Claude Code sign-in and model settings are used. Your `CLAUDE.md`, hooks, skills, plugins, MCP servers, and permission rules are not loaded in Liche's chats. The Claude Code you use in Terminal is not affected. Put what Liche should always know in [Liche's guide](guides.md#liches-guide).

## Models and thinking depth by agent

Choose **Model** and **Thinking depth** under **Settings › Connection**. A choice applies to both Daily and Work. If the values brought over from the earlier version differ, you see the one for Daily, and Work keeps its own until you choose that setting. Each bot can have its own. Liche shows what the agent offers and never changes the agent's settings files.

| Agent | Model | Thinking depth |
| --- | --- | --- |
| Claude Code | The list from Claude Code | What the chosen model takes |
| Codex | The list from Codex | What the chosen model takes |
| OpenClaw | No choice. OpenClaw's own settings apply | What OpenClaw offers |
| Hermes | The list from Hermes | No choice |

The list appears after you connect. It depends on the agent's version and your account.

## Where the agent works

The agent works in `~/Liche/daily` for Daily, in `~/Liche/developer` for Work, and in each bot's own folder. If you ask for a file without naming a place, it may appear there.

## Changing or disconnecting an agent

Choose a new agent under **Settings › Connection › Switch AI**. You cannot switch while an answer is running or an approval request is open. Click **Stop** or wait until it ends.

- The new agent does not know your earlier conversation. The earlier chat stays in the work window.
- After you change the agent of a bot, the new agent answers from the next message.
- When you switch agents or quit Liche, she ends the agent she started and the commands that agent started.

If the connection fails, see [Troubleshooting](troubleshooting.md#when-the-connection-fails).
