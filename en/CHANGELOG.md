# Changelog

[Guide home](README.md) · [한국어](../CHANGELOG.md)

This page lists changes in each version of Agent Liche. See [Updating](docs/updates.md) for how to switch to a new version.

## 0.3.4 (macOS)

With English set, every text of the app is now in English. Deleted chats can be restored, Liche has more motions, and she uses less of your computer at rest. Your chats, settings, sign-ins, and connections carry over.

On macOS 15 or later, install and update Liche in GUJO Cloud Apps (1.11.75 or later). On macOS 14, download the zip file from the [product page](https://app.gujo.io/products/287?lang=en) and replace the app yourself. If you bought Liche on BOOTH, download the zip file from your BOOTH purchase history.

### New

- **Show when the mouse is over her:** In **Settings › Liche**, the former switch is now one row **When the mouse is over her** with **Nothing**, **Hide**, and **Show**, and the **⋯** menu has **Hide when the mouse is over her** and **Show when the mouse is over her**. With **Show**, normally only her faint outline is there so you can read and click the window behind, and she appears when the mouse is over her. She stays whole while a reply is unread, an approval waits, or an AI has to be connected. Turning one menu item on turns the other off, and your earlier choice is kept.
- **Files in a bot's chat:** You can attach files in a bot's chat with the same limits as in Daily and Work. Files a bot made or changed also show as cards ([Your first conversation](docs/first-run.md#your-first-conversation)).
- **Motions:** There are now three yawns instead of one, four ways to sleep each with its own waking, and two more standing poses. Every motion comes once before any comes a second time. When a task is stopped, she puts the laptop away at once.

### Changed

- **Deleted chats:** **Delete chat** moves a folder chat to **Show deleted chats** under the chat list, and **Reset the character** moves Daily and Work chats to **Deleted chats** in **Settings › Language and notifications**. You can **Restore** them with messages and attachments, or remove them with **Delete for good** ([folder chats](docs/folders.md#deleted-chats), [Daily and Work](docs/settings.md)). An empty chat leaves nothing, and the connected agent's own record is not deleted. If you go back to 0.3.3, you do not see deleted chats, but it does not delete them either (they return when 0.3.4 is opened again); deleting a chat in 0.3.3 is at once and for good.
- **Chats no longer go away by themselves:** No chat is deleted automatically any more. 0.3.3 deleted a folder chat 90 days after its last message; 0.3.4 never does. If you go back to 0.3.3, that version again deletes folder chats whose last message is over 90 days old when it starts.
- **Reply waiting times:** One rule applies to Daily, Work, bots, and folder chats (including group chats). After 2 minutes without word Liche says it takes longer and keeps waiting, and after 30 minutes without word she stops. If the agent's program ends, she says so at once. The 10-minute limit of folder chats and the rule that gave up on an agent after 7 minutes are gone; waiting for an approval has no limit, and every word from the agent starts the count anew ([Reply waiting times](docs/first-run.md#reply-waiting-times)).
- **When no AI works:** Liche cries, the card's border turns red, and one line stands under the glass, all together. No agent connected or sign-in needed shows **Connection needed · Click to connect**, and a connected AI that does not answer after about 8 seconds shows **The AI is not responding · Click to check**; clicking opens the connection screen. None of this shows while an AI is only starting.
- **English everywhere:** With the UI language set to English, greetings, notices, errors, the menu bar, the app menus, Liche's **⋯** menu, and the lines on the card are in English too. Changing the language needs no restart. A Liche that you have used since version 0.3.2 or earlier stays Korean until you change it: **설정** (Settings) › **언어·알림** (Language and notifications) › **화면 언어** (UI language) › **English**. Liche's default guide text follows the language as long as you have not edited it.
- **Korean UI wording:** "지시사항" is now "지침" in the Korean UI (**답할 AI·지침·파일 접근**). English wording and "리체 안내문" are unchanged.
- **New version available:** **New version available** in the side menu now opens **Settings › About** instead of the store page, and makes no connection. There you see the version, **Check for a new version** (which opens the store's product page), and a note that BOOTH buyers download new versions from their BOOTH purchase history and do not need to buy or subscribe in the GUJO store.
- **Attached files:** Attached files are copied again when sent, so the agent gets them as they are at sending.
- **macOS 14 or later:** macOS 14 or later was always needed for the character, but on macOS 12 and 13 the window opened and the character failed. Now macOS says at once that macOS 14 or later is needed. If you use only the window on an older macOS, keep version 0.3.3.
- **Liche Bridge:** If you do not use it, the connection screen no longer shows it. It is in **Settings › Developer**.

### Fixed

- **Sharper picture and resize memory:** The character is drawn at the card's size at every size, so she is no longer blurry on a large card. A very large card costs the graphics chip more. Changing the card's size again and again no longer raises memory use.
- **Less work at rest:** Liche's service no longer lists registered folders again and again. In 0.3.3 we measured a Mac where it used about 28% of one processor core on average while nobody used Liche. In rare cases, when macOS loses file events for a long time, search learns of a changed file up to 25 minutes later in a folder nobody opens.
- **Quitting Liche:** The Liche on your desktop now closes too when the chat file cannot be opened or Liche's service has stopped.
- **The list of bots:** It returns at once when a chat file that could not be opened can be opened again.
- **Clean up before removing:** Afterwards Liche no longer says by mistake that the earlier Agent Liche is running.
- **Selected text:** Text you selected stays selected while an answer comes in or the screen changes, as long as that text is still there.

## 0.3.3 (macOS)

The way you sign in changed, and problems in 0.3.2 are fixed. Your chats, settings, and existing sign-ins stay as they are.

On macOS 15 or later, install and update Liche in GUJO Cloud Apps (1.11.75 or later). On macOS 14, download the zip file from the [product page](https://app.gujo.io/products/287?lang=en) and replace the app yourself.

### Changed

- **Codex sign-in:** The **Sign in with ChatGPT** button on the connection screen is gone. Copy the sign-in command you see (usually `codex login`), run it in Terminal, and click **Reconnect**. If you are signed in already, you have nothing to do ([Connecting an agent](docs/agents.md#claude-code-and-codex)).
- **Shortcut:** ⌘ with a single key, such as `⌘K`, is no longer used, because it takes that shortcut from other apps. If you set one in 0.3.2, the shortcut is off. Choose new keys once in **Settings › Liche**.
- **The connection of a bot:** You choose it from a list. If the name you typed in 0.3.2 is another agent than your main connection, the bot asks once before it answers. Click the button, such as **Answer with Codex**, and that agent answers. In 0.3.2, depending on what you had typed, the agent of your main connection could answer silently instead.

### Fixed

- **Reset the character:** It deletes only the Daily and Work chats. 0.3.2 also deleted the chats of your bots and what you were writing to them.
- **Attachments:** macOS no longer asks when you attach a file from Desktop, Documents, or Downloads. If a file cannot be attached, you see why. You can also send pictures to OpenClaw.
- **The question about Apple Music:** Registering a folder or searching no longer makes macOS ask about Apple Music and your media library. Search does not enter the app folders that macOS protects. You can now register the **Music** folder.
- **Registering the home folder:** The screen says why your home folder cannot be registered.
- **More than one Node.js:** Liche finds the version that fits, even when an old one comes first.
- **First language:** A new installation follows the language of your Mac. Nothing changes if you already use Liche.
- **Interrupted answers:** If Liche's service stops suddenly during an answer, the text so far stays in the chat. The work window starts the service again.
- **Quitting Liche:** Quitting right after the start now closes the work window and the Liche on your desktop too.
- **A full disk:** No answer is lost, and Liche says that she cannot save. She saves once there is room.
- **A chat file that cannot be opened:** If it is damaged or made by a newer version, you see why and what to do. The file is neither deleted nor changed.
- **Credit and API keys:** Used-up credit and a wrong API key are named as what they are.
- **Files being written:** A file that is not written yet is no longer called new.
- **Display:** The chat name is no longer cut off in a narrow window, and the rules field of a new bot is in view in a low window. Old chats you import later appear at their own time.

## 0.3.2 (macOS)

The app is now called GUJO Agent Liche. Chats, bots, folders, and settings share one work window, and the 3D Liche stays on your desktop. This list compares it with 0.2.1, the Mac version sold before it. To move from the earlier app, see [Moving from the earlier Agent Liche](docs/updates.md#moving-from-the-earlier-agent-liche).

### What is new

- **First connection:** On first open, Liche looks for AI agents on this computer, and connects one by herself if exactly one is ready. A button installs the connector for Claude Code or Codex. Node.js must be installed first. See [Connecting an agent](docs/agents.md).
- **Bringing things over:** Liche can bring over the chat history and settings of the earlier Agent Liche. She only reads the earlier files and never changes them.
- **Conversations that continue:** After a restart, your agent continues the same conversation. If it cannot, Liche tells you and starts a new one.
- **Commands that end late:** When a command that kept running after Claude Code finished its answer ends, the result arrives as a new answer. If you quit Liche or replace the app before that, the command ends too.
- **Bots:** Make a bot that does one job. Say what it should do, and Claude Code or Codex drafts its name, character, and rules. See [Making a bot](docs/guides.md#making-a-bot).
- **Asking your folders:** Search the text of a registered folder and ask questions about it. Claude Code or Codex answers. You can also put several folders in a group and ask them all at once. A group chat reads text and code files only, not PDFs or pictures. See [Asking your folders](docs/folders.md).
- **Replying from a notification:** Reply to an answer straight from its Mac notification. Approvals happen only in the work window.
- **File previews:** Click a file that your agent made or changed to preview it.
- **Less in your way:** Turn **Hide while the mouse is over her**, **Always on top**, and **Click through** on and off in Liche's ⋯ menu.
- **Easier to move:** Drag Liche or any part of the glass to move her, and drag a corner of the glass to resize the card. A soft light under the pointer shows where you can grab.
- **Choosing her outfit:** Choose the maid outfit or pajamas for each mode. On a fresh start both modes wear the maid outfit. In the earlier version, Everyday mode started in pajamas; if you bring over your earlier settings, she keeps the outfits saved there.
- **How a lost connection looks:** When a working connection to your agent is lost, Liche breaks apart into blue light. She comes back together when the connection returns.
- **Motions at work:** Give Liche a task in Work mode and she nods, takes out her laptop, and follows along. When the work is done, she turns the screen to you, bows, and puts the laptop away. If it fails, she closes the laptop and bows deeply. In the earlier version she typed on it.
- **Moving and clicking her:** She has new motions for when you carry her and when she waits for your approval. If you move her while she sleeps, she sleeps on. She starts at a click; keep clicking and she pushes your hand away, then gets angry and sulks.
- **Standing:** Each time she starts, she stands in one of three poses. She breathes and moves a little, and her hair and tail move more softly.
- **Low Power Mode:** While your Mac is in Low Power Mode, Liche is drawn the lightest way. She is drawn smoothly while you drag her.
- **Turning Liche off:** You can turn Liche off on the desktop and call her only from the menu bar or with the shortcut.
- **English:** The work window is in Korean and English. Liche's ⋯ menu, the app menu, and some messages are in Korean.

### What works differently

- **Late answers:** Liche no longer gives up on a late answer after 2 minutes. She tells you that it takes more time, and waits longer. If the agent has stopped or does not respond, she starts it again, and hands over a message it had not begun to answer one more time ([reply waiting times](docs/first-run.md#reply-waiting-times)).
- **Approvals with Claude Code:** Claude Code now starts in a mode that asks before it changes files or runs commands. If the connector does not offer that mode, Claude Code follows its own settings. The earlier version followed your own Claude Code permission setting, so it could work without asking. Your allow rules, `CLAUDE.md`, hooks, skills, and MCP servers are no longer loaded into Liche's chats either. See [Connecting an agent](docs/agents.md#approval-requests).
- **Link previews:** Link previews open only addresses in Daily and Work answers. The earlier version also opened addresses in the messages you sent. Turn them off under **Settings › Language and notifications**.
- **New version notice:** Liche still checks once a day for a new version. Opening About no longer makes a check. When there is a new version, a line appears in the side menu of the work window. Turn this off with **Settings › About › New version notice**. If you had turned it off in the earlier version, it stays off when you bring over your earlier settings. See [External connections](docs/privacy.md#external-connections) for what is sent.

### What is gone

- The handwritten speech bubbles beside Liche, the separate chat window, and the Liche settings window
- The color sets, brightness, and text size of the chat window. The work window follows the light or dark appearance of your system.
- A separate model and thinking depth for each mode. A choice now applies to both Daily and Work. If the values brought over from the earlier version differ, each mode keeps its own until you choose that setting.
- The optional [emotion judgment (JEV)](docs/jev.md). Her expressions follow what happens in the chat.

### Known issues

For current issues and what to do about them, see [Troubleshooting](docs/troubleshooting.md#known-issues).

## 0.2.1 (macOS, 2026-12-17)

- The icons of the app and the chat companion show the new Liche artwork.
- Libraries used by the app got security updates.
- In the first 20-minute memory check before release, the chat companion grew by 5.5 MB per hour, above the 5 MB limit. One recheck, planned in advance, passed both limits with -6.2 MB for the companion and 31.6 MB for the widget.

## 0.2.0

### Read this first

- **The macOS edition comes first.** 0.2.0 is **the first macOS edition of Agent Liche**. ~~Windows 0.2.0 is not published yet; until it is, the Windows file you get from the store is **0.1.0**. When Windows 0.2.0 is out, this changelog and [Windows installation](docs/install-windows.md) will say so.~~ **(Correction, 2026-12-23) Windows 0.2.0 was not published. For Windows today, see [Windows version](README.md#windows-version).**
- **macOS:** The app is **`Agent Liche.app`** and supports **only Apple Silicon Macs** running macOS 14 or later. It is Developer ID signed and notarized by Apple. On first launch, you only see the confirmation asking whether to open an app downloaded from the Internet. 16 GB of memory is recommended; 8 GB is the minimum.
- **Checking files:** Each file's name, size, and SHA-256 are listed on the [store product page](https://app.gujo.io/products/287?lang=en). See [macOS installation](https://github.com/gujo-io/agent-liche-docs/blob/10195bc6e828c5bf0f4457245621089223f57481/en/docs/install-mac.md#checking-your-download-optional) for how to check them.
- ~~**Windows 0.2.0 will start like a fresh installation.** The app and internal names now match Agent Liche, so on Windows, people coming from 0.1.0 start with fresh settings, chat history, layout, and agent connections, and the old data stays in the old folders. When Windows 0.2.0 is out, read [Cleaning up old folders](https://github.com/gujo-io/agent-liche-docs/blob/10195bc6e828c5bf0f4457245621089223f57481/en/docs/updates.md#cleaning-up-old-folders) first. Windows 0.2.0 starts from **`AgentLiche.exe`** at the top of the extracted folder and is not code-signed, so SmartScreen appears on first launch (**More info › Run anyway**).~~ **(Correction, 2026-12-23) Windows 0.2.0 was not published.**

### Chat and Liche's reactions

- **Everyday and Work:** Keep two separate conversations, with clothes and glasses chosen for each mode. Everyday defaults to pajamas. Work defaults to a maid outfit and glasses.
- **Model and thinking depth for every agent:** Choose a separate model and thinking depth for each mode under **리체 설정 › 모드 › 일상/업무 › 대화** (Liche Settings › Modes › Everyday/Work › Chat). Claude Code, Codex, OpenClaw, and Hermes all show the choices that agent reports, and a choice applies to that mode's conversation right away. The thinking depths of the chosen model update at once. The gear in the chat header takes you there directly. See [Choices by agent](https://github.com/gujo-io/agent-liche-docs/blob/10195bc6e828c5bf0f4457245621089223f57481/en/docs/agents.md#models-and-thinking-depth-by-agent).
- **Default guides:** Default `common.md`, `daily.md`, and `developer.md` guides are included so Liche replies in character from the start. Files are created only when missing. Your edits are never overwritten. Deleted files return with default content on the next launch. To disable a guide, leave its file empty. See [Guide files](https://github.com/gujo-io/agent-liche-docs/blob/10195bc6e828c5bf0f4457245621089223f57481/en/docs/guides.md#default-guides).
- **Requests outside the current mode:** The default guides tell Liche to suggest the other mode once, then help in the current mode if you prefer. She does not refuse because of the mode.
- **Long tool tasks:** The two-minute "응답이 없어요" (No response) limit does not apply while an agent uses tools. The chat shows "작업 중이에요 · 경과 시간" (Working · elapsed time). Liche only stops waiting after 30 minutes without an update. Set `LICHE_INPUT_TOOL_TIMEOUT_MINUTES` to change this to 2–1440 minutes. See [Reply waiting times](https://github.com/gujo-io/agent-liche-docs/blob/10195bc6e828c5bf0f4457245621089223f57481/en/docs/first-run.md#reply-waiting-times).
- **Approve and reject:** When an agent asks before using a tool, choose **승인** (Approve) or **거절** (Reject) in the chat window. Liche answers only with the one-time option the agent sent with its request and never picks a lasting rule such as "always allow".
- **Codex asks you:** Codex connects in **Workspace access** mode. It asks for approval in the chat window before writing outside its work folder and the temporary folders, or before using the network. See [How Codex asks for approval](https://github.com/gujo-io/agent-liche-docs/blob/10195bc6e828c5bf0f4457245621089223f57481/en/docs/agents.md#how-codex-asks-for-approval).
- **Switching agents while connected:** Pick another agent while one is connected and the button changes to **연결하기** (Connect). Press it and both modes reconnect to the new agent.
- **Long replies arrive line by line:** A long reply without blank lines (Hermes, for example) appears line by line instead of all at once at the end.
- **Chat polish:** A code block's language name is a small label above the block. Approval cards use the chat's handwriting, with paths and commands in a fixed-width font. A reply stopped with **■ 중지** (Stop) ends with "멈췄어요" (Stopped).
- **Hanja conversion on macOS:** While typing a Korean syllable in the input box, press `⌥Return` to open the Hanja candidate list.
- **Ending an agent ends what it started:** When you quit Liche or switch agents, Liche also ends the commands the agent started. **■ 중지** (Stop) only stops the current reply; the agent decides what it keeps running.
- **Reactions without emotion judgment:** Liche looks thoughtful while waiting, types on a laptop during Work tool tasks, looks surprised at approval requests, and looks happy when a reply ends. These are rule-based reactions to situations, not emotions inferred from the conversation.
- **Emotion judgment (JEV) is optional:** Use your own key to choose expressions and moods that match the conversation. Each judged exchange calls JEV **twice**: once for emotion and once for speech-bubble reactions. When enabled, it sends part of the conversation to TypeSafe AI in the United States and incurs separate fees. Keys are passed to `liche-judge --store-key` only through standard input, then stored in the macOS keychain. See [Keys, fees, and information sent](https://github.com/gujo-io/agent-liche-docs/blob/10195bc6e828c5bf0f4457245621089223f57481/en/docs/jev.md).
- **She cries when she cannot connect:** If Liche is not connected to an agent, or the connection is lost, she cries. She stops as soon as the connection is back.
- **She dozes as time passes:** When nobody talks to her for a while, she dozes with Zz above her head, and later falls fast asleep. Click her or talk to her to wake her.
- **Why a connection fails, and what to do:** When an agent cannot start, Liche reads the reason and shows **연결 중** (Connecting), **다시 시도 중** (Retrying), **해결 필요** (Needs a fix), or **연결됨** (Connected), with the command to run, a **복사** (Copy) button, and **다시 연결** (Reconnect). For OpenClaw, Liche checks that its gateway is running even before connecting. See [When the connection fails](https://github.com/gujo-io/agent-liche-docs/blob/10195bc6e828c5bf0f4457245621089223f57481/en/docs/troubleshooting.md#when-the-connection-fails).

### Display and settings

- **Sharp on Retina:** On a Retina screen, the card (Liche, the icons, the marks above her head) and the Liche Settings window are drawn at the screen's own pixels. Liche's 3D image follows the performance profile: **고품질** (High quality) 2×, **균형** (Balanced) 1.5×, **절약** (Power saving) 1×. Non-Retina screens are unchanged. See [Performance](https://github.com/gujo-io/agent-liche-docs/blob/10195bc6e828c5bf0f4457245621089223f57481/en/docs/settings.md#performance).
- **She appears on a busy Mac:** On a Mac whose GPU is busy with other apps, Liche started in the background (as a login item, for example) no longer gives up when her first frames are slow; she waits and appears.
- **She does not keep your Mac awake:** While Liche runs, display sleep, the screen saver, sleep, and the lock screen happen as your Mac's settings say. Liche pauses drawing meanwhile.
- **Every Mac draws the same way:** From M1 to the newest Macs, Liche uses the same rendering path (Metal SM5), which uses less memory and makes the package smaller.
- **Settings in one place:** Find Connections, Modes, Notifications, Display, Window, Performance, General, and About Liche in the sidebar. Search also shows related words and each option's location. Edit colors and per-mode chat settings in the same settings window.
- **Chat style and layout:** Choose a floating window or a classic window, and attach or detach the chat window. These are under **리체 설정 › 창 › 대화창** (Liche Settings › Window › Chat window).
- **Separate text size:** Choose chat text from 11–28 px independently of card size.
- **Less obstruction:** A pinned card fades when the pointer comes near, letting clicks pass to the window behind it. Rendering pauses when Liche is not visible, such as when another window completely covers her.
- **Lower battery use:** The default **균형** (Balanced) profile renders only 20 frames per second while idle. **고품질** (High quality) renders 30. Only mouse movement near Liche counts when deciding whether she is idle.
- **Easier card recovery:** Off-screen cards return to the screen. Use **카드를 화면 가운데로** (Center card on screen) to recover one. It is also in the Dock menu and the `⌥⌘L` shortcut.
- **Automatic startup:** Register Liche to launch at login in General settings. If macOS needs extra approval, Liche shows why and a button to open settings.

### Help and data information

- **Agent installation helper:** If no agent is installed, Liche shows the steps, commands to copy, and official instructions. Liche does not install them for you.
- **About Liche:** Shows the guide, license agreement, third-party notices, contact details, and an AI notice explaining that replies come from the connected AI agent.
- **Third-party notices:** The package includes `THIRD-PARTY-NOTICES.txt`. Open it through **리체 정보 › 제3자 고지** (About Liche › Third-party notices). See [Third-party notices](https://github.com/gujo-io/agent-liche-docs/blob/10195bc6e828c5bf0f4457245621089223f57481/en/legal/third-party-notices.md).
- **Create diagnostic file:** Makes a desktop zip of logs, settings, and recent crash reports for support. It excludes chat history, attachments, JEV key files, and memory dumps. It redacts chat text, keys, tokens, and user paths in logs. It is not sent automatically.
- **New version notifications:** Once a day and when you open About Liche, Liche checks a small version file that the Gujo store makes for the product, then tells you if a new version is available. The store may see your IP address. Turn this off with **리체 정보 › 새 버전 알림** (About Liche › New version notifications). The app is not downloaded or installed automatically.
- **External connections:** [Privacy and data](https://github.com/gujo-io/agent-liche-docs/blob/10195bc6e828c5bf0f4457245621089223f57481/en/docs/privacy.md#external-connections) lists everything Liche sends over the network. The retail package has no telemetry, crash report uploads, or listening ports.

### Known issues

- **macOS:** The first time you open the app from an external drive (a removable volume), macOS asks whether it may access the removable volume, and the chat window does not start until you answer. Click **Allow** (Korean: **허용**), or move the app to the **Applications** folder and open it there.
- **macOS:** When Liche runs for a long time, the character program's memory grows slowly. This comes from the engine (Unreal Engine); before release it measured about 38 MB per hour. Quitting and reopening Liche frees it.
- ~~**Windows 0.2.0 (not yet published):** At 125% or 150% display scaling, text-field context menus and tooltips in Liche windows, such as Settings, render at 100%. The windows and text themselves follow the display scale.~~ **(Correction, 2026-12-23) Windows 0.2.0 was not published.**
- ~~**Windows 0.2.0 (not yet published):** Without code signing, SmartScreen shows "Windows protected your PC" ("Windows의 PC 보호" on Korean Windows) on first launch. Click **More info › Run anyway** (Korean: **추가 정보 › 실행**). PCs with Smart App Control enabled may block launch.~~ **(Correction, 2026-12-23) Windows 0.2.0 was not published.**

## 0.1.0 (2026-10-30)

- First Windows Early Access build. This is the Windows file the store gives you today. The guide of that time is the [0.1.0 guide](https://github.com/gujo-io/agent-liche-docs/blob/390cc92b9970fdc7c8191cf37b2a653edc4dce7d/README.md) (Korean).
