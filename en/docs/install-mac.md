# Installing and uninstalling on macOS

[Guide home](../README.md) · [한국어](../../docs/install-mac.md)

The work window can be shown in English. This guide uses its English labels. To switch, open **설정 › 언어·알림 › 화면 언어** (Settings › Language and notifications › UI language).

## What you need

- A Mac from the [supported systems](../README.md#supported-systems). **Intel Macs are not supported.**
- The memory and storage listed under system requirements on the [store product page](https://app.gujo.io/products/287?lang=en). While you extract the app, you also need room for the zip file.
- An account for the AI agent you want to connect. See [Connecting an agent](agents.md) for your options.

If you use the earlier `Agent Liche.app`, first read [Moving from the earlier Agent Liche](updates.md#moving-from-the-earlier-agent-liche).

## 1. Downloading

Sign in to the Gujo store and download the macOS zip file from the [product page](https://app.gujo.io/products/287?lang=en). Your library in the store has no file for Liche. There, **Product detail** opens the same page. Double-click the zip file in Finder to get **`GUJO Agent Liche.app`**. One purchase includes both the Windows and macOS files.

### Checking your download (optional)

The SHA-256 value of each file is under **Information** on the [store product page](https://app.gujo.io/products/287?lang=en). It is shown shortened; click **Copy** beside it for the full value. To see the SHA-256 value of your file, run this command in Terminal. Replace `<downloaded file>` with the name of the zip file. If the values differ, do not open the file, and tell support.

```sh
shasum -a 256 ~/Downloads/"<downloaded file>"
```

## 2. Moving to Applications

In Finder, drag `GUJO Agent Liche.app` to **Applications**. After that, you can delete the zip file from Downloads.

If you open the app from an external drive, macOS asks whether it may access a removable volume, and the app waits until you answer. Click **Allow**, or move the app to Applications and open it there.

## 3. Opening for the first time

1. Double-click **GUJO Agent Liche** in Applications.
2. macOS asks whether to open an app downloaded from the internet. Read [Gatekeeper confirmation](#gatekeeper-confirmation) below, then click **Open**.
3. Connect an agent as described in [First run](first-run.md).

### Gatekeeper confirmation

**The Mac version is signed with an Apple Developer ID and notarized by Apple.** When you open it for the first time, Gatekeeper only asks whether to open an app downloaded from the internet. The dialog also says that Apple checked the app for malicious software and found none. Click **Open**. The dialog appears only once.

If you see one of these warnings, the file may not be genuine. Do not open it. Tell support the exact text and where you got the file.

- A warning that the developer cannot be verified, or that Apple cannot check the app for malicious software
- A warning that the app is damaged

Do not turn off security features or skip the check with commands such as `xattr`. A notarized app does not need them.

## 4. Permissions macOS may request

Liche herself does not ask for Screen Recording, Accessibility, or Input Monitoring.

| Request | When it appears and how to answer |
| --- | --- |
| Notifications from GUJO Agent Liche | When you click **Allow notifications** in the first setup. Change it later in **System Settings › Notifications** |
| Access to a removable volume | macOS may ask when you open the app from an external drive, or when you open or register an external or network drive in the explorer. The app waits until you answer |
| Access to Documents, Desktop, or Downloads | macOS may ask when you open that folder in the explorer or [register](folders.md) it, or when an agent reads or writes files there. If you register a folder that contains them, such as your home folder, it asks for each one. Click **Allow** if Liche may read that folder |
| Access to Apple Music and your media library | macOS may ask when you register your first folder or search for the first time. Liche does not need it. Click **Don't Allow**. [More](troubleshooting.md#macos-asks-for-access-to-apple-music) |
| Permissions of the connected agent | Requests from the agent's own program. Check the program and the request, then answer |

These dialogs can be hidden behind other windows, and work stops until you answer. If the work window says **No word yet**, look for a hidden dialog.

## 5. Starting automatically at login

Turn **Start Liche when the computer starts** on or off in the last step of the first setup or under **Settings › Start with the computer**. When it is on, Liche starts when you log in to your Mac.

If you turn off Liche's background item under **System Settings › General › Login Items**, she does not start by herself. The list may show the item as Agent Liche.

## 6. Quitting

Click **⋯** at the top right of the card and choose **리체 끝내기** (Quit Liche). The same item is in the app menu and in the menu you get by right-clicking the Dock icon. When the work window is in front, you can also press `⌘Q`. Closing the work window only hides it. Liche keeps running.

## 7. Uninstalling

1. Click **Settings › About › Clean up before removing…**, then **Clean up**. This stops Liche's service and removes her from login. Your chats and settings stay.
2. Click **Quit Liche**.
3. Move `GUJO Agent Liche.app` from Applications to the Trash.
4. To delete your chats and settings too, first copy any files you need. Then open each location below with `⌘⇧G` in Finder and delete it. Skip folders that do not exist. **Deleted chats and files cannot be recovered.**

| Location | Contents |
| --- | --- |
| `~/Library/Application Support/Liche` | Chat history and attachments, bot and folder chats, the index of registered folders, saved connections, settings, and the card's position and size |
| `~/Liche` | The texts of Liche and your bots (`bots`) and the agent's working folder for each mode (`daily`, `developer`). First check for files that the agent made |
| `~/Library/Logs/Liche` | Logs |
| `io.gujo.liche.…` in `~/Library/LaunchAgents`, and `~/.local/bin/liche` | The login items and a link to the command line tool. **Clean up before removing** deletes them, so delete them only if they are still there |
| `liche…` and `LicheCharacter…` in `~/Library/Logs/DiagnosticReports` | Crash reports from macOS, if any |
| `Liche-diagnostics-….zip` on the desktop | Files from **Make a diagnostics file**, if any |

macOS may keep other files for each app. In `~/Library/Preferences`, `~/Library/Caches`, `~/Library/WebKit`, and `~/Library/Saved Application State`, delete any item whose name starts with `com.agentliche.`

Your agent and the connector installed with the button are separate programs, so they stay when you delete Liche. Remove the connector for Claude Code with `npm uninstall --global --prefix ~/.local @agentclientprotocol/claude-agent-acp`. For Codex, use `@agentclientprotocol/codex-acp` instead.

### What the earlier Agent Liche leaves

If you used the earlier `Agent Liche.app`, these items may remain. Delete them only when you will not go back to it.

| Location | Contents |
| --- | --- |
| `~/Library/Application Support/LicheWidget` | The earlier app's chat history, attachments, connection, settings, and logs |
| `~/Library/Application Support/Epic/LicheWidget` | The earlier card's position and size |
| `~/Library/Application Support/Epic/AgentLiche/Saved` and `~/Library/Logs/AgentLiche` | The earlier app's engine settings and logs |
| `common.md`, `daily/daily.md`, and `developer/developer.md` in `~/Liche` | The earlier guide files. The new app only reads them |
| `com.agentliche.jev` in the login keychain | The key of the earlier emotion judgment (JEV) |

To delete the keychain item:

1. Search for **Keychain Access** in Spotlight and open it.
2. Select the **login** keychain and search for `com.agentliche.jev`.
3. Right-click the item and choose **Delete**.

## Next steps

- [First run](first-run.md)
- [Connecting an agent](agents.md)
- [Troubleshooting](troubleshooting.md)
