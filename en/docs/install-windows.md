# Installing and uninstalling on Windows (earlier buyers)

[Guide home](../README.md) · [한국어](../../docs/install-windows.md)

> **We do not sell the Windows version.** If you bought it before, you can keep downloading it from your library. There is no plan for a new Windows version.

This page covers the Windows file you bought before (0.1.0, `Liche-0.1.0-windows-x64.zip`). Notes about Windows on the other pages of this guide were written for an edition that was not published, and may differ from this file.

## What you need

- A Windows 11 64-bit (x64) PC. **Windows 10 and ARM-based Windows are not supported.**
- A graphics card that supports DirectX 12.
- 16 GB of memory is recommended; 8 GB is the minimum.
- At least 1 GB of free space for both the downloaded zip file and the extracted folder.
- The AI agent Hermes, installed and signed in separately. [First run](first-run.md#windows-connection-settings-earlier-buyers) shows how to connect it.

## 1. Downloading

Sign in to the Gujo store and download the Windows zip for Agent Liche from your library.

### Checking your download (optional)

The Windows version is not code-signed, so it is worth checking that your download matches the file distributed by the store. The file's name, size, and SHA-256 value are listed under **Version history** on the [store product page](https://app.gujo.io/products/287?lang=en).

Run this PowerShell command to get your download's SHA-256 (change the path if you saved it elsewhere or the file name differs). If even one character differs from the product page, do not run the file. Contact support.

```powershell
Get-FileHash -Algorithm SHA256 "$env:USERPROFILE\Downloads\Liche-0.1.0-windows-x64.zip"
```

## 2. Extracting

1. Right-click the zip and choose **Extract All…** (Korean Windows: **모두 압축 풀기…**).
2. Extract it to a folder you will not move often.
3. **Keep `Liche.exe` at the top of the extracted folder together with the `a001_Cartoon` and `Engine` folders beside it.** Moving only the executable prevents the app from running.

The main files sit like this. The folder also holds notices and file lists.

```text
<extracted folder>\
├── Liche.exe                   Launcher for Liche (double-click this)
├── a001_Cartoon\
│   └── Binaries\Win64\
│       ├── a001_Cartoon.exe    Liche character program
│       └── LizeInput.exe       Chat window program
└── Engine\                     Engine files
```

## 3. First launch

1. Double-click **`Liche.exe`** at the top level. You do not need to find and run the files inside `a001_Cartoon\Binaries\Win64`.
2. If **"Windows protected your PC"** appears (Korean: "Windows의 PC 보호"), follow the [SmartScreen instructions](#when-windows-protected-your-pc-appears-smartscreen) below.
3. If your PC lacks the Visual C++ runtime, a dialog says "The following component(s) are required to run this program … Would you like to install them now?" Click **Yes** (Korean Windows: **예**) to install the Microsoft Visual C++ Redistributable included in the package.
4. The glass card and chat window appear on your desktop.
5. Connect an agent by following [First run](first-run.md#windows-connection-settings-earlier-buyers). Liche's replies come from the connected AI agent.

### When "Windows protected your PC" appears (SmartScreen)

**The Windows version is not code-signed.** Microsoft Defender SmartScreen therefore shows "Windows protected your PC" on first launch, with **Unknown publisher** as the publisher. On Korean Windows, these are "Windows의 PC 보호" and **알 수 없는 게시자**.

1. Check that you downloaded the file from the Gujo store. [Checking the SHA-256](#checking-your-download-optional) above gives extra assurance.
2. Click **More info** (Korean: **추가 정보**).
3. Check that the app name is `Liche.exe`, then click **Run anyway** (Korean: **실행**).

If the dialog appears again, follow the same steps. Do not run a file from an unknown source or one that Microsoft Defender detects as malicious. Contact support instead. Do not disable SmartScreen or Microsoft Defender entirely.

On PCs with **스마트 앱 컨트롤** (Smart App Control) enabled in Windows Security, launch may be blocked without a **Run anyway** button. We do not recommend turning off Smart App Control because it changes security for the whole PC. Contact support in this case.

### When a firewall dialog appears

On first run, Windows Firewall may ask whether to allow "UnrealGame" on the network. That prompt comes from a diagnostics feature of Unreal Engine in the Windows version. Liche's character and chat do not use it, so you can click **Cancel** (Korean: **취소**) and everything keeps working. For dialogs from a separately installed agent, follow that program's instructions.

## 4. Quitting

- Click Liche's card, press `Alt+Space` to open the window menu, then choose **Close**. You can also open this menu by holding `Shift` and right-clicking Liche's taskbar button.
- If Liche will not quit, open Task Manager (`Ctrl+Shift+Esc`), select `a001_Cartoon.exe` on the **Details** tab, and click **End task**.
- The chat window program, `LizeInput.exe`, quits with Liche.

## 5. Screen saver and automatic lock

The screen saver and automatic lock may not come while Liche runs. Lock your PC with Windows key + L when you step away.

## 6. Uninstalling

There is no installer, so Liche does not appear under **Settings › Apps**. Delete its folder.

1. Quit Liche and delete the entire extracted program folder.
2. Copy any files you need first, then delete the data folders below. **Deleted conversations and files you created cannot be recovered.**

| Location | Contents |
| --- | --- |
| `%LOCALAPPDATA%\LizeWidget` | Chat history and attachments, saved connection, display and notification settings, card position, and logs |
| `Documents\LizeWidget` | Widget settings `settings.json` and error records |
| `Documents\Lize` | Guides and agent working files. Check for files you created first |
| `%LOCALAPPDATA%\a001_Cartoon` | Unreal Engine settings and logs, if any remain |

Enter `%LOCALAPPDATA%` in `Win+R` to open that folder. **Documents** is the Documents folder on the left side of File Explorer. It may be inside OneDrive.

The connected agent is a separate program. Uninstalling Liche leaves that program and its data in place.

## Next steps

- [First run](first-run.md)
- [Troubleshooting](troubleshooting.md)
