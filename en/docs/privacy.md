# Privacy and data

[Guide home](../README.md) · [한국어](../../docs/privacy.md)

> This page describes the Mac version. For Windows, see [Windows version](#windows-version) below.

This page explains what Liche leaves on your computer and when she connects to the outside. For your Gujo account and the store, the [Gujo Privacy Policy](https://account.gujo.io/en/privacy) applies.

## At a glance

- Your chat history and settings are saved on your computer. They are not uploaded to the seller's servers.
- Liche's replies come from the AI agent you connect. The agent may send your conversation to its AI service to write an answer.
- Liche does not send usage statistics or crash reports by herself.
- When a Daily or Work answer has a public web address, Liche opens that page to make a preview. You can turn this off.
- Liche does not connect to Liche on other computers. That feature is off at first and works only after you turn it on on both computers. See [Connecting to other devices](#connecting-to-other-devices) for what it opens.

## AI notice

**Liche's replies are made by the AI agent you connect.** Answers made by AI can be wrong. Check important information and anything the agent wants to run.

## What stays on your computer

| Information | What is saved |
| --- | --- |
| Chat history | The history of Daily, Work, bot, and folder chats, and copies of attachments. Folder chats are deleted 90 days after the last message |
| Index of registered folders | File and folder names, and search data made from Markdown text |
| Settings and card position | Display, notifications, performance, outfits, model and thinking depth, and the card's position and size |
| Connection | The path of the agent's program and its arguments. The agent's sign-in details and API keys are not saved |
| Texts of Liche and your bots | Personality, rules, memory, and skills. You can edit them, and the agent reads them |
| Logs and crash reports | Records needed to find problems, such as connection states and errors |

For the exact locations and how to delete them, see [Uninstalling on macOS](install-mac.md#7-uninstalling). **Settings › Language and notifications › Open the history folder** also opens the folder.

## External connections

This table lists every connection Liche makes herself. The program that draws the character does not connect to the internet.

| What | Where | When | What is sent | How to turn it off |
| --- | --- | --- | --- | --- |
| Link previews | Public web pages named in Daily and Work answers, and the address each page names for its picture | On from the start. When an answer has a web address, Liche connects without a click. Addresses in the messages you send are not opened | A request for the page and the picture. The site receives the address, including the values after a question mark. No cookies or sign-in details are sent. The site can see your IP address | Turn off **Settings › Language and notifications › Link previews** |
| Installing a connector | npm (`registry.npmjs.org`) | Only when you click the install button for Claude Code or Codex | A request for the connector | No connection is made unless you click |
| Liche on another device | In your own Tailscale network, computers of the same user and tagged devices you choose | Only when **Connect to other devices** is on on both computers. It is off at first | Names, sizes, and dates of files and folders, search words and results, text in registered folders, folder chats, the version, and two shared lists (trusted tagged devices and the app ranking). Daily, Work, and bot chats are not sent | Turn off **Settings › Advanced › Devices › Connect to other devices** |

Your browser opens the following when you click a button or link. It sends what browsers usually send when they open a page.

- The user guide, support, Node.js, and links in a chat
- **Check for a new version.** It opens the product page in the store. Liche does not check for new versions by herself.

The automatic update check and the [emotion judgment (JEV)](jev.md) of the earlier `Agent Liche.app` are not in the current Mac version.

### Connecting to other devices

This feature links Liche with Liche on another computer, so that you can search and read folders there. **It is off at first.** While it is off, Liche accepts no connection from another computer, sends nothing to one, and does not call Tailscale. If you do not need it, leave it off.

To use it, install Tailscale separately on both computers and turn on **Connect to other devices** under **Settings › Advanced › Devices** on each. You can switch it only in the Liche window of that computer. Once it is on, **all computers of the same Tailscale user are trusted**, without choosing or confirming them one by one. Tagged devices are trusted only if you check them under **Trusted tagged device**. Devices of other people and devices shared with you are refused.

While it is on, trusted devices can do the following on this computer, **without a question each time**:

- See the names, sizes, and dates of files in every folder, also folders you did not register.
- Read, change, and create text (Markdown) in registered folders, and register or unregister any folder by themselves.
- Use folder chats, which Claude Code or Codex on this computer answers, and read or delete the folder chats kept here.
- Approve or remove installed app connections, and turn automatic updates of Liche on or off. They can also change the list of trusted tagged devices, but a tagged device cannot.

There is more to know.

- Daily, Work, and bot chats do not go to another device.
- While it is on, the background service accepts connections as long as it runs, also after you choose **리체 끝내기** (Quit Liche). Turning the switch off ends open connections at once.
- A request from another computer is not passed on to a third one. But the list of trusted tagged devices and the ranking of your preferred apps are copied to every connected computer, and a change on one changes the others.
- The encryption of this link is Tailscale's.
- We have not yet tested it between two computers over the real Tailscale. When you turn it on for the first time, try it with folders that do not matter.

### The agents you connect

Claude Code, Codex, OpenClaw, Hermes, and others are **separate programs that run on your computer**. Liche passes on your messages, attachments, the texts of Liche and your bots, and your answers to approval requests. In a folder chat, the agent reads the text in that folder. The connections an agent makes are covered by the terms and policies of that program and its service. When you delete Liche, the agent and its records stay.

## Windows version

- Chat history, attachments, the connection, and settings are saved on your computer, not uploaded to the seller's servers. For the locations and how to delete them, see [Uninstalling on Windows](install-windows.md#6-uninstalling).
- Conversations go to the Hermes agent you connect. Hermes may send content to its AI service to create a reply.
- It does not check for new versions, makes no link previews, and has no emotion judgment (JEV) program.
- The old file sorting window sends a file's name and the name of its world to a server only if you put both that server's address and a key in environment variables. There is no default server.
- A firewall dialog may appear on first run. For the reason and what to do, see [When a firewall dialog appears](install-windows.md#when-a-firewall-dialog-appears).
- There is no diagnostic file. The `input.log` you send to support is the original log, and sensitive content in it is not masked. Check it yourself before sending.

## Creating a diagnostic file

Click **Settings › About › Make a diagnostics file** to make a zip file (`Liche-diagnostics-<date>-<time>.zip`) on your desktop. Liche only makes the file. She does not send it anywhere.

- **Included:** Liche's version, the operating system, the connection state, recent logs, crash reports from the last 30 days, and settings files.
- **Not included:** Chat history, drafts, attachments, the list of registered folders, and memory dumps.
- **Masked:** Chat text left in logs, keys and tokens, account and computer names, and user names in paths. For chat text, only its length stays.

Masking finds known patterns, so we cannot promise that it removes everything sensitive. Open the zip file and check it before you send it. You can take out any file you do not want to send. See [What to include when contacting support](troubleshooting.md#what-to-include-when-contacting-support).

## Notifications

When **Show the text** is on, Mac notifications show the beginning of an answer. If other people can see your screen, turn off **Settings › Language and notifications › Show the text**.

## Deleting data

| What to delete | How |
| --- | --- |
| Daily and Work history and attachments | **Settings › Language and notifications › Reset the character**. It asks first and cannot be undone |
| One folder chat | **Delete chat** in that chat |
| All of Liche's data | Quit Liche, then delete the data folders listed for [macOS](install-mac.md#7-uninstalling) or [Windows](install-windows.md#6-uninstalling) |
| The key of the earlier emotion judgment (JEV) | Delete the [keychain item](install-mac.md#what-the-earlier-agent-liche-leaves) |
| Data held by the agent | Follow that service's instructions and privacy policy |
