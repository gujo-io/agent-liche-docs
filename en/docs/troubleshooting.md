# Troubleshooting

[Guide home](../README.md) · [한국어](../../docs/troubleshooting.md)

> Entries that do not mention Windows describe the Mac version. For Windows, see [Differences from the Mac version](install-windows.md#differences-from-the-mac-version).

## Known issues

| Platform | Issue | Solution or workaround |
| --- | --- | --- |
| macOS | When you first open the app from an external drive, macOS asks about access to a removable volume, and the app waits until you answer | Click **Allow**, or move the app to **Applications** and open it there. See [macOS installation](install-mac.md#2-moving-to-applications) |
| macOS | The 3D Liche uses a lot of memory | To save memory, turn off **Settings › Liche › Display**. You can still chat in the work window |
| macOS | If you replace the app with a new version while an answer is running, that answer is cut off. Commands your agent runs in the background end too | Wait until the answer and the commands end, quit Liche, then replace the app |
| Windows | The Windows version is not code-signed, so SmartScreen shows "Windows protected your PC" (Korean: "Windows의 PC 보호") on first launch | Click **More info › Run anyway** (Korean: **추가 정보 › 실행**). See [instructions](install-windows.md#when-windows-protected-your-pc-appears-smartscreen) |
| Windows | PCs with Smart App Control enabled may block the unsigned file without a **Run anyway** button | Contact support |
| Windows | The screen saver and automatic lock may not come while Liche runs | Lock your PC with Windows key + L when you step away |

See [Windows version](../README.md#windows-version) for the Windows version we sell, and [Installing and uninstalling on Windows](install-windows.md) for how to install it.

## When the connection fails

### Windows version

The Windows version connects to Hermes only and shows its status on the Hermes card in **연결 설정** (Connection settings).

- If it shows **설치 안 됨** (Not installed), install Hermes and its ACP extra, then click **다시 확인** (Check again). See [the steps](agents.md#connecting-on-windows).
- If it shows **확인 필요** (Check needed), or a message says Hermes is not connected to an AI provider, run `hermes model` in PowerShell to set it up, then click the card again.

### Mac version

If the agent cannot start, Liche shows the reason and what to do. You see it above the message box in the work window and under **Settings › Connection**. Click **Copy** to copy a command, run it in Terminal, and click **Reconnect** when the problem is fixed. Liche does not run these commands for you.

The state and the reason are in Korean even when the work window is in English, so this page lists the Korean text.

| State | Meaning | What to do |
| --- | --- | --- |
| Connecting… | The agent is starting | Wait a moment |
| 다시 시도 중 (3/8) (Trying again) | It could not start, and Liche is trying again by herself | Fix the reason and click **Reconnect** to try at once |
| 해결 필요 (Action needed) | Liche stopped trying | Fix the reason and click **Reconnect** |
| Sign-in needed | You need to sign in to the agent. Your text stays as a draft | Sign in with the steps above the message box |
| Connects when you send the first message | The agent has not started yet | Send a message |
| Connected | You can chat | |

### What to do, by reason

| Reason you see | What to do |
| --- | --- |
| **Claude Code 로그인 필요** (sign-in needed) | Run `claude auth login`, or the command shown above the message box |
| **Codex 로그인 필요** (sign-in needed) | Click **Sign in with ChatGPT**, or run `codex login` |
| **Hermes AI 제공자 연결 안 됨** (no AI provider) | Run `hermes model` to choose a provider and a model |
| **OpenClaw 설정 문제** (settings problem) | Run `openclaw doctor --fix`. This often happens after another version of OpenClaw changed the settings |
| **OpenClaw 게이트웨이 꺼짐** (gateway is off) | Run `openclaw gateway start`. If you never installed the gateway, run `openclaw gateway install` first |
| **OpenClaw 게이트웨이 인증 필요** (gateway needs authentication) | Run `openclaw doctor` and follow its advice |
| **OpenClaw 데이터 정리 중** (cleaning up its data) | Wait. Liche reconnects by herself when it is done |
| **OpenClaw 버전 오래됨**, **(agent) 버전이 리체와 안 맞음** (outdated version) | Install the new version with the command you see |
| **(agent)에 필요한 Node.js 없음**, **Node.js 오래됨** (Node.js missing or outdated) | Install Node.js with the command you see or from the [official download page](https://nodejs.org/en/download) |
| **(agent) 실행 안 됨** (does not run) | The agent was deleted or moved. Install it again |
| **(agent) 응답 없음** (no response) | If a macOS permission dialog is open, answer it first. Run the agent once in Terminal and check that its first setup is finished |
| **(agent) 연결 끊김** (connection lost) | Liche reconnects by herself. If it does not come back, click **Reconnect** |
| **(agent) 대화 시작 못 함** (could not start a conversation) | Read the agent's own message shown with it. Keys, tokens, and user names in it are masked |

### If it still does not work

Make a diagnostics file with **Settings › About › Make a diagnostics file** and send it to support. Also see [What to include when contacting support](#what-to-include-when-contacting-support) below.

## Installation and launch

### Windows shows "Windows protected your PC"

The Windows version is not code-signed, so SmartScreen shows **Unknown publisher** on first launch (Korean: **알 수 없는 게시자**). Check that the file came from the Gujo store, then click **More info**, followed by **Run anyway** (Korean: **추가 정보**, then **실행**). See [Windows installation](install-windows.md#when-windows-protected-your-pc-appears-smartscreen) for detailed steps and how to check the download's SHA-256. Do not run files from unknown sources or files Microsoft Defender detects as dangerous.

### Windows shows a firewall dialog

On first run, Windows Firewall asks whether to allow "UnrealGame" on the network. That prompt comes from a diagnostics feature of Unreal Engine in the Windows version. Liche's character and chat do not use it, so you can click **Cancel** (Korean: **취소**) and everything keeps working. For dialogs from a separately installed agent, check that program's guidance.

### The app will not open on macOS

When you open the app for the first time, macOS asks whether to open an app from the internet. Click **Open**. If a warning says that the developer cannot be verified or that the app is damaged, the file may not be the one we made. Do not open it, and tell support the exact text. See [Gatekeeper confirmation](install-mac.md#gatekeeper-confirmation).

Liche does not run on Intel Macs.

### macOS asks for permissions

[Permissions macOS may request](install-mac.md#4-permissions-macos-may-request) explains which dialog appears and why. The app or the agent waits until you answer. The dialog can be hidden behind other windows.

### macOS asks for access to Apple Music

When you register your first folder or search for the first time, macOS may ask whether Liche may access Apple Music and your media library. This happens because she also looks through the Music folder in your home folder while she gathers files to search. She does not need this access. Click **Don't Allow**.

- Until you answer, search finds nothing, not even files in the folder you registered. The dialog can be hidden behind other windows, so look for it first if a search comes back empty.
- After you answer, macOS does not ask again, and search works.
- If you click **Don't Allow**, you cannot register the **Music** folder, because it contains the Music app's own folder. You can still register other folders inside it. Your home folder itself cannot be registered, whatever you answer.
- To change your answer, open **System Settings › Privacy & Security › Media & Apple Music**.

### "The earlier Agent Liche is running" appears

While the earlier app runs, the Daily and Work chats of the new app pause. They go on by themselves once you quit the earlier app. If the earlier app opens at every login, [remove it from the login items](updates.md#moving-from-the-earlier-agent-liche).

### Liche does not start when I log in

1. Check the switch under **Settings › Start with the computer**.
2. If Liche is off in the background list under **System Settings › General › Login Items**, turn her on.

## Chat

### I cannot send a message

- If no agent is connected or a sign-in is needed, the steps appear above the message box.
- If an answer is running, wait until it ends or click **Stop**. If your agent supports it, you can use **Add to answer**.
- If an approval request is open, answer it first.

Your text stays in the message box.

### A file cannot be attached

When you attach a file from Desktop, Documents, or Downloads on a Mac, macOS asks whether Liche may access files in that folder. It asks once per folder. Click **Allow** to attach the file. Your message is not sent until you answer. The dialog can be hidden behind other windows.

If you clicked **Don't Allow**, you see "첨부 파일을 복사하지 못했습니다" (the attachment could not be copied), and macOS does not ask again. Open **System Settings › Privacy & Security › Files & Folders**, turn on that folder for GUJO Agent Liche, and send your message again.

### "This is taking longer than usual" appears

The agent has sent nothing for 2 minutes. Liche is still waiting, so you do not need to send the message again. Press **Stop** to give up.

### Liche stopped waiting after 7 minutes without an answer

The agent began to answer and then stopped responding. Send the same message again. If this happens often, check the agent. The Windows version stops after 2 minutes.

### Liche stopped waiting after 30 minutes without an update

The agent was using a tool and sent nothing for 30 minutes. Ask it whether the work is finished, or send the same message again. See [Reply waiting times](first-run.md#reply-waiting-times).

### Liche says she could not continue the earlier conversation

The agent could not open the earlier conversation again, so she started a new one. The earlier chat stays in the window, but the agent does not remember it. If you want to go on, tell it what it needs to know.

### An approval request disappeared

When you click **Stop** or the connection drops, open approval requests are cancelled. Ask the agent again.

### Codex gives no reply after a rejection

Codex ended its turn. Tell it what to do instead. See [How Codex asks for approval](agents.md#how-codex-asks-for-approval).

### My changes to the guide or a bot's rules have no effect

Changes apply from the next **New chat**.

### A group chat cannot read a PDF or a picture

Group chats read text and code files only. To ask about a PDF, save the part you need as a text file in the folder.

## Liche on the screen

### Liche is crying or breaks apart into blue light

No agent is connected, a sign-in is needed, or a working connection was lost. Follow [When the connection fails](#when-the-connection-fails). She is herself again as soon as the agent is connected.

### Liche is dozing or asleep

Nobody has talked to her for a while. Click her or send a message to wake her.

### I cannot see Liche

- Check whether **Settings › Liche › Display** is off. The same place shows her current state in one line.
- When **Hide while the mouse is over her** is on, only an outline shows until the mouse leaves.
- She hides while you use a full-screen app. Change this with **Hide while a full-screen app or game runs**.
- If she is off the screen, click **Move** next to **Move Liche to the middle of the screen** under **Settings › Liche**.

If the 3D Liche cannot be started, she is not on the desktop, and **Settings › Liche** shows the reason. After three failures in a row, click **Try again** there. Chats, the shortcut, the menu bar, and notifications still work.

### Clicks on Liche go to the window behind

**Click through** or **Hide while the mouse is over her** is on. A pink tile behind the **⋯** means **Click through**. The **⋯** still takes clicks, so turn either one off in its menu or under **Settings › Liche**. Hold `⌥` to click her.

### The card is too big or too small

Drag a corner of the glass card to resize it.

## Performance and battery

### Liche uses a lot of CPU, GPU, or memory

Liche draws a 3D character. To use less, go through these steps in order.

1. Under **Settings › Liche › Advanced**, set the performance profile to **Saver**. It gives the CPU and GPU less to do.
2. Keep **Rest while covered** on.
3. To save memory, turn **Display** off. Only the Liche on the desktop goes away. Your chats stay.

The Windows version has no performance settings. [Quit](install-windows.md#4-quitting) Liche when you do not use her.

## Notifications

### Notifications do not arrive

1. Check that **Settings › Language and notifications › Notifications** is on.
2. Click **Send a test notification**. If it says that notifications are off, turn on GUJO Agent Liche under **System Settings › Notifications**.
3. The chat you are looking at sends no notification. To always get one, turn on **Also while you look at the Liche window**.
4. If Windows 11 **방해 금지** (Do not disturb) turns on automatically "게임을 플레이할 때" (When playing a game), Windows may treat Liche as a game and hide banners. Notifications remain in Notification Center. Turn off that option under **설정 › 시스템 › 알림 › 자동으로 방해 금지 켜기** (Settings › System › Notifications › Turn on do not disturb automatically).

## What to include when contacting support

- Your operating system and its version
- The version line under **Settings › About**. For the Windows version, the name of the zip file you downloaded
- The agent you connected and its version
- What you did and what you saw, with the exact text on the screen
- For the Mac version, the `Liche-diagnostics-<date>-<time>.zip` on your desktop, made with **Settings › About › Make a diagnostics file**. It has no chat history or attachments and is not sent by itself. **Open it and check it before you send it.**
- For the Windows version, `input.log` in `%LOCALAPPDATA%\LizeWidget\logs`. This original log is not masked, so check it for sensitive content before you send it.

Contact: help@ranode.net, https://support.gujo.io, 010-2193-6227 (weekdays, 10 a.m. to 6 p.m.)
