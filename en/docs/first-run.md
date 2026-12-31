# First run

[Guide home](../README.md) · [한국어](../../docs/first-run.md)

> Except for the connection settings window, this page describes the Mac version. For Windows, see [Differences from the Mac version](install-windows.md#differences-from-the-mac-version).

When you open Liche for the first time, the work window opens and guides you through connecting an agent. On Windows, follow [Windows: connection settings](#windows-connection-settings) below.

## macOS: first setup

On a Mac that had the earlier `Agent Liche.app`, the screen **Bring over from the earlier Agent Liche** comes first. Click **Bring over** to bring your chat history and settings, or **Don't bring over** to start fresh. Liche only reads the earlier files. You can bring them over later under **Settings › About**. See [Moving from the earlier Agent Liche](updates.md#moving-from-the-earlier-agent-liche).

### 1. Connecting an AI

Liche's replies come from the AI agent you connect. She looks for agents on this Mac. If exactly one is ready to use, she connects it herself and goes on to the next step. Otherwise she shows the easiest of the ways below first.

| What you see | What to do |
| --- | --- |
| **Use this computer's AI** | Several agents are ready. Select one and click **Connect**. Your existing sign-in is used |
| **Install and connect** | Install the connector for Claude Code or Codex with a button and connect at once. No administrator password is needed. If Node.js is missing, install it with **Get Node.js**, then click **Look again** |
| **Sign in** | Only the sign-in is left. Copy the command you see, run it in Terminal, and click **Reconnect** after you sign in |

- To use OpenClaw, Hermes, or another agent, click **Use another AI**. For an agent that is not ready, Liche shows what to do first, one step at a time, with the command. After you run it, click **Look again**. [Connecting an agent](agents.md) describes each agent.
- If the connection fails, Liche shows the reason and what to do. See [When the connection fails](troubleshooting.md#when-the-connection-fails).
- The first setup ends only after an agent is connected. If you close the window, you continue from this step next time.

### 2. Notifications

To be told when an answer arrives or an approval is needed, click **Allow notifications**. macOS then asks for your permission. Otherwise, click **Skip**. You can change this later under **Settings › Language and notifications**. This step is skipped if notifications are already allowed.

### 3. Basic settings

Choose which notifications you want and how they look, and decide whether to turn on **Start Liche when the computer starts**. Click **Start**. The first setup ends and Liche greets you.

## Windows: connection settings

The Windows version starts directly as a card, without a first setup screen.

1. The chat window shows **"리체가 아직 바깥과 연결되지 않았어요"** (Liche is not connected to the outside yet). Click **연결 설정** (Connection settings).
2. The **연결 설정** window opens with connection cards and "리체랑 이야기할 길을 골라 줘." (Choose a way to talk with Liche.)
   - **Hermes:** Talk through the Hermes agent.
   - **리체 브릿지** (Liche Bridge): A separate program that is not included in the retail package.
3. Each card shows **설치됨** (Installed), **설치 안 됨** (Not installed), **연결 중** (Connecting), **연결됨** (Connected), or **확인 필요** (Check needed). Click an **설치됨** card once to save it and connect immediately.
4. If you just installed an agent, click **다시 확인** (Check again) to search again.
5. Once connected, the card shows **연결됨**. Click **닫기** (Close) to close the window.

## Your first conversation

Type in the box at the bottom of the work window and press `Enter` to send.

- **New line:** Press `Shift+Enter`.
- **Attachments:** Click **Add photos and files**, or drag files into the window. You can also paste pictures and long text. You can attach up to 10 files at a time, 20 MB each, in bot chats as well. Attached files are copied again when sent, so the agent gets them as they are at sending.
- **Stop an answer:** Click **Stop**. "Stopped" stays at that place.
- **Say more while she answers:** You cannot send another message while Claude Code, Codex, OpenClaw, or Hermes answers. Your text stays in the box as a draft. Send it when the answer has ended.
- **New chat:** The agent forgets the earlier conversation and starts fresh. The earlier chat stays in the window.
- **Approval requests:** When the agent asks before it edits a file or runs a command, you see the name of that task with **Allow once** and **Reject**. Liche never allows a request from Daily or Work for you. See [Approval requests](agents.md#approval-requests).
- **Changed files:** Files that an agent or bot made or edited appear as cards under the answer. Click a file to preview it. **Open** and **Show in Finder** are there too.

After you restart the app or your Mac, the agent continues the same conversation. If it cannot, you see "The earlier chat could not be resumed, so a new one started.", and the agent does not know the earlier messages.

### Reply waiting times

One rule holds for Daily, Work, bot, and [folder chats](folders.md#folder-chat) (including group chats).

| Situation | How long Liche waits | What the work window shows |
| --- | --- | --- |
| The agent is thinking or writing | After **2 minutes** without word, she tells you that it takes longer and keeps waiting. After **30 minutes** without word, she stops waiting and tells you | "This is taking longer than usual. The answer shows here as soon as it comes; there is no need to send it again." |
| The agent is using a tool, such as reading or editing files or running a command | **30 minutes** after its last word | The elapsed time, such as "Working · 3m 12s", and the tools in use. After 30 minutes without word, she stops and tells you |
| An approval request waits for you | No limit | The request stays |

- Every word from the agent starts the count again.
- You can press **Stop** at any time while you wait.
- If the agent's program ends, she tells you at once. If the agent has quit or sends no answer, Liche starts it again. A message the agent had not begun to answer goes to the new agent one more time. An answer that had already begun ends there, and Liche tells you.
- If a tool has sent nothing for 15 seconds, you see "No word yet." This also happens when a macOS permission dialog is hidden behind other windows.
- Claude Code sometimes moves a long command to the background and ends its answer first. When the command ends, the result arrives as a new answer. If you quit Liche or replace the app before that, the command ends too, and Liche tells you so once.
- The Windows version stops waiting after 2 minutes without an update, even while the agent uses tools.

## Basic controls

| What you want to do | How |
| --- | --- |
| Open the work window | Double-click Liche, click the chat icon at the top left of the card, or press the shortcut (`⌃⇧L` at first). You can also open it from the speech bubble in the menu bar |
| Open the menu | Click **⋯** at the top right of the card, or right-click the card |
| Move the card | Drag Liche or any part of the glass. A soft light under the pointer shows where you can grab |
| Resize the card | Drag a corner of the glass. Right-click while dragging to cancel |
| Change the view | Scroll over Liche to zoom. Hold `⇧` and drag to turn the camera a little. **⋯ › Reset the camera** puts it back |
| Keep her out of the way | Turn on **⋯ › Hide when the mouse is over her**. Only an outline and her two buttons stay under the pointer, and clicks go to the window behind. Hold `⌥` to keep her visible |
| Show her only under the mouse | Turn on **⋯ › Show when the mouse is over her**. Normally only her faint outline is there so you can read and click the window behind, and she appears when the mouse is over her. She stays whole while a reply is unread, an approval waits, or an AI has to be connected. Turning one of these two on turns the other off |
| Send every click to the window behind | Turn on **⋯ › Click through**. The **⋯** then stands on a pink tile and is the only part that takes clicks. Left-click or right-click it to open the menu, and turn the switch off there. Hold `⌥` to grab her again |
| Keep her above other windows | Turn **⋯ › Always on top** on or off |
| Find a lost card | Choose **Move Liche to the middle of the screen** in the app menu, or the same item under **Settings › Liche** |
| Open the settings | Click **⋯ › Settings** |
| Quit | Click **⋯ › Quit Liche**. Closing the work window only hides it |

When the UI language is English, Liche's **⋯** menu, the Mac app menus, the menu bar, and the lines on the card switch to English too, without restarting.

### Daily and Work modes

Liche keeps two conversations. Switch between **Daily** and **Work** in the work window.

- **Daily:** For small talk. She wears the maid outfit at first, or the outfit saved in your earlier settings if you brought them over.
- **Work:** For giving her tasks. She wears glasses, and the maid outfit at first, and follows along on her laptop while the agent works. When the work is done, she turns the screen to you and bows. If it fails, she closes the laptop and bows deeply, and if you stop the task, she puts the laptop away at once. The laptop shows only a sign that the work is done; the result is in the work window.

The two conversations have separate histories, and the agent remembers them separately. When you choose a model or thinking depth, it applies to both. Switching modes does not stop work in the other mode. When an answer or an approval request arrives in the mode you are not looking at, that mode shows a mark and you get a notification. Choose the outfit for each mode in [Settings](settings.md#liche).

### Replying from a notification

When a Mac notification says an answer has arrived, choose **Reply** and type your text. It goes to the same conversation. You cannot answer an approval request from a notification. Click the notification to open the work window, check the request, and allow or reject it there.

## Liche cries when she cannot connect

When no AI works, Liche cries in the card, the card's border turns red, and one line stands under the glass, all together.

- No agent connected or sign-in needed: **Connection needed · Click to connect**
- Connected AI not responding (after about 8 seconds): **The AI is not responding · Click to check**

Click the line to open the connection screen. None of this shows while an AI is only starting.

- When a working connection has been lost for about 3 seconds, Liche breaks apart into blue light. If it lasts longer, she cries in that form. When the connection returns, she comes back together.
- Nothing changes during a very short interruption. She first tries to reconnect by herself.
- Clicking her does not stop the crying. She stops as soon as the connection is back.
- Without a connection, you can still read earlier chats, change settings, and bring over your earlier history.

## Liche dozes as time passes

When nobody talks to her for a while, Liche shows Zz above her head, dozes, and then falls fast asleep. This is normal. Click her or send a message to wake her. When she is fast asleep, click once more.

## Next steps

- [Connecting an agent](agents.md)
- [Liche's guide and bots](guides.md)
- [Asking your folders](folders.md)
- [Settings](settings.md)
