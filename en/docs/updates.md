# Updating

[Guide home](../README.md) · [한국어](../../docs/updates.md)

Liche does not download or install new versions by herself. The Mac version checks once a day and tells you when there is one. On macOS 15 or later, update with GUJO Cloud Apps. On macOS 14, download the zip file from the product page in the store and replace the app yourself. If you bought Liche on BOOTH, download the zip file from your BOOTH purchase history.

## Checking for a new version

The latest version, the supported computers, and the name, size, and SHA-256 value of each file are on the [store product page](https://app.gujo.io/products/287?lang=en). The Mac version checks once a day for a new version. When there is one, **New version available** and its number appear in the side menu of the work window. Clicking it opens **Settings › About** and makes no connection. There you see the version, **Check for a new version** (which opens the store's product page), and a note that BOOTH buyers download new versions from their BOOTH purchase history and do not need to buy or subscribe in the GUJO store. There is no macOS notification and no sound. Turn this off with **Settings › About › New version notice**. Changes by version are in the [Changelog](../CHANGELOG.md).

To see which version you have:

- **Mac version:** Look at the version line under **Settings › About**. **About Liche** in the app menu and **Get Info** in Finder show it too.
- **Windows version:** Look at the name of the zip file you downloaded. The app does not show its version.

## How long you can receive updates

- You can receive new versions released within 365 days of purchase.
- After that period ends, you can continue using and re-downloading versions released during your update period.
- The Windows and macOS files are part of the same product.

The exact conditions follow the [store product page](https://app.gujo.io/products/287?lang=en), [End User License Agreement (EULA, Korean)](../../legal/eula.md), and [Gujo Terms of Service](https://account.gujo.io/en/terms).

## Updating on macOS

Your chats, bots, registered folders, settings, card position, and agent connection carry over either way.

### Updating with GUJO Cloud Apps (macOS 15 or later)

You need [GUJO Cloud Apps](https://app.gujo.io/download) 1.11.75 or later. A Liche that you downloaded and installed yourself updates this way too, from version 0.3.0 on.

1. Open Cloud Apps and sign in with the account that bought Liche.
2. If an answer or a background command of your agent is running, wait until it ends.
3. Click **Update** for Liche. If Liche's work window is open, Cloud Apps asks whether to close her and update. Click **Close and Update**. She opens again after the update.

**Automatic updates** are off at first. After Cloud Apps installs or updates Liche for the first time, it asks once whether to update her automatically from then on. You can change this later in Cloud Apps under **Settings › Updates**, or in Liche under **Settings › Advanced › Updates**. When it is on, Cloud Apps checks every 30 minutes and installs a new version after you quit Liche. Closing the work window only hides it and Liche keeps running, so the update waits.

Before Cloud Apps replaces the app, it copies your chats and settings to a folder named `Liche.bak-date-time` in `~/Library/Application Support`. It keeps the newest two copies and moves older ones to the Trash. The previous version of the app goes to the Trash too. If the new version does not start, Cloud Apps puts back the previous version and its data.

### Replacing the app yourself (macOS 14 or BOOTH)

1. Sign in to the store and open the [product page](https://app.gujo.io/products/287?lang=en). Click the button **Download for macOS** and extract the new zip file. If you do not see that button, choose the file under **Other OS**. Your library in the store has no file for Liche. There, **Product detail** opens the same page. If you bought Liche on BOOTH, download the new zip file from your BOOTH purchase history and extract it. You do not need to buy or subscribe in the GUJO store.
2. If an answer or a background command of your agent is running, wait until it ends. Then quit Liche with **⋯ › Quit Liche**.
3. Replace `GUJO Agent Liche.app` in Applications with the new app. If Finder asks, click **Replace**. If Finder says that the app is in use, Liche is still open. Quit her as in step 2 and replace the app again.
4. Open the new app.

After you quit Liche, her service keeps running where you do not see it. It ends by itself once you replace the app, and the new one starts when you open the new app. You have nothing to do.

## Moving from the earlier Agent Liche

The earlier Mac version is named `Agent Liche.app`. The current one is `GUJO Agent Liche.app`. The new app does not replace the earlier one. It installs beside it.

1. In the earlier app, wait until any answer ends. Then right-click its Dock icon and choose **종료** (Quit). While both apps run, the Daily and Work chats of the new app pause.
2. Install and open the new app as described in [macOS installation](install-mac.md).
3. On the screen **Bring over from the earlier Agent Liche**, click **Bring over**.
4. If the earlier app started at login, click **Open Login Items** and remove Agent Liche from the list of apps that open at login. Liche cannot do this for you. Leave the Agent Liche in the background list below. That one is the new app.
5. When the new app works well, move the earlier `Agent Liche.app` to the Trash.

| Item | In the new app |
| --- | --- |
| Daily and Work history, attachments | Brought over and marked as earlier records. The agent does not remember them |
| Agent connection, notification settings, card settings | Brought over |
| Outfit for each mode | She keeps the outfits saved in the earlier app. If none are saved, or you do not bring them over, both modes start with the maid outfit |
| New version notice | Stays off if you had turned it off in the earlier app. If you do not bring over your earlier settings, it starts on |
| Guide files you edited | Copied into [Liche's guide](guides.md#liches-guide). The earlier files stay as they are |
| Different models or thinking depths for each mode | Each mode keeps its own. When you choose a model or a thinking depth in the new app, that setting becomes the same for both |
| Fading when the pointer comes near | Continues as **When the mouse is over her › Hide** |
| Color sets, brightness, and text size of the chat window, emotion judgment (JEV) | Gone |

If some records cannot be read, the result screen shows how many. Liche only reads the earlier files, so you can bring them over again.

## Going back to the earlier Agent Liche

1. In the new app, click **Settings › About › Clean up before removing…**, then **Clean up**.
2. Click **Quit Liche** and move `GUJO Agent Liche.app` to the Trash.
3. Open the earlier app. If you deleted it, sign in to the store with the account that bought Liche, download 0.2.1 from **Version history** on the [product page](https://app.gujo.io/products/287?lang=en), and install it.

The earlier app still has its chats and settings. It does not show chats from the new app. Those chats stay on your Mac and appear again when you reinstall and open the new app. What you wrote in the earlier app in the meantime does not come over by itself. Quit the earlier app, then click **Continue bringing over** when the new app offers it.

## Windows

The Windows version does not tell you about new versions. Check the store product page. About the Windows version, see [Windows version](../README.md#windows-version). To install it or delete its folders, see [Installing and uninstalling on Windows](install-windows.md).
