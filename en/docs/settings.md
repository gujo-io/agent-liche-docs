# Settings

[Guide home](../README.md) · [한국어](../../docs/settings.md)

> This page describes the Mac version. For Windows, see [Differences from the Mac version](install-windows.md#differences-from-the-mac-version).

Click **⋯ › Settings** at the top right of the card, or open **Settings** in the work window. Changes apply at once.

## Connection

| Setting | What it does |
| --- | --- |
| Connected | Shows the connected agent and its state. If there is a problem, you also see the reason and what to do |
| Model, Thinking depth | A choice applies to both Daily and Work. The choices depend on the agent. See [Models and thinking depth by agent](agents.md#models-and-thinking-depth-by-agent) |
| Liche's guide | The text that says how Liche works and speaks, with **Edit** and **Restore default**. See [Liche's guide](guides.md#liches-guide) |
| Switch AI | Opens the screen where you choose an agent. See [Changing or disconnecting an agent](agents.md#changing-or-disconnecting-an-agent) |

## Language and notifications

| Setting | What it does |
| --- | --- |
| UI language | Choose Korean or English. The work window, notifications, greetings, notices, errors, the menu bar, the Mac app menus, Liche's ⋯ menu, and the lines on the card switch right away without restarting. The default [Liche's guide](guides.md#liches-guide) follows the language too, as long as you have not edited it |
| Folder conflict notifications | Turns only the notifications about your registered folders on or off, such as a folder that was moved or can no longer be read. Notifications of answers and approval requests do not change |
| Notifications | Turns the notifications of answers and approval requests on or off. Those about folders do not change. To turn everything off, turn off both **Folder conflict notifications** and **Notifications** |
| Liche's replies, Approval cards | Chooses which news you get |
| Show the text | Shows the beginning of the answer in the notification. When it is off, you only learn that something came |
| Sound | Plays a sound with a notification |
| Also while you look at the Liche window | When it is off, the chat you are looking at sends no notification |
| Send a test notification | Checks right away whether notifications arrive |
| Link previews | Shows the title and picture of web addresses in an answer. Liche opens those pages herself. On at first. See [External connections](privacy.md#external-connections) |
| Browser for links | Chooses the browser that opens links from an answer |
| Open the history folder | Opens the folder that holds your chats and settings |
| Reset the character | Moves the Daily and Work chats to **Deleted chats** and clears Liche's relationship state and mood. The chats of your bots and folder chats stay. It asks first. You can restore the chats, but **not the relationship state and mood** |
| Deleted chats | The Daily and Work chats that a reset moved here. An empty chat leaves nothing. **Restore** brings back their messages and attachments. If you talked to Liche after the reset, she may not remember what you restored. **Delete for good** cannot be undone. Nothing here goes away by itself, and the connected agent's own record is not deleted |

## Liche

These settings are for the Liche you see on the desktop.

| Setting | What it does |
| --- | --- |
| Display | When it is on, Liche is on the desktop. When it is off, the work window, the menu bar, and the shortcut still work. If Liche cannot be shown, the reason appears here |
| Show in the menu bar | A speech bubble in the menu bar shows when she is working, has an unread answer, waits for an approval, or has a problem. Click it to open the work window |
| Outfit | Choose **Maid outfit** or **Pajamas** for Daily and for Work. **Glasses** are for Work only. |
| Move Liche to the middle of the screen | Brings her to the middle of the screen with the pointer when she is off the screen or behind the menu bar. It is also in the app menu |
| Reset the camera | Undoes your zoom and turn |
| When the mouse is over her | Choose **Nothing**, **Hide**, or **Show**. With **Hide**, only a faint outline and her two buttons stay under the pointer, and you can see and click the window behind (hold `⌥` to keep her visible). With **Show**, normally only her faint outline is there so you can read and click the window behind, and she appears when the mouse is over her. She stays whole while a reply is unread, an approval waits, or an AI has to be connected |
| Hide while a full-screen app or game runs | Hides her while another app fills her monitor and shows her again afterwards. On at first |
| Always on top | Keeps her above other windows. On at first |
| Click through | Clicks on Liche and the glass go to the window behind. Only the **⋯**, on a pink tile, still takes clicks, and its menu turns this off too. Hold `⌥` to grab her again |
| Shortcut | The shortcut that opens the work window, `⌃⇧L` at first. Click the field and press new keys to change it. ⌘ with a single key, such as `⌘C`, cannot be used, because it would take that shortcut from other apps. Add ⇧, ⌥, or ⌃ |
| Glass edge colour | The color of the glass card's edge |

**Hide when the mouse is over her**, **Show when the mouse is over her**, **Always on top**, and **Click through** are also in the card's **⋯** menu. Turning one of the two mouse items on turns the other off. To move or resize the card, drag it. See [Basic controls](first-run.md#basic-controls).

## Performance

Performance is under **Settings › Liche › Advanced**. Choose **Saver**, **Balanced**, or **Quality**. Balanced is the default. If you change any value below, the profile becomes **Custom**.

| Profile | While still (per second) | Most (per second) | Sharpness on Retina | Background blur |
| --- | --- | --- | --- | --- |
| Saver | 15 | 30 | 1× | No |
| Balanced | 15 | 30 | 1.5× | Yes |
| Quality | 30 | 60 | 2× | Yes |

- **Frames while still:** How often Liche is drawn after nothing has happened for 20 seconds.
- **Rest while covered:** Drawing stops while you cannot see Liche, for example when a window covers her. Chats and notifications go on.

While your Mac is in Low Power Mode, Liche is drawn the lightest way, whatever profile you chose: 15 times per second, without blur, and at 1× on a Retina screen. Your own values return when Low Power Mode ends.

Liche is drawn at the card's size at every size, so she is no longer blurry on a large card. A very large card costs the graphics chip more. The 3D Liche uses a lot of memory. To save memory, turn **Display** off.

## Start with the computer

When **Start Liche when the computer starts** is on, Liche starts when you log in to your Mac. When it is off, she starts only when you open her.

## About

| Setting | What it does |
| --- | --- |
| Version | Tell us this line when you contact support |
| User guide, License agreement (EULA), Third-party notices, Support | Opens the web page or the file in the app |
| Check for a new version | Opens the product page of the store in your browser. See [Updating](updates.md). This page also shows a note that BOOTH buyers download new versions from their BOOTH purchase history and do not need to buy or subscribe in the GUJO store |
| New version notice | Checks the store once a day and, when there is a new version, shows **New version available** above Settings in the side menu. Clicking it opens **Settings › About** and makes no connection. On at first. When off, there is no check and no notice. Liche never downloads or installs a new version by herself. See [External connections](privacy.md#external-connections) for what is sent |
| Make a diagnostics file | Makes a zip file on your desktop for support. It is not sent anywhere. See [Creating a diagnostic file](privacy.md#creating-a-diagnostic-file) |
| Earlier Agent Liche | Shows whether your earlier chats and settings were brought over, and lets you bring them over again |
| Clean up before removing… | Use this before you delete Liche or go back to the earlier app. See [Uninstalling](install-mac.md#7-uninstalling) |

## Advanced

**Advanced**, lower in the list of settings, holds items for the guide texts in your folders, search, updates, and developers. You usually do not need to change them.

- **Multiverse:** Shows the instructions, skills, prompts, and sub-agents of every registered folder in one place. Liche does not run any of them.
- **Index:** Shows the state of the search index and adds folders to it.
- **Updates:** On a Mac without GUJO Cloud Apps, this shows **Updated by you** and your version. With Cloud Apps, **Enable automatic management** and **Check now** appear instead. **Enable automatic management** turns on [automatic updates in Cloud Apps](updates.md#updating-on-macos). Cloud Apps checks for a new version every 30 minutes and installs it after you quit Liche. Turn it off with **Pause**. If you are asked to sign in, sign in to Cloud Apps with the account that bought Liche. With a Cloud Apps older than 1.11.75, this button does not update Liche and can ask you to check your purchase access. Update Cloud Apps first.
- **Developer:** Diagnostic and test tools. Keep them off. **Emotion state** and **Body status** are only for use with separate programs that do not come with Liche.
