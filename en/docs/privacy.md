# Privacy and data

[Guide home](../README.md) · [한국어](../../docs/privacy.md)

> This page describes the Mac version. For Windows, see [Windows version](#windows-version) below.

This page explains what Liche leaves on your computer and when she connects to the outside. For your Gujo account and the store, the [Gujo Privacy Policy](https://account.gujo.io/en/privacy) applies.

## At a glance

- Your chat history and settings are saved on your computer. They are not uploaded to the seller's servers.
- Liche's replies come from the AI agent you connect. The agent may send your conversation to its AI service to write an answer.
- Liche does not send usage statistics or crash reports by herself.
- When a Daily or Work answer has a public web address, Liche opens that page to make a preview. You can turn this off.
- Once a day, Liche checks the Gujo store for a new version. The store's server sees your IP address. You can turn this off.
- Liche does not connect to Liche on other computers.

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
| New version notice | The version file of the Gujo store (`https://app.gujo.io/products/287/latest.json`) | On from the start. It checks once a day and, if a check fails, tries again after 6 hours. No check before you finish the first setup | A request for that file. Your account, purchase, any device or installation ID, installed version, operating system, language, cookies, and browser information (User-Agent) are not sent. The versions are compared on your computer. The store's server (behind Cloudflare) sees your IP address | Turn off **Settings › About › New version notice**. Then there is no request and no notice |
| Installing a connector | npm (`registry.npmjs.org`) | Only when you click the install button for Claude Code or Codex | A request for the connector | No connection is made unless you click |

Your browser opens the following when you click a button or link. It sends what browsers usually send when they open a page.

- The user guide, support, Node.js, and links in a chat
- **Check for a new version**, and **New version available** in the side menu. They open the product page in the store. Liche makes no check of her own when you click.

The [emotion judgment (JEV)](jev.md) of the earlier `Agent Liche.app` is not in the current Mac version.

### The agents you connect

Claude Code, Codex, OpenClaw, Hermes, and others are **separate programs that run on your computer**. Liche passes on your messages, attachments, the texts of Liche and your bots, and your answers to approval requests. In a folder chat, the agent reads the text in that folder. The connections an agent makes are covered by the terms and policies of that program and its service. When you delete Liche, the agent and its records stay.

## Windows version

- Chat history, attachments, the connection, and settings are saved on your computer, not uploaded to the seller's servers. For the locations and how to delete them, see [Uninstalling on Windows](install-windows.md#6-uninstalling).
- Conversations go to the Hermes agent you connect. Hermes may send content to its AI service to create a reply.
- It does not check for new versions, makes no link previews, and has no emotion judgment (JEV) program.
- The old file sorting window (**세계관·정리**, worlds and sorting) connects to a server only if you put both that server's address (`BRAIN_VON_URL` or `JEV_API_URL`) and a key (`BRAIN_VON_KEY` or `JEV_API_KEY`) in environment variables. There is no default server. When you drag files over the window, even before you drop them, it sends that key with each file's name, extension, and kind, and the names, keywords, and identifiers of the registered worlds. It does not send the files' content or paths.
- A firewall dialog may appear on first run. For the reason and what to do, see [When a firewall dialog appears](install-windows.md#when-a-firewall-dialog-appears).
- There is no diagnostic file. The `input.log` you send to support is the original log, and sensitive content in it is not masked. If Hermes prints a key in an error, that key can stand there too. Check it yourself before sending.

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
| Daily and Work history and attachments | **Settings › Language and notifications › Reset the character**. It asks first and cannot be undone. In 0.3.2 it also deletes the chats of your bots (see below) |
| One folder chat | **Delete chat** in that chat |
| All of Liche's data | Quit Liche, then delete the data folders listed for [macOS](install-mac.md#7-uninstalling) or [Windows](install-windows.md#6-uninstalling) |
| The key of the earlier emotion judgment (JEV) | Delete the [keychain item](install-mac.md#what-the-earlier-agent-liche-leaves) |
| Data held by the agent | Follow that service's instructions and privacy policy |

**In 0.3.2, Reset the character also deletes the chats of every bot you added, with what you were writing to them.** The question it asks does not say so, and the deleted chats cannot be recovered. If you want to keep your bots' chats, do not use the reset in 0.3.2. The bots themselves, their files, and folder chats stay.
